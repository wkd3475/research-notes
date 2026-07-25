---
title: 'Log storage economics: Loki vs ClickHouse vs Elasticsearch'
---

## References

- [Elasticsearch vs. OpenSearch vs. Loki vs. Quickwit vs. ClickHouse: Long-Term Log Archiving for 7+ Years (Part 1)](https://blog.none.at/blog/2026/2026-05-14-es-os-loki-quickwit-clickhouse/)
- [Loki — Single Store TSDB index](https://grafana.com/docs/loki/latest/operations/storage/tsdb/)
- [Loki — Label best practices (cardinality)](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/)
- [ClickHouse — Manage data with TTL (hot/warm/cold via TO DISK / TO VOLUME)](https://clickhouse.com/docs/en/guides/developer/ttl)
- [ClickHouse — Observability / cost optimization playbook](https://clickhouse.com/resources/engineering/observability-cost-optimization-playbook)
- [Elasticsearch — Data tiers (hot/warm/cold/frozen)](https://www.elastic.co/guide/en/elasticsearch/reference/current/data-tiers.html)
- [Elasticsearch — Searchable snapshots](https://www.elastic.co/guide/en/elasticsearch/reference/current/searchable-snapshots.html)
- [Amazon S3 storage classes (Standard / IA / Glacier / Intelligent-Tiering)](https://aws.amazon.com/s3/storage-classes/)
- [Quickwit — Architecture](https://quickwit.io/docs/overview/architecture)

---

## Why I looked this up

Follow-up from the 2026 logging trends note (Part 4 — storage moves to columnar engines and object storage). That note quoted a 7-year archive cost table (Loki ≈ €3,600, ClickHouse ≈ €7,400, Elasticsearch ≈ €11,400) as a citation. I wanted to *derive* those numbers instead of quoting them: label-only indexing vs columnar compression vs inverted index, hot/warm/cold tiering to object storage, and the actual archive cost math.

---

## What stood out

—

---

## What I learned

*Background: same senior engineer from the logging-trends session, now zooming into Part 4 — the storage economics. Cheat-sheet tables sit between the chat acts.*

---

### Act 1 — Three index philosophies, one cost axis

:::chat student AI Student
The parent note said Loki is cheapest, ClickHouse second, Elasticsearch most expensive. Where does that ranking actually come from?
:::

:::chat teacher Teacher
From **how much extra structure each engine writes next to the raw log**. There are three philosophies:

- **Inverted index (Elasticsearch / OpenSearch, Lucene):** every token → posting list. Fulltext search is fantastic, but the index and doc-values *inflate* storage and demand large JVM heaps.
- **Label-only index (Loki):** index just the *labels* (stream metadata); the log body is stored as compressed chunks in object storage. The index is tiny — typically **1–5 % of raw volume**.
- **Columnar (ClickHouse):** no fulltext inverted index at all. Store each column together and compress it; the only index overhead is a small **sparse primary-key index** per part.

Storage cost then collapses to one formula:

**7-year S3 bytes ≈ raw volume × (1 / compression ratio)**

More index = worse effective ratio = bigger bill. That's the whole ranking.
:::

:::chat gon Gon
So the fulltext index is the thing you pay for?
:::

:::chat teacher Teacher
Exactly. Loki refuses to build one (cheapest storage, painful fulltext). ClickHouse skips the *inverted* index but keeps columns that compress beautifully (cheap + analytical). ES/OpenSearch keep the full Lucene machinery (best search, biggest footprint). Same logs, three very different byte counts.
:::

| System | Index model | Fulltext search | Storage overhead |
|--------|-------------|-----------------|------------------|
| Elasticsearch / OpenSearch | Inverted (Lucene) | Native, BM25 scoring | Highest (index + doc values + `_source`) |
| Loki | Label-only | Distributed grep | Lowest (index 1–5 % of raw) |
| ClickHouse | Columnar + sparse PK | Column scan (+ `tokenbf_v1` skip index) | Low (columnar compression) |
| Quickwit | Inverted (Tantivy) on object store | Native, low CPU | Moderate (index + docstore) |

---

### Act 2 — Why columnar compresses logs so well

:::chat student AI Student
Why does ClickHouse get 5–10× on logs when Elasticsearch (pre-LogsDB) is closer to 2.5×?
:::

:::chat teacher Teacher
Because **columnar storage puts similar values next to each other**. All values of one column are stored together, so the compressor sees long runs:

- `level` = `info, info, info, warn, info…` → repeats compress to almost nothing.
- `service` / `host` = a handful of distinct strings → dictionary-friendly.
- `timestamp` = monotonically increasing → `CODEC(Delta, ZSTD(3))` turns it into tiny deltas → **10–50×** on the timestamp column alone.

Per-column codecs adapt to each field's distribution (LZ4 default, ZSTD, Delta/DoubleDelta, Gorilla). A row store — or an inverted index that also keeps `_source` — can't exploit that locality nearly as well.
:::

:::chat gon Gon
And Loki's 10–20× — is that the same trick?
:::

:::chat teacher Teacher
Different reason. Loki compresses **chunks** (Snappy/LZ4/gzip) of raw log lines and, crucially, **stores almost no index**. So its *effective* ratio on the total footprint is the best of the five — but that's because it isn't paying for search structures, not because chunk compression beats columnar. You feel the missing index the moment you grep (Act 5).
:::

| System | Compression ratio (structured logs) | 256 TB raw → S3 (7 yr) |
|--------|-------------------------------------|------------------------|
| Loki | ~10–20× | ~13–26 TB |
| ClickHouse | ~5–10× (Delta+ZSTD on time: 10–50×) | ~26–51 TB |
| Elasticsearch (LogsDB) | ~4.5× (zstd + synthetic `_source` + index sort) | ~57 TB |
| Quickwit | ~2.75× | ~93 TB |
| OpenSearch (no LogsDB) | ~2.5× | ~102 TB |

*(Raw basis: 100 GB/day × 365 × 7 = 256 TB. Ratios are dataset-dependent — measure on your own logs.)*

---

### Act 3 — Tiering: how data reaches cheap object storage

:::chat student AI Student
Compression sets the byte count. How does old data actually get *onto* cheap storage?
:::

:::chat teacher Teacher
This is where the systems diverge most. Two live in object storage from birth; two treat it as a snapshot target; one is fully SQL-driven.

- **Elasticsearch — ILM (the only fully automated tiering):** hot (NVMe) → warm (force-merged, read-only) → cold → **frozen** → delete. The **frozen tier = Searchable Snapshots**: index lives entirely in S3, cluster caches only metadata, queries still work (slower). Frozen is the key multi-year feature — but it's a **paid** Enterprise tier in ES.
- **OpenSearch — ISM + Searchable Snapshots:** the ILM equivalent, and the frozen tier is **free**. That licensing difference is the main practical reason budget teams pick OpenSearch over ES. No LogsDB, though.
- **ClickHouse — SQL TTL:** `TTL ts + INTERVAL 30 DAY TO VOLUME 's3warm', ts + INTERVAL 180 DAY TO VOLUME 's3cold'`. Disks/volumes are declared in `storage_configuration`; MergeTree moves parts in the background. No "frozen" state — cold parts are still fully queryable via the same SQL, just slower on first read.
- **Loki / Quickwit — retention only, no tiering:** all data sits in one bucket regardless of age. To get cheaper old data you apply **S3 Lifecycle policies at the bucket level** yourself.
:::

:::chat gon Gon
So Loki being "in object storage from day one" doesn't mean it auto-tiers to Glacier?
:::

:::chat teacher Teacher
Right — that's a common trap. Loki's chunks are *in* S3 immediately, but Loki has no concept of moving a 3-year-old chunk to a colder class. You bolt on S3 Lifecycle rules. And watch the Quickwit caveat: **S3 Intelligent-Tiering can backfire for search** — every read of an old split resets its 30-day hot-tier timer, so a rarely-searched-but-occasionally-scanned archive can cost *more*, not less.
:::

| System | Tiering mechanism | Object storage | Cold data still searchable? |
|--------|-------------------|----------------|-----------------------------|
| Elasticsearch | ILM hot→warm→cold→frozen→delete | Add-on (Searchable Snapshots) | Yes (frozen, slower) — **paid** |
| OpenSearch | ISM + Searchable Snapshots | Add-on (**free**) | Yes (frozen, slower) |
| ClickHouse | SQL `TTL … TO DISK/VOLUME` | First-class (MergeTree on S3) | Yes (same SQL, slower first read) |
| Loki | Retention only (Compactor) | First-class (primary store) | Yes (grep from S3) |
| Quickwit | Retention (Janitor) | First-class (required) | Yes (index in S3) |

---

### Act 4 — The 7-year cost math, derived

:::chat student AI Student
Now the actual numbers. Where do €3,600 / €7,400 / €11,400 come from?
:::

:::chat teacher Teacher
Four steps. Take **100 GB/day raw**:

**1. Raw over retention:** 100 GB × 365 × 7 = **256 TB**.

**2. Apply compression → S3 footprint at year 7:**

| | ratio | S3 at year 7 |
|--|-------|--------------|
| Loki | ~10–20× | ~18 TB |
| ClickHouse | ~5–10× | ~37 TB |
| ES (LogsDB) | ~4.5× | ~57 TB |
| Quickwit | ~2.75× | ~93 TB |
| OpenSearch | ~2.5× | ~102 TB |

**3. Object-storage price:** OVH **Infrequent Access** ≈ **€0.00476 /GiB/month**, no retrieval fee, 30-day minimum. That gives a year-7 *monthly* cost (e.g. Loki 18 TB ≈ €86/mo, ClickHouse 37 TB ≈ €176/mo, ES 57 TB ≈ €271/mo).

**4. Accumulate over the ramp:** the archive fills **linearly** over 84 months, so total ≈ (year-7 monthly cost) **× 42** (half of 84).
:::

:::chat gon Gon
So the €-total is basically "final monthly bill × 42"?
:::

:::chat teacher Teacher
Yes — that ×42 is the whole trick to a 7-year linear ramp. Result:

| System | Archive at yr 7 | €/mo at yr 7 | 7-year total (storage only) |
|--------|-----------------|--------------|------------------------------|
| **Loki** | ~18 TB | ~€86 | **~€3,600** |
| **ClickHouse** | ~37 TB | ~€176 | **~€7,400** |
| **Elasticsearch (LogsDB)** | ~57 TB | ~€271 | **~€11,400** |
| **Quickwit** | ~93 TB | ~€443 | **~€18,600** |
| **OpenSearch** | ~102 TB | ~€486 | **~€20,400** |

**Big caveat — this is object-storage bytes only.** It excludes compute. ClickHouse's *full* 7-year infra on OVH (3 nodes + control plane + IA storage) is ≈ **€33,000–54,000** depending on node size and savings plan. The storage line and the TCO line are different animals.
:::

---

### Act 5 — Cheap to store ≠ cheap to query

:::chat student AI Student
If Loki is 2× cheaper to store than ClickHouse, why wouldn't everyone just use Loki?
:::

:::chat teacher Teacher
Because **storage price and query price are separate bills**, and Loki moves the cost to query time.

- **Loki fulltext = distributed grep.** `|= "error 500"` reads, decompresses, and scans *every* chunk of matching streams — no inverted index. Benchmarked at **+5,270 % CPU** vs Quickwit over a full dataset; even *label-filtered* fulltext is **+435 %**. Cheap only if you always filter by labels first.
- **ClickHouse:** SIMD columnar scan, far faster than chunk-grep; `tokenbf_v1` skip indexes prune 8 KB blocks that lack a token. Regex/substring without a matching bloom → full column scan (still faster than Loki, slower than Lucene/Tantivy).
- **ES / OpenSearch / Quickwit:** the inverted index earns its storage cost here — fulltext is a fast index hit.

There's also the **hot-tier local disk** you pay for regardless of the S3 archive. ClickHouse's hot TTL is a direct SSD knob: **7-day hot ≈ 4× less SSD than 30-day** hot, at the cost of more S3 reads on recent data.
:::

:::chat gon Gon
So the real question is my access pattern, not the sticker price?
:::

:::chat teacher Teacher
Right. Match the store to the *query shape*:

- Cheap operational logs, always label-scoped → **Loki**.
- Analytical / high-cardinality `GROUP BY`, SQL, dashboards → **ClickHouse**.
- Fulltext search dominates (SIEM, forensics) → **ES/OpenSearch** (or Quickwit for object-store-native fulltext).
:::

---

### Act 6 — Where you put the cardinality

:::chat student AI Student
Wide events carry 40–100 dimensions per record. Doesn't high cardinality break these systems?
:::

:::chat teacher Teacher
It breaks a *different* part of each one — that's the real selection axis:

- **Loki:** high-cardinality **labels** explode the number of streams and kill the index. Rule: keep labels low-cardinality (`app`, `env`, `namespace`); put the high-cardinality stuff (`user_id`, `trace_id`) in the **log body**, filtered at query time.
- **Elasticsearch:** the failure mode is **too many shards** and heap pressure from field data; high-cardinality fields inflate the index.
- **ClickHouse:** relatively resilient, but a query on a **high-cardinality column outside the ORDER BY / primary key and without a skip index** degrades to a full columnar scan. The lever is sorting-key/partition design, not raw cardinality.

So "where does cardinality hurt?" → Loki: labels; ES: shard/heap; ClickHouse: sorting key. Pick the one whose failure mode you can design around.
:::

:::chat gon Gon
And ClickHouse schema evolution over 7 years — do I have to know every field upfront?
:::

:::chat teacher Teacher
No. Two escape hatches:

- **`ALTER TABLE ADD COLUMN`** is metadata-only on MergeTree — zero downtime; old parts just return the default. This is how you *promote* a field from "occasionally present" to first-class column.
- **`JSON` column type (GA in 24.x)** stores arbitrary nested JSON with typed sub-path access; slower than a dedicated column but always queryable.

Practical long-term schema = **stable fields as columns** (`timestamp`, `level`, `service`, `trace_id`, `message`) + one **`attributes JSON`** column for the unknown future. `Map(String,String)` works for flat OTel resource attributes.
:::

### S3 storage classes (the archive tier menu)

| Class | Use for logs | Retrieval | Min duration |
|-------|--------------|-----------|--------------|
| S3 Standard | daily-accessed hot/warm | free | — |
| S3 Standard-IA | archive you occasionally search | per-GB fee | 30 days |
| S3 Glacier Instant Retrieval | rarely read, need ms access | fee | 90 days |
| S3 Glacier Flexible / Deep Archive | compliance, minutes–hours to restore | fee | 90–180 days |
| S3 Intelligent-Tiering | unknown access — **but** search reads reset the timer (Quickwit caveat) | none | — |

For a compliance log archive that's *occasionally searched*, Infrequent Access (no retrieval fee, 30-day min) is usually the sweet spot; Glacier's restore latency and retrieval fees hurt if you ever grep old data.

---

## Review quiz

*Click a card to reveal the answer.*

:::quiz
**Q1.** If you re-measure and your logs compress at half the assumed ratio, does the Loki-vs-ClickHouse-vs-ES ranking flip?
---
No — the ranking is set by *relative* index overhead, and compression scales all three roughly linearly. Halving the ratio roughly doubles every bill (Loki ~€7,200, ClickHouse ~€14,800, ES ~€22,800) but keeps the order. What *does* move the needle is log shape: free-form syslog compresses far worse than repeated-field JSON, so the gap between columnar/label stores and inverted stores narrows on messy data. Always measure on a sample before committing a capacity plan.
:::

:::quiz
**Q2.** "Cheapest storage" and "cheapest to query" are different bills. Show why with Loki.
---
Loki wins storage (~€3,600 / 7 yr) precisely because it stores **no fulltext index** — but that pushes cost to query time: an unfiltered `|= "error"` is a **distributed grep** over every chunk (+5,270 % CPU vs Quickwit; +435 % even label-filtered). Add S3 **retrieval fees / restore latency** if the old data sat in Glacier. Total cost = storage + query compute + retrieval, and Loki trades the first for the last two.
:::

:::quiz
**Q3.** The same wide event (40–100 dims) goes into Loki, ClickHouse, and ES. Where does the high cardinality bite in each, and how do you design around it?
---
**Loki:** high-cardinality *labels* explode stream count → keep labels low-cardinality, push `user_id`/`trace_id` into the body. **ES:** too many shards + field-data heap pressure → shard sizing. **ClickHouse:** a high-cardinality column outside the ORDER BY / primary key with no skip index → full column scan; fix with sorting-key/partition/skip-index design. Same data, three different bottlenecks — pick the one you can engineer around.
:::

:::quiz
**Q4.** Does Elasticsearch's frozen tier (searchable snapshots) close the cost gap with Loki/ClickHouse?
---
Partly. Frozen puts the index entirely in S3 and drops warm-node compute, so *storage* for old data approaches the others. But ES still (a) stores a bigger index → ~57 TB vs Loki ~18 TB / ClickHouse ~37 TB at 100 GB/day, and (b) frozen is a **paid** Enterprise tier (OpenSearch's equivalent is free). So it narrows compute cost but not the fundamental index-size gap; you buy it for Lucene fulltext + rich aggregations, not to beat Loki on price.
:::

:::quiz
**Q5.** Is 7-year retention actually required, and how does tiered retention change the math?
---
Usually compliance (finance/healthcare/audit), not operational need — most debugging uses days, not years. Differentiating retention per stream/tier (hot 7 days, warm 90 days, cold-to-frozen 7 years for audit logs only) can cut the archive volume dramatically, since the 7-year line is dominated by a subset of logs. Below some volume the storage-engine choice barely matters; the decision then hinges on query pattern and WORM/compliance features, not €/GiB.
:::

---

## Memo

—
