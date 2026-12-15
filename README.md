# mgBlitzAudit — sample output

These are real reports generated from a throwaway MongoDB 8.0 replica set (three nodes, one seeded business database), collected with the public collector and analysed offline by the report engine. Nothing here comes from a client system.

## What you are looking at

### Reports

- `reports/mg_report.html` — **health, stability and security report**. Answers: what does this deployment look like, which controls are confirmed, and what should be fixed first? Covers the cluster topology and members, the summary and per-axis scores, findings per axis, motivated non-applicable controls, index and collection sizes per database, replication (members, lag, oplog window, write concern), the profiling digest, and the explicit limits.
- `reports/mg_report.json` — the same run as stable JSON (schema `1.0`) for tooling and diffing.

Both cover the same bundle. The fixture is a replica set `rs0` with three nodes (`mongo1:27017` primary, `mongo2:27017` and `mongo3:27017` secondaries) running MongoDB `8.0.40`, with the database `blitz_bad_mongo` plus `admin`. The seed deliberately plants known anti-patterns; on this bundle the engine reports **13 conclusive controls, 0 not conclusive, 2 motivated `NA`**. The four sharding controls are out of scope on a replica set and are excluded from the counters. The two `NA` are measured, not assumed: the WiredTiger cache is at 8.5 % (below the 80 % threshold), and no secondary is lagging (max 0 s). The report interface is in French; control identifiers and measured values are language-neutral.

### Bundle

The bundle is the raw material the reports are built from.

- `bundle/manifest.json` — run inventory: tool version, MongoDB version, topology, set name, expected and collected nodes, databases, and the size and SHA-256 of every file.
- `bundle/SHA256SUMS` — checksums of the collected files; the engine refuses a stale bundle.
- `bundle/cluster_snapshot.json` — topology, member states, replication lag, oplog window and default read/write concern.
- `bundle/node_mongo1_27017.json`, `node_mongo2_27017.json`, `node_mongo3_27017.json` — per-node `serverStatus`: connections, locks, WiredTiger cache, queues and tickets.
- `bundle/catalog_db_admin.json`, `catalog_db_blitz_bad_mongo.json` — collections, options, indexes, `$indexStats` access counters, TTL indexes and sizes.
- `bundle/stat_db_admin.json`, `stat_db_blitz_bad_mongo.json` — per-database and per-collection statistics: document counts, sizes and collection scans.
- `bundle/security_snapshot.json` — authorization flag, users with database and role names, authentication mechanisms, TLS, `bindIp`, audit log and the filtered command-line engine options.

## How to open

Clone the repository and open the HTML file in a browser:

```bash
git clone https://github.com/emerichunter/mgblitzaudit-examples.git
cd mgblitzaudit-examples
xdg-open reports/mg_report.html   # or just double-click it
```

The report is a single file: no server, no build step, no account, and no network. Every stylesheet and script is inline, fonts fall back to the ones your system already has, so a report opens identically on an air-gapped machine.

## What the bundle is

The bundle is the JSON the client sends back: about 148 KB for this three-node replica set. It contains metadata and statistics only — no documents, no filter predicates (query shapes are hashed with SHA-256), no passwords and no password hashes. Accounts are described by database, role names and authentication mechanism type (`SCRAM-SHA-256`, `MONGODB-X509`, ...), never by a credential. The connection string is stored redacted as `mongodb://host:port/?authSource=admin`. It is safe to review before sending.

## Reproduce it

The demo cluster is disposable and the seed is idempotent. The collector is public; the report engine is not.

```bash
# 1. Start a throwaway three-node replica set (MongoDB 8.0)
docker network create blitzmg
for i in 1 2 3; do
  docker run -d --name "mongo$i" --hostname "mongo$i" --network blitzmg \
    mongo:8.0 --replSet rs0 --bind_ip_all --wiredTigerCacheSizeGB 0.25
done
docker exec mongo1 mongosh --quiet --eval \
  'rs.initiate({_id:"rs0",members:[{_id:0,host:"mongo1:27017"},{_id:1,host:"mongo2:27017"},{_id:2,host:"mongo3:27017"}]})'

# 2. Plant the demo issues
docker cp demo/seed-ALL.js mongo1:/tmp/seed-ALL.js
docker exec mongo1 mongosh mongodb://mongo1:27017/admin --file /tmp/seed-ALL.js

# 3. Wait at least 120 s (the $indexStats window), then run the collector from the public
#    collect repository and replay the bundle with the engine (the engine is not public)
./mg_collect.sh --host localhost --port 27017
python3 mg_report.py --bundle ./bundle
```

The reports in this repository were generated with this flow against MongoDB `8.0.40`. The seed enables the profiler only while it generates its digest, then sets it back to `0` and drops `system.profile`; no profiler is left running.

## Supported versions

| Version | Replica set | Authenticated RS | Sharded cluster |
|---|---|---|---|
| MongoDB 6.0 | Validated live | Validated live | Commands exist; matrix to replay |
| MongoDB 7.0 | Validated live | Validated live | Commands exist; matrix to replay |
| MongoDB 8.0 | Validated live | Validated live | Validated live (8.0.40) |

The sample fixture is a MongoDB `8.0.40` replica set. The bundle format and the
report are identical across 6.0, 7.0 and 8.0; replica-set and keyfile
authentication bundles are validated live on all three majors. The **sharded**
path is validated live on **8.0.40 only** — the sharded 6.0 / 7.0 matrix is not
replayed yet (version images to re-pull, tight disk), so it is unverified rather
than supported. This sample bundle has the profiler off, so its report shows the
*Profiling digest* (hashed shapes) but no *server profile* subsection; that
subsection appears only for bundles collected while the profiler was active.

## What the report does not do

- It is not a compliance certification.
- It is not a penetration test.
- It is not data profiling: it does not read or judge the content of your documents.
- It does not replay a command on the server; the analysis is strictly offline.

## License

MIT — see [LICENSE](LICENSE).
