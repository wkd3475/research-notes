---
title: '로그 저장 경제성: Loki vs ClickHouse vs Elasticsearch'
---

## 레퍼런스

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

## 왜 이 글을 찾아봤나

2026 로깅 트렌드 노트(4절 — 저장이 컬럼형 엔진과 object storage로 간다)의 후속이다. 그 노트는 7년 아카이브 비용표(Loki ≈ €3,600, ClickHouse ≈ €7,400, Elasticsearch ≈ €11,400)를 인용으로 실었다. 나는 그 숫자를 인용이 아니라 직접 유도하고 싶었다. 라벨 전용 인덱싱 vs 컬럼 압축 vs 역색인, object storage로의 hot/warm/cold 티어링, 그리고 실제 아카이브 비용 계산까지.

---

## 읽으면서 느낀 점

—

---

## 배운 것

*맥락: 로깅 트렌드 세션의 그 시니어 엔지니어가, 이번엔 4절 — 저장 경제성으로 확대해 들어간다. 치트시트 표는 대화 막 사이에 둔다.*

---

### 1막 — 세 가지 색인 철학, 하나의 비용 축

:::chat student AI 학생
부모 노트에서 Loki가 제일 싸고 ClickHouse가 두 번째, Elasticsearch가 제일 비싸다고 했는데, 그 순위가 실제로 어디서 나오는 건가요?
:::

:::chat teacher 선생님
**각 엔진이 원본 로그 옆에 얼마나 많은 구조를 더 쓰느냐**에서 나온다. 철학이 셋 있다.

- **역색인(Elasticsearch / OpenSearch, Lucene):** 토큰마다 posting list를 만든다. 전문 검색은 훌륭하지만 색인과 doc-value가 저장을 부풀리고 큰 JVM heap을 요구한다.
- **라벨 전용 색인(Loki):** *라벨*(스트림 메타데이터)만 색인하고 로그 본문은 압축 청크로 object storage에 넣는다. 색인은 아주 작아서 보통 **원본의 1~5 %**.
- **컬럼형(ClickHouse):** 전문 역색인이 아예 없다. 컬럼을 함께 저장하고 압축한다. 색인 overhead는 part마다 붙는 작은 **sparse primary-key 색인** 하나뿐.

그러면 저장 비용은 공식 하나로 무너진다.

**7년 S3 바이트 ≈ 원본량 × (1 / 압축비)**

색인이 많을수록 실효 압축비가 나빠지고 청구서가 커진다. 순위는 이게 전부다.
:::

:::chat gon Gon
그럼 결국 전문 색인이 돈 내는 대상인 거네요?
:::

:::chat teacher 선생님
그렇다. Loki는 색인을 아예 안 만든다(저장 최저, 전문 검색은 고통). ClickHouse는 *역*색인을 건너뛰되 압축이 잘 되는 컬럼을 유지한다(싸고 분석형). ES/OpenSearch는 Lucene 기계 전체를 유지한다(검색 최강, footprint 최대). 같은 로그인데 바이트 수가 셋으로 갈린다.
:::

| 시스템 | 색인 모델 | 전문 검색 | 저장 overhead |
|--------|-----------|-----------|---------------|
| Elasticsearch / OpenSearch | 역색인(Lucene) | 네이티브, BM25 스코어링 | 최대(색인 + doc value + `_source`) |
| Loki | 라벨 전용 | 분산 grep | 최소(색인 원본의 1~5 %) |
| ClickHouse | 컬럼형 + sparse PK | 컬럼 스캔(+ `tokenbf_v1` skip index) | 낮음(컬럼 압축) |
| Quickwit | object store 위 역색인(Tantivy) | 네이티브, 낮은 CPU | 중간(색인 + docstore) |

---

### 2막 — 컬럼형이 로그를 이토록 잘 압축하는 이유

:::chat student AI 학생
Elasticsearch(LogsDB 이전)가 2.5× 근처인데 ClickHouse는 로그에서 5~10×가 나오는 이유가 뭔가요?
:::

:::chat teacher 선생님
**컬럼형은 비슷한 값을 나란히 두기** 때문이다. 한 컬럼의 값이 전부 함께 저장되니 압축기가 긴 run을 본다.

- `level` = `info, info, info, warn, info…` → 반복이 거의 0으로 압축된다.
- `service` / `host` = 구별되는 문자열이 몇 개뿐 → dictionary에 유리하다.
- `timestamp` = 단조 증가 → `CODEC(Delta, ZSTD(3))`가 작은 delta로 바꾼다 → timestamp 컬럼 하나만 **10~50×**.

컬럼별 코덱이 각 필드 분포에 적응한다(기본 LZ4, ZSTD, Delta/DoubleDelta, Gorilla). row store — 또는 `_source`까지 들고 있는 역색인 — 은 그 지역성을 이만큼 못 쓴다.
:::

:::chat gon Gon
Loki의 10~20×도 같은 원리인가요?
:::

:::chat teacher 선생님
이유가 다르다. Loki는 원본 로그 줄의 **청크**를 압축하고(Snappy/LZ4/gzip), 결정적으로 **색인을 거의 안 쓴다**. 그래서 전체 footprint 기준 *실효* 압축비는 다섯 중 최고다. 하지만 그건 검색 구조에 돈을 안 내서지, 청크 압축이 컬럼형을 이겨서가 아니다. 없는 색인은 grep 하는 순간 느껴진다(5막).
:::

| 시스템 | 압축비(구조화 로그) | 256 TB 원본 → S3(7년) |
|--------|---------------------|------------------------|
| Loki | ~10~20× | ~13~26 TB |
| ClickHouse | ~5~10×(시간에 Delta+ZSTD: 10~50×) | ~26~51 TB |
| Elasticsearch(LogsDB) | ~4.5×(zstd + synthetic `_source` + 색인 정렬) | ~57 TB |
| Quickwit | ~2.75× | ~93 TB |
| OpenSearch(LogsDB 없음) | ~2.5× | ~102 TB |

*(원본 기준: 100 GB/day × 365 × 7 = 256 TB. 압축비는 데이터에 따라 달라지니 자기 로그로 측정할 것.)*

---

### 3막 — 티어링: 데이터가 값싼 object storage에 닿는 법

:::chat student AI 학생
압축이 바이트 수를 정한다면, 오래된 데이터가 실제로 값싼 저장소에 *올라가는* 건 어떻게 되나요?
:::

:::chat teacher 선생님
여기서 시스템이 가장 크게 갈린다. 둘은 태어날 때부터 object storage에 살고, 둘은 그걸 스냅샷 대상으로만 쓰고, 나머지 하나는 완전히 SQL로 돌린다.

- **Elasticsearch — ILM(유일한 완전 자동 티어링):** hot(NVMe) → warm(force-merge, 읽기 전용) → cold → **frozen** → delete. **frozen 티어 = Searchable Snapshots**: 색인이 통째로 S3에 살고 클러스터는 메타데이터만 캐시하며 쿼리는 여전히 된다(느리게). frozen이 다년 보관의 핵심 기능인데, ES에서는 **유료** Enterprise 티어다.
- **OpenSearch — ISM + Searchable Snapshots:** ILM 대응물이고 frozen 티어가 **무료**다. 이 라이선스 차이가 예산 팀이 ES 대신 OpenSearch를 고르는 주된 실무 이유다. 대신 LogsDB는 없다.
- **ClickHouse — SQL TTL:** `TTL ts + INTERVAL 30 DAY TO VOLUME 's3warm', ts + INTERVAL 180 DAY TO VOLUME 's3cold'`. 디스크/볼륨은 `storage_configuration`에 선언하고 MergeTree가 백그라운드로 part를 옮긴다. "frozen" 상태 개념이 없다 — cold part도 같은 SQL로 온전히 조회되고 첫 읽기만 느리다.
- **Loki / Quickwit — 보관만, 티어링 없음:** 나이와 무관하게 모든 데이터가 한 버킷에 있다. 오래된 데이터를 더 싸게 하려면 **버킷 레벨 S3 Lifecycle 정책**을 직접 건다.
:::

:::chat gon Gon
그럼 Loki가 "1일차부터 object storage"라는 게 Glacier로 자동 티어링된다는 뜻은 아니네요?
:::

:::chat teacher 선생님
맞다 — 흔한 함정이다. Loki 청크는 즉시 S3에 *있지만*, 3년 된 청크를 더 차가운 클래스로 옮긴다는 개념이 Loki에 없다. S3 Lifecycle 규칙을 얹어야 한다. 그리고 Quickwit 주의점: **S3 Intelligent-Tiering이 검색에는 역효과**가 날 수 있다 — 오래된 split을 읽을 때마다 30일 hot-티어 타이머가 리셋돼서, 드물게 검색되지만 가끔 스캔되는 아카이브가 오히려 *더* 비싸질 수 있다.
:::

