# hpc-task-scheduler
Fault-tolerant distributed task scheduler with lease-based worker coordination, heartbeat monitoring, and dynamic load balancing. Built with C++17, POSIX threads, HTTP/gRPC, and PostgreSQL.

## Overview
`hpc-task-scheduler` is a lightweight distributed job execution engine built in C++17 for idempotent, CPU-bound workloads with unknown execution times.

* **What it does:** Accepts tasks via API, distributes them across dynamic worker pools using a pull-based `lease` + `heartbeat` model, isolates `light` and `heavy` workloads, and automatically recovers orphaned tasks when workers crash.
* **What it does NOT do (Non-Goals):**
    * No full enterprise ERP/1C-style business logic or web UI.
    * No external LLM/GPT API integrations.
    * No multi-master Raft consensus / full High Availability (HA) for the coordinator in MVP (single coordinator with persistent state recovery).

## Architecture (Target)
* **Coordinator (C++17 + SQLite/PostgreSQL):** Manages task queues, issues time-bounded leases, tracks worker heartbeats, and runs a background reaper to requeue expired tasks.
* **Workers (C++17 + POSIX Threads):** Pull compatible tasks (`light` / `heavy`), execute CPU-bound payloads, send periodic heartbeats, and report idempotent results.
* **Communication:** HTTP / gRPC (plus an optional MPI branch for tightly-coupled cluster execution).

## Key Metrics Tracked
1. **Task Counters:** `queued`, `running`, `completed`, `failed`, and `retries` (with dead-letter queue support).
2. **Throughput:** Completed tasks per second (`tasks/sec`).
3. **Makespan:** Total wall-clock time from first task submission to final task completion.
4. **Recovery Time:** Time elapsed from worker crash (`SIGKILL`) to lease expiration and task reassignment.
5. **Worker Utilization:** Ratio of active CPU execution time to total worker uptime (`%`).

## Target Demo Scenario
1. Start the coordinator and **4 workers** (`light` and `heavy` groups).
2. Submit a mixed batch of **100 CPU-bound tasks** with randomized execution weights.
3. Terminate one active worker mid-execution (`kill -9`).
4. Verify that the coordinator detects the missed heartbeat, expires the lease, requeues the interrupted task, and completes **100/100 tasks** with zero duplicate results.

## Benchmarks & Profiling
> *In progress — see `docs/BENCHMARKS.md` for hardware specs and methodology.*

| Configuration | Makespan (s) | Throughput (tasks/s) | Speedup |
| :--- | :---: | :---: | :---: |
| 1 Thread (Baseline) | *TBD* | *TBD* | 1.00x |
| 4 Threads (Local Pool) | *TBD* | *TBD* | *TBD* |
| 4 Workers (Distributed + 1 `SIGKILL`) | *TBD* | *TBD* | *TBD* |

## Roadmap
- [x] **Phase 0:** Freeze scope, define metrics & demo scenario
- [ ] **Phase 1:** Local C++17 `pthread` / `std::thread` runner + `1 vs 4` threads benchmark
- [ ] **Phase 2:** Networked Coordinator + Worker (`submit`, `status`, `lease`, `complete`, `heartbeat`) on SQLite
- [ ] **Phase 3:** Fault tolerance (`lease_expires_at`, reaper, retries, idempotency, chaos `kill -9` test)
- [ ] **Phase 4:** Workload isolation (`light`/`heavy` queues) & `static vs dynamic` load balancing benchmark
- [ ] **Phase 5:** Observability (JSON/Prometheus metrics) & multi-worker scaling charts
- [ ] **Phase 6:** Coordinator crash recovery from persistent storage
- [ ] **Phase 7 (Optional):** MPI execution branch comparison