# Hive Federation — Pointer-Based Migration (visual demo)

Accompanies [`daily-digests/2026-04-24.md`](../../daily-digests/2026-04-24.md) — the Data Engineering / Observability pick:
[Database Federation: Decentralized and ACL-Compliant Hive Databases](https://www.uber.com/blog/database-federation/) (Uber Engineering, April 2026).

## What it shows

A single-file HTML/JS simulation of a monolithic Hive database being decentralized into per-domain databases using **pointer-based migration** in the Hive Metastore (HMS):

1. Copy dataset bytes **once** from the monolithic path to a domain-owned path.
2. **Atomically flip the HMS pointer** so new queries resolve to the new location.
3. Queries keep running throughout — there is no downtime window.

## How to run

No build step; open the file in any browser:

```
open apps/2026-04-24-hive-federation-demo/index.html
```

Or serve the repo root:

```
python3 -m http.server 8080
# then browse http://localhost:8080/apps/2026-04-24-hive-federation-demo/
```

## Controls

- **Migrate next dataset** — copies one dataset, then flips its HMS pointer.
- **Migrate all** — runs the copy/flip loop serially.
- **Fire 100 live queries** — simulates live SELECTs against datasets; each one logs which HDFS path the HMS currently resolves to, demonstrating zero-downtime redirection.
- **Reset** — returns everything to the monolithic starting state.

## What to watch

- The **Observability** panel (right) is the analogue of the per-domain metrics Uber attaches after federation: migration progress, bytes copied, pointer flips, query counts, downtime window.
- The **Activity log** records every copy and pointer flip — the audit trail you'd want in production when flipping pointers over petabytes.

## Simplifications vs. production

- HMS is an in-memory JS object; real HMS is a transactional store with ACL enforcement.
- Copies are simulated with timers; real Distcp/HiveSync runs parallel mappers and emits M3 metrics.
- ACLs, schema evolution, and reader/writer quiescence are elided for clarity.
