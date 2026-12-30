---
title: 'eBPF: Execution Mechanism and Observability Applications'
---

## References

- [What is eBPF? An Introduction and Deep Dive (ebpf.io)](https://ebpf.io/what-is-ebpf/)
- [eBPF Documentation (docs.ebpf.io)](https://docs.ebpf.io/)
- [BPF and XDP Reference Guide (Cilium docs)](https://docs.cilium.io/en/stable/bpf/)
- [BPF Documentation (Linux kernel)](https://docs.kernel.org/bpf/)
- [BPF Performance Tools — Brendan Gregg](https://www.brendangregg.com/bpf-performance-tools-book.html)
- [Hubble — Network, Service & Security Observability (Cilium)](https://github.com/cilium/hubble)
- [Grafana Beyla — eBPF auto-instrumentation](https://grafana.com/oss/beyla-ebpf/)
- [Pixie — eBPF-based Kubernetes observability](https://docs.px.dev/)

---

## Why I looked this up

Wanted a detailed explanation of how eBPF works internally — the full path from source code to a running in-kernel program — and how it is used in the monitoring/observability field.

---

## What stood out

—

---

## What I learned

### Abstract

eBPF (extended Berkeley Packet Filter) lets you run **sandboxed programs inside the Linux kernel** without changing kernel source or loading a traditional kernel module. The common analogy is that eBPF is to the kernel what JavaScript is to the browser: a safe, event-driven virtual machine that extends a fixed host at runtime. What makes this safe — running arbitrary code in kernel space is normally reckless — is a static **verifier** that proves termination and memory safety *before* the program is ever allowed to run, followed by **JIT compilation** to native code so the overhead stays close to zero. This note walks the full execution pipeline (compile → load → verify → JIT → attach → run → exchange data via maps), the safety and portability machinery (verifier, helpers, maps, BTF/CO-RE), and then surveys where eBPF has become the dominant substrate: **observability**. In monitoring, eBPF's decisive advantage is *zero-instrumentation* — it observes network, performance, application protocols, and security events at the kernel boundary without modifying, restarting, or recompiling the target application.

```mermaid
flowchart LR
  Src["C / Rust source"] -->|"clang / LLVM"| BC["eBPF bytecode"]
  BC -->|"bpf() syscall"| V["Verifier<br/>safety proof"]
  V -->|"pass"| JIT["JIT compiler<br/>native machine code"]
  JIT --> Attach["Attach to hook<br/>kprobe · tracepoint · XDP · …"]
  Attach -->|"event fires"| Run["Program runs"]
  Run <-->|"maps"| User["User-space app"]
  V -->|"reject"| Fail["Load fails<br/>(no kernel panic)"]
```

### 1. What eBPF is

eBPF began life as the packet-filtering language behind `tcpdump` (classic BPF, cBPF), then was *extended* around 2014 into a general-purpose in-kernel execution engine. Today it is a register-based virtual machine with its own instruction set: 11 64-bit registers and a 512-byte stack. The value proposition is running custom logic **inside** the kernel — where it can see every syscall, packet, and scheduling decision — while remaining as safe to load as a user-space program and as fast as native code once JIT-compiled.

### 2. The execution pipeline

An eBPF program travels through a fixed sequence of stages before it does any work:

| Stage | What happens |
|-------|--------------|
| **Write** | Restricted C (or Rust) using only allowed constructs |
| **Compile** | `clang`/LLVM emits eBPF **bytecode** (a portable ISA) |
| **Load** | The `bpf()` syscall submits the bytecode to the kernel |
| **Verify** | The verifier statically proves safety (see §3) |
| **JIT** | Bytecode is compiled to native machine code (x86-64, arm64, …) |
| **Attach** | The program is bound to a **hook** (see §4) |
| **Run** | Each time the hooked event fires, the program executes |
| **Exchange** | State and results move via **maps** (see §5) |

The key mental model is that eBPF is **event-driven**: a program is not a daemon that loops, it is a callback attached to a kernel event that runs, produces a result, and returns.

### 3. The verifier — where safety comes from

The verifier is the single most important component and the reason eBPF is trustworthy. Before execution, it performs static analysis on every possible path through the program and guarantees:

- **Termination.** No unbounded loops — the program must provably finish (early kernels banned loops entirely; later ones allow *bounded* loops the verifier can unroll/reason about).
- **Memory safety.** Every memory access is range-tracked; out-of-bounds access, reads of uninitialized memory, and null-pointer dereferences are rejected.
- **Bounded complexity.** The verifier must be able to simulate all execution paths, so instruction count and state complexity are capped (this is what prevents path explosion).
- **Privilege / API scope.** The program may only call **helper functions** permitted for its program type.

The contrast with kernel modules is the whole point. A buggy kernel module panics the kernel; a buggy eBPF program simply *fails to load*. Safety is proven at load time rather than discovered in production.

### 4. Hooks and program types

An eBPF program only runs when the event at its **hook point** fires. The breadth of available hooks is why eBPF spans tracing, networking, and security from one technology:

| Hook | Fires when | Typical use |
|------|-----------|-------------|
| **kprobe / kretprobe** | A kernel function is entered / returns | Observe kernel internals |
| **uprobe / uretprobe** | A user-space function is entered / returns | Trace application functions |
| **tracepoint** | A statically-defined kernel event fires | Stable system-event tracing |
| **fentry / fexit** | Function entry / exit (BTF-based, faster than kprobe) | Modern low-overhead tracing |
| **perf_event** | Sampling / performance counters | CPU profiling |
| **XDP** | A packet hits the NIC driver, before `sk_buff` alloc | Line-rate packet drop / DDoS defense |
| **tc** (traffic control) | Ingress/egress in the network stack | Packet filter, QoS |
| **socket / cgroup** | Socket or per-container events | Network policy, observability |
| **LSM** | A security decision point | Runtime security enforcement |

### 5. Maps and helper functions

Because an eBPF program is isolated and runs-then-exits per event, it needs a way to **hold state and talk to user space**. That is what **maps** are: kernel-resident key/value data structures shared between eBPF programs and with user-space applications.

| Map type | Role |
|----------|------|
| **Hash / Array** | General key-value storage (counters, config) |
| **Per-CPU Hash / Array** | Per-CPU copies → lock-free high-speed aggregation |
| **Ring Buffer / Perf Buffer** | Stream events kernel → user space (core of monitoring) |
| **LRU Hash** | Auto-evicts old entries |
| **Stack Trace** | Stores stack traces (for profiling) |
| **Map-in-Map** | A map whose values are maps |

An eBPF program cannot call arbitrary kernel functions. Instead it calls a stable set of **helper functions** — e.g. `bpf_map_lookup_elem()`, `bpf_get_current_pid_tgid()`, `bpf_ktime_get_ns()`, `bpf_perf_event_output()`. This stable API is what keeps programs working as the kernel evolves.

### 6. Portability — BTF and CO-RE

Historically, kernel struct layouts differed between versions, so a program had to be compiled on (or for) each target kernel — which is why the older BCC toolchain shipped a full `clang` and compiled at runtime. This was solved by two pieces:

- **BTF (BPF Type Format)** — metadata describing the kernel's type information.
- **CO-RE (Compile Once, Run Everywhere)** — a binary compiled once runs across many kernel versions; at load time it consults BTF and automatically relocates struct field offsets.

The result is small single-binary distribution, and `libbpf` + CO-RE is now the de-facto standard.

```mermaid
flowchart TB
  subgraph Old["BCC era"]
    O1["Ship clang + headers"] --> O2["Compile on each target kernel"]
  end
  subgraph New["libbpf + CO-RE"]
    N1["Compile once → single binary"] --> N2["Load: read kernel BTF"]
    N2 --> N3["Relocate struct offsets automatically"]
  end
```

### 7. Why eBPF beats the alternatives

| Aspect | Kernel module | User-space tools (`strace`, …) | eBPF |
|--------|---------------|-------------------------------|------|
| Safety | Low (panic risk) | High | High (verifier) |
| Overhead | Low | High (many context switches) | Very low |
| Reboot needed | Sometimes | No | No |
| Deploy difficulty | High | Low | Low (CO-RE) |
| Observation scope | Broad | Limited | Very broad (kernel + user) |

In one sentence: eBPF observes and controls kernel internals **safely, with near-zero overhead, without a reboot**.

### 8. Observability applications

Observability is where eBPF shines brightest. Classic monitoring required instrumenting the app, emitting logs, or attaching sidecars. eBPF observes everything from the kernel with **zero application instrumentation**.

**System & performance profiling.** The BCC / `bpftrace` tool collections ship dozens of ready-made tools: `execsnoop` (process exec), `opensnoop` (file opens), `biolatency` (block-I/O latency histogram), `tcpconnect` / `tcplife` (TCP connections), `runqlat` (scheduler run-queue latency). For CPU work, `perf_event` sampling plus stack-trace maps produce **flame graphs** (on-CPU and off-CPU), and because overhead is low this can run as **continuous profiling** in production (Parca, Grafana Pyroscope, Polar Signals).

**Network observability.** This is the flagship use case. **Cilium** is an eBPF-based Kubernetes CNI, and **Hubble** surfaces service-to-service traffic in real time at L3/L4/L7 — which pod talks to which, plus HTTP status codes, gRPC methods, and DNS queries — with no code changes. It auto-derives service dependency maps from real traffic and collects TCP retransmits, RTT, and dropped packets directly from the kernel.

**Application-level auto-instrumentation.** **Pixie** captures HTTP/gRPC/MySQL/PostgreSQL/Redis traffic in Kubernetes with no app redeploy. **Grafana Beyla** attaches uprobes/network hooks to auto-generate RED metrics (Rate, Errors, Duration) and distributed traces, language-agnostically. **Coroot** and **Odigos** are in the same space.

**Distributed tracing.** Instead of embedding an OpenTelemetry SDK, eBPF detects request boundaries at socket/function hooks and synthesizes spans, dramatically cutting instrumentation effort. This is closely tied to profiling becoming OTel's fourth signal.

**Runtime security.** Overlapping with observability, **Falco** and **Tetragon** (Cilium) watch syscalls/kernel events in real time to detect anomalies — a shell spawned inside a container, unexpected network connections, sensitive-file access — and can move beyond detection to kernel-level **enforcement**.

| Goal | Representative tools |
|------|----------------------|
| Ad-hoc diagnosis | `bpftrace`, BCC tools |
| Network / K8s observability | Cilium + Hubble |
| App auto-observability | Pixie, Grafana Beyla, Coroot |
| Continuous profiling | Parca, Pyroscope, Polar Signals |
| Runtime security | Falco, Tetragon |

### 9. Limitations

For balance: eBPF is **Linux-first** (a Windows port exists but is less mature) and carries kernel-version dependencies — each hook/feature has a minimum kernel. The verifier's constraints make complex logic hard to land ("fighting the verifier" is a common phrase). Programs typically need elevated privileges (`CAP_BPF` / `CAP_SYS_ADMIN`). The same power makes eBPF a potential rootkit primitive if abused, and debugging in-kernel code is harder than user-space.

### 10. Conclusion

eBPF is a **verifier-guaranteed-safe, JIT-fast, event-driven mini-program that runs inside the kernel**. Its execution pipeline (compile → verify → JIT → attach → maps) turns "arbitrary kernel code" from reckless into routine, and its breadth of hooks unifies tracing, networking, and security under one technology. In observability specifically, it is the foundation of next-generation monitoring: kernel-level visibility into network, performance, traces, and security **without touching application code**. Natural follow-ups: the verifier's internals, XDP line-rate packet processing, Cilium/Hubble network observability, and continuous profiling.

---

## Review quiz

*Click a card to reveal the answer.*

:::quiz
**Q1.** Why can the kernel safely run arbitrary eBPF programs when running arbitrary code in kernel space is normally reckless?
---
Because the **verifier** statically proves safety *before* the program runs: it guarantees termination (no unbounded loops), memory safety (range-tracked accesses, no OOB / uninitialized reads / null derefs), bounded complexity (all paths simulatable), and that only permitted helper functions are called. A program that fails verification never loads — unlike a kernel module, which panics at runtime.
:::

:::quiz
**Q2.** What role do maps play, and why are they necessary given how eBPF programs execute?
---
An eBPF program is isolated and runs-then-exits on each event, so it has no persistent local state and no direct channel to user space. Maps are kernel-resident key/value structures that (a) let eBPF programs keep/share state across invocations and (b) pass data to user-space applications. Ring/perf buffers in particular stream events from kernel to user space and are the backbone of eBPF monitoring.
:::

:::quiz
**Q3.** What problem do BTF and CO-RE solve, and how?
---
They solve portability across kernel versions. Kernel struct offsets differ between versions, so older tools (BCC) shipped clang and compiled at runtime on each host. **BTF** provides the kernel's type metadata; **CO-RE** ("Compile Once, Run Everywhere") lets a binary compiled once relocate struct field offsets automatically at load time using BTF — enabling small single-binary distribution (libbpf + CO-RE).
:::

:::quiz
**Q4.** What is eBPF's decisive advantage for observability compared to classic monitoring?
---
**Zero-instrumentation.** Classic monitoring required modifying the app, emitting logs, or adding sidecars. eBPF observes network traffic, performance, application protocols, and security events at the kernel boundary without modifying, restarting, or recompiling the target — e.g. Hubble's L3/L4/L7 service maps or Pixie/Beyla auto-generating traces and RED metrics from unmodified binaries.
:::

:::quiz
**Q5.** Contrast eBPF with a traditional kernel module on safety and deployment.
---
A kernel module runs with full privileges and a bug can panic the whole kernel; loading/updating one may need care or a reboot, and distribution is version-sensitive. An eBPF program is proven safe by the verifier (fails to load rather than panics), runs with near-native speed after JIT, needs no reboot, and — with CO-RE — ships as a single portable binary across kernel versions.
:::

---

## Memo

—