| 시스템 | 티어링 방식 | object storage | cold 데이터도 검색 가능? |
|--------|-------------|----------------|--------------------------|
| Elasticsearch | ILM hot→warm→cold→frozen→delete | 애드온(Searchable Snapshots) | 예(frozen, 느림) — **유료** |
| OpenSearch | ISM + Searchable Snapshots | 애드온(**무료**) | 예(frozen, 느림) |
| ClickHouse | SQL `TTL … TO DISK/VOLUME` | 일급(MergeTree on S3) | 예(같은 SQL, 첫 읽기 느림) |
| Loki | 보관만(Compactor) | 일급(primary store) | 예(S3에서 grep) |
| Quickwit | 보관(Janitor) | 일급(필수) | 예(색인이 S3에) |

---

### 4막 — 7년 비용 계산, 직접 유도

:::chat student AI 학생
이제 실제 숫자예요. €3,600 / €7,400 / €11,400은 어디서 나오나요?
:::

:::chat teacher 선생님
네 단계다. **100 GB/day 원본**을 잡자.

**1. 보관 기간 원본:** 100 GB × 365 × 7 = **256 TB**.

**2. 압축 적용 → 7년차 S3 footprint:**

| | 압축비 | 7년차 S3 |
|--|--------|----------|
| Loki | ~10~20× | ~18 TB |
| ClickHouse | ~5~10× | ~37 TB |
| ES(LogsDB) | ~4.5× | ~57 TB |
| Quickwit | ~2.75× | ~93 TB |
| OpenSearch | ~2.5× | ~102 TB |

**3. object storage 단가:** OVH **Infrequent Access** ≈ **€0.00476 /GiB/월**, retrieval 요금 없음, 최소 30일. 여기서 7년차 *월* 비용이 나온다(예: Loki 18 TB ≈ €86/월, ClickHouse 37 TB ≈ €176/월, ES 57 TB ≈ €271/월).

**4. 램프 구간 누적:** 아카이브는 84개월에 걸쳐 **선형으로** 찬다. 따라서 총액 ≈ (7년차 월 비용) **× 42**(84의 절반).
:::

:::chat gon Gon
그럼 €총액이 기본적으로 "마지막 월 청구서 × 42"인 거네요?
:::

:::chat teacher 선생님
그렇다 — 7년 선형 램프라 그 ×42가 요령의 전부다. 결과:

| 시스템 | 7년차 아카이브 | 7년차 €/월 | 7년 총액(저장만) |
|--------|----------------|------------|-------------------|
| **Loki** | ~18 TB | ~€86 | **~€3,600** |
| **ClickHouse** | ~37 TB | ~€176 | **~€7,400** |
| **Elasticsearch(LogsDB)** | ~57 TB | ~€271 | **~€11,400** |
| **Quickwit** | ~93 TB | ~€443 | **~€18,600** |
| **OpenSearch** | ~102 TB | ~€486 | **~€20,400** |

**큰 주의 — 이건 object storage 바이트만이다.** compute는 뺐다. ClickHouse의 *전체* 7년 인프라(OVH 3노드 + control plane + IA 저장)는 노드 크기와 savings plan에 따라 ≈ **€33,000~54,000**이다. 저장 라인과 TCO 라인은 다른 동물이다.
:::

---

### 5막 — 저장이 싸다 ≠ 조회가 싸다

:::chat student AI 학생
Loki가 ClickHouse보다 저장이 2배 싸다면, 왜 다들 그냥 Loki를 안 쓰나요?
:::

:::chat teacher 선생님
**저장 비용과 조회 비용은 별개 청구서**이고 Loki는 비용을 조회 시점으로 미루기 때문이다.

- **Loki 전문 검색 = 분산 grep.** `|= "error 500"`은 매칭 스트림의 *모든* 청크를 읽고 풀고 스캔한다 — 역색인이 없으니까. 전체 데이터셋에서 Quickwit 대비 **+5,270 % CPU**로 측정됐고 *라벨 필터를 건* 전문 검색도 **+435 %**다. 라벨로 먼저 좁힐 때만 싸다.
- **ClickHouse:** SIMD 컬럼 스캔이라 청크 grep보다 훨씬 빠르고 `tokenbf_v1` skip index가 토큰이 없는 8 KB 블록을 건너뛴다. bloom이 안 맞는 regex/substring은 full 컬럼 스캔으로 fallback한다(그래도 Loki보다 빠르고 Lucene/Tantivy보다 느리다).
- **ES / OpenSearch / Quickwit:** 역색인이 여기서 저장 비용값을 한다 — 전문 검색이 빠른 색인 hit다.

