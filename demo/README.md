# Demo fixture

`seed-ALL.js` is a demo fixture. It builds a small, deliberately bad MongoDB database so that
every finding in the sample report has a cause you can read. It is idempotent: only collections
prefixed `mg_seed_*` are recreated, and existing data in `blitz_bad_mongo` is never touched. It
is destructive-ish: run it only on a throwaway cluster, never on anything you care about.

## The bench

- **Engine**: `mongo:8.0`, MongoDB `8.0.40`, running in Linux containers.
- **Topology**: replica set `rs0` with three nodes, `mongo1:27017` (primary),
  `mongo2:27017` and `mongo3:27017` (secondaries), each with a 0.25 GB WiredTiger cache.
  The nodes share a user-defined Docker network `blitzmg`.
- **Database**: `blitz_bad_mongo` (plus `admin`).
- **Seed**: `demo/seed-ALL.js`, run against the primary through `mongosh`.
- **Collector**: `mg_collect.sh` from the public `mgblitzaudit-collect` repository, one run
  against the primary without authentication. The bundle is then analysed offline by the
  private engine.

The sample bundle reports `13` conclusive controls, `0` not conclusive and `2` motivated `NA`.
The `2` are measured facts of this fixture: the WiredTiger cache is not saturated (8.5 %), and no
secondary is lagging (max 0 s).

## What the seed and the bench provide

Twelve deliberate weaknesses are present and detected: `PERF-M01` to `PERF-M05`, `PERF-M07` to
`PERF-M09`, `STAB-M03` and `SEC-M01` to `SEC-M03`.

- performance: a never-used index, a redundant index prefix, collections scanned without an
  index, a high `docsExamined/nreturned` ratio in the profiling digest, a TTL index on a
  non-date field with a one-year expiry, a short oplog window, a wide six-field index with a
  low-cardinality first field, and a user collection with no secondary index;
- stability: no majority write concern (`defaultWriteConcern` is explicitly `w: 1`);
- security: authentication disabled, TLS not configured, and an over-privileged user with the
  `root` role.

`STAB-M01` is a healthy postcondition rather than a weakness: it confirms the profiler is back at
`0` after the seed produced its digest. The digest itself carries only `op`, namespace, a SHA-256
shape hash, counters, durations and the `docsExamined/nreturned` ratio — never a predicate and
never a document.

## Limits of this bench

- **Linux only.** MongoDB runs in Linux containers; Windows and platform-specific packaging are
  not exercised.
- **Replica set only.** The four `SHARD-*` controls are out of scope on this topology and are
  excluded from the counters. A sharded example is not part of this repository.
- **No authentication in this bundle.** The fixture runs without a keyfile, so `SEC-M01`
  (authentication disabled) is a detected weakness. An authenticated profile is not shown here.
- **Lab scale.** The 0.25 GB WiredTiger cache and the small oplog are tied to the container
  fixture. The oplog window is a measured snapshot; it moves with write traffic and is not a
  continuous monitor.
- **No lag planted.** `STAB-M02` is `NA` because every secondary is at 0 s, not because lag is
  impossible to detect.