그리고 S3 아카이브와 무관하게 내는 **hot 티어 로컬 디스크**가 있다. ClickHouse의 hot TTL이 SSD 손잡이다: **7일 hot ≈ 30일 hot보다 SSD 4배 적게**, 대신 최근 데이터 조회 시 S3 읽기가 늘어난다.
:::

:::chat gon Gon
그럼 진짜 질문은 스티커 가격이 아니라 제 접근 패턴이네요?
:::

:::chat teacher 선생님
그렇다. 저장소를 *쿼리 형태*에 맞춰라.

- 값싼 운영 로그, 항상 라벨로 좁힘 → **Loki**.
- 분석형 / 고카디널리티 `GROUP BY`, SQL, 대시보드 → **ClickHouse**.
- 전문 검색이 지배적(SIEM, 포렌식) → **ES/OpenSearch**(또는 object-store 네이티브 전문 검색은 Quickwit).
:::

---

### 6막 — 카디널리티를 어디에 두느냐

:::chat student AI 학생
wide event는 레코드당 40~100 차원을 싣잖아요. 고카디널리티가 이 시스템들을 무너뜨리지 않나요?
:::

:::chat teacher 선생님
각각의 *다른* 부분을 무너뜨린다 — 그게 진짜 선택 축이다.

- **Loki:** 고카디널리티 **라벨**은 스트림 수를 폭발시켜 색인을 죽인다. 규칙: 라벨은 저카디널리티로(`app`, `env`, `namespace`), 고카디널리티(`user_id`, `trace_id`)는 **로그 본문**에 넣고 쿼리 시점에 필터.
- **Elasticsearch:** 실패 모드는 **shard 과다**와 field data heap 압박이다. 고카디널리티 필드가 색인을 부풀린다.
- **ClickHouse:** 상대적으로 견디지만 **ORDER BY / primary key 밖이면서 skip index도 없는 고카디널리티 컬럼** 쿼리는 full 컬럼 스캔으로 떨어진다. 손잡이는 정렬키·파티션 설계지 원시 카디널리티가 아니다.

그래서 "카디널리티가 어디서 아픈가?" → Loki: 라벨, ES: shard/heap, ClickHouse: 정렬키. 자기가 설계로 감당할 수 있는 실패 모드를 골라라.
:::

:::chat gon Gon
7년에 걸친 ClickHouse 스키마 진화 — 모든 필드를 미리 알아야 하나요?
:::

:::chat teacher 선생님
아니다. 탈출구가 둘 있다.

- **`ALTER TABLE ADD COLUMN`**은 MergeTree에서 메타데이터 전용이다 — 무중단, 옛 part는 default를 반환한다. 필드를 "가끔 있음"에서 일급 컬럼으로 *승격*하는 길이다.
- **`JSON` 컬럼 타입(24.x GA)**은 임의 중첩 JSON을 저장하고 sub-path를 타입 있는 가상 컬럼으로 읽는다. 전용 컬럼보다 느리지만 항상 조회 가능하다.

실무 장기 스키마 = **안정 필드는 컬럼**(`timestamp`, `level`, `service`, `trace_id`, `message`) + 미지의 미래용 **`attributes JSON`** 컬럼 하나. 평평한 OTel resource 속성은 `Map(String,String)`으로.
:::

### S3 스토리지 클래스(아카이브 티어 메뉴)

| 클래스 | 로그 용도 | retrieval | 최소 기간 |
|--------|-----------|-----------|-----------|
| S3 Standard | 매일 접근하는 hot/warm | 무료 | — |
| S3 Standard-IA | 가끔 검색하는 아카이브 | GB당 요금 | 30일 |
| S3 Glacier Instant Retrieval | 드물게 읽지만 ms 접근 필요 | 요금 | 90일 |
| S3 Glacier Flexible / Deep Archive | 컴플라이언스, 복원에 분~시간 | 요금 | 90~180일 |
| S3 Intelligent-Tiering | 접근 패턴 미지 — **단** 검색 읽기가 타이머 리셋(Quickwit 주의점) | 없음 | — |

*가끔 검색되는* 컴플라이언스 로그 아카이브라면 보통 Infrequent Access(retrieval 요금 없음, 최소 30일)가 sweet spot이다. 오래된 데이터를 grep할 일이 있으면 Glacier의 복원 지연과 retrieval 요금이 아프다.

---

## 복습 퀴즈

*카드를 클릭하면 답이 열립니다.*

:::quiz
**Q1.** 다시 측정했더니 로그 압축비가 가정의 절반이라면, Loki vs ClickHouse vs ES 순위가 뒤집히나?
---
아니다 — 순위는 *상대적* 색인 overhead가 정하고 압축은 셋을 대략 선형으로 스케일한다. 압축비를 절반으로 하면 모든 청구서가 대략 두 배(Loki ~€7,200, ClickHouse ~€14,800, ES ~€22,800)가 되지만 순서는 유지된다. 판을 흔드는 건 로그 형태다. 자유 형식 syslog는 반복 필드 JSON보다 훨씬 못 압축되니 지저분한 데이터일수록 컬럼형/라벨 저장과 역색인 저장의 격차가 좁아진다. 용량 계획 전에 항상 샘플로 측정하라.
:::

:::quiz
**Q2.** "저장이 제일 싸다"와 "조회가 제일 싸다"는 다른 청구서다. Loki로 이유를 보여라.
---
Loki가 저장에서 이기는(7년 ~€3,600) 건 정확히 **전문 색인을 안 써서**다 — 그런데 그게 비용을 조회 시점으로 민다. 필터 없는 `|= "error"`는 모든 청크를 훑는 **분산 grep**이다(Quickwit 대비 +5,270 % CPU, 라벨 필터를 걸어도 +435 %). 오래된 데이터가 Glacier에 있었다면 S3 **retrieval 요금 / 복원 지연**이 더해진다. 총비용 = 저장 + 조회 compute + retrieval이고 Loki는 첫째를 뒤 둘과 맞바꾼다.
:::

:::quiz
**Q3.** 같은 wide event(40~100 차원)가 Loki, ClickHouse, ES에 들어간다. 각각 고카디널리티가 어디서 물고, 어떻게 설계로 피하나?
---
**Loki:** 고카디널리티 *라벨*이 스트림 수를 폭발 → 라벨은 저카디널리티로, `user_id`/`trace_id`는 본문으로. **ES:** shard 과다 + field data heap 압박 → shard 사이징. **ClickHouse:** ORDER BY / primary key 밖이고 skip index도 없는 고카디널리티 컬럼 → full 컬럼 스캔, 정렬키·파티션·skip index 설계로 해결. 같은 데이터, 세 가지 다른 병목 — 설계로 감당할 수 있는 걸 골라라.
:::

:::quiz
**Q4.** Elasticsearch의 frozen 티어(searchable snapshots)가 Loki/ClickHouse와의 비용 격차를 메우나?
---
부분적으로. frozen은 색인을 통째로 S3에 두고 warm 노드 compute를 없애니, 오래된 데이터의 *저장* 비용은 나머지에 근접한다. 하지만 ES는 여전히 (a) 더 큰 색인을 저장하고 → 100 GB/day에서 ~57 TB vs Loki ~18 TB / ClickHouse ~37 TB, (b) frozen이 **유료** Enterprise 티어다(OpenSearch 대응물은 무료). 그래서 compute 비용은 좁히지만 근본적인 색인 크기 격차는 못 메운다. Lucene 전문 검색 + 풍부한 집계를 사려고 쓰는 거지, 가격으로 Loki를 이기려는 게 아니다.
:::

:::quiz
**Q5.** 7년 보관이 정말 필요한가, 무엇이 강제하며, 티어별 보관은 계산을 어떻게 바꾸나?
---
보통 운영 필요가 아니라 컴플라이언스(금융/의료/감사)다 — 디버깅은 대개 년이 아니라 일 단위를 쓴다. 스트림/티어별로 보관을 차등하면(hot 7일, warm 90일, 감사 로그만 cold-to-frozen 7년) 아카이브 볼륨이 크게 줄 수 있다. 7년 라인이 로그의 일부 부분집합에 지배되기 때문이다. 어느 볼륨 아래로는 저장 엔진 선택이 거의 무의미해지고 결정은 €/GiB가 아니라 쿼리 패턴과 WORM/컴플라이언스 기능에 달린다.
:::

---

## 메모

—
