# Internal Architecture

`ingestion-benchmarks` is a self-contained archive of benchmark harnesses, raw run outputs, normalized metrics, charts, and published reports for `fbmcp-suite`.

## Repository Layout

```text
ingestion-benchmarks/
├── data-ingestion-benchmark-2026-Dec-02.pdf
├── data-ingestion-benchmark-2026-Dec-03.{docx,pages,pdf}
├── data-ingestion-benchmark-2026-Dec-06.{docx,pages,pdf}
├── docs/
│   ├── architecture.md
│   ├── system-architecture.md
│   └── features/
│       ├── archive-ingestion-benchmarks.md
│       ├── source-reader-benchmarks.md
│       └── published-reports.md
└── runs/
    ├── 2026-12-05/
    ├── 2026-12-05-rules/
    ├── 2026-12-05-rules-rollup-fix/
    ├── 2026-12-06/
    ├── 2026-12-21-sources/
    └── 2026-12-21-sources-relay/
```

## Two Benchmark Families

The `runs/` directory contains two distinct benchmark harnesses. Each run stores a snapshot of the exact scripts used to produce its outputs so that historical results remain reproducible and auditable.

### 1. Full-Stack Archive Ingestion (`2026-12-05*`, `2026-12-06`)

Measures end-to-end ingestion through the complete Docker Compose stack (`fbmcp-w` -> `fbmcp-c` -> PostgreSQL 17, alongside Keycloak, `daph`, `fbmcp-query`, `fbmcp-assist`, and `fbmcp-admin`).

Per-run directory structure:
- `scripts/bench.py` — Uploads 7 workflow configs to `fbmcp-c`, starts `fbmcp-w`, polls `docker stats` every second, submits 7 work items covering 47 archives, waits for completion, and writes `bench.json` and `samples.json`.
- `scripts/dc.sh` — Wrapper invoking `docker compose -p fbmcp-docker -f docker-compose.yml -f paths.override.yml`.
- `scripts/paths.override.yml` — Build-context override pointing `fbmcp-docker` service builds at sibling repositories under `/Users/ioannis/Documents/GitHub/`.
- `scripts/metrics.py` — Aggregates `raw/bench.json`, `raw/samples.json`, and `raw/pg_*.txt` into `metrics.json` and prints a Markdown summary table.
- `scripts/latency.py` (`2026-12-06` only) — Measures cold and warm (10 calls) latency across 8 `fbmcp-c` portal API endpoints and writes `raw/latency.json`.
- `scripts/charts.py` (`2026-12-06` only) — Renders 6 matplotlib PNG figures into `charts/fig1_volume.png` through `charts/fig6_latency.png`.
- `scripts/report.js` (`2026-12-06` only) — Node.js script using the `docx` library to assemble `data-ingestion-benchmark-2026-Dec-06.docx` from `metrics.json`, `raw/samples.json`, `raw/latency.json`, `scripts/logo.png`, and `charts/*.png`.
- `raw/` — Unprocessed JSON payloads (`bench.json`, `samples.json`, `latency.json`), container logs (`fbmcp-w.log`, `fbmcp-c.log`, `run.log`, `build.log`), PostgreSQL size snapshots (`pg_db.txt`, `pg_wal.txt`, `pg_dir.txt`, `pg_breakdown.txt`), row-count checks (`integrity.txt`), and environment/git metadata (`commits.txt`, `environment.txt`).
- `metrics.json` — Normalized run summary with top-level totals, `agent` metadata (versions, licenses, `maxConcurrentRuns`), per-container CPU/memory stats (`containers`), PostgreSQL byte counts (`pgDatabaseBytes`, `pgWalBytes`, `pgDataDirBytes`), and per-workflow metrics (`workflows[]`).

### 2. Source Reader Benchmarks (`2026-12-21-sources`, `2026-12-21-sources-relay`)

Measures database (`fbmq`) and HTTP API (`fbma`) ingestion both at the C++ library layer (`fbmq_bench`, `fbma_bench`) and end-to-end inside the `fbmcp-w` container (`fbmcp run` with `fbmdr`'s `null` reporter) against a JSONL file parity case (`fbmp`).

Per-run directory structure:
- `scripts/run-all.sh` — Orchestrator that starts ephemeral Docker database containers (`postgres:17`, `mysql:8.4`, `mariadb:11`, `mcr.microsoft.com/mssql/server:2022-latest`) with random per-run passwords on loopback ports, builds `fbmq_bench` and `fbma_bench` in Release mode via CMake, executes all library benchmarks, generates JSONL/API files if absent, runs `e2e.py`, and generates `metrics.json` and `raw/tables.md`.
- `scripts/gen_data.py` — Generates `data/<rows>/input/events.jsonl` and `data/<rows>/api/p1.json`..`pN.json` (5,000 records per page by default) matching the schema and timestamp sequence created by `fbmq_bench`.
- `scripts/e2e.py` — Generates 8 schema-version-7 workflow JSON files (`db-postgres`, `db-mysql`, `db-mariadb`, `db-sqlserver`, `db-sqlite`, `db-duckdb`, `api-paged`, `file-jsonl`) and `fbmcp.json`, starts an `nginx:1.27-alpine` static API server and an isolated `fbmcp-w` container (`--cpus 5.5`, `--read-only`, `--cap-drop ALL`, `--user 1654:1654`), runs each workflow `RUNS` (5) times in interleaved order, reads container CPU time from `/sys/fs/cgroup/cpu.stat`, verifies exact record counts, and writes `raw/e2e.json`.
- `scripts/metrics.py` — Parses `raw/fbma.txt`, `raw/fbmq-*.txt`, and `raw/e2e.json` into `metrics.json` and Markdown tables (`raw/tables.md`).
- `data/` — Gitignored generated datasets (`events.db`, `events.duckdb`, `events.jsonl`, `api/p*.json`, `agent/`, `nginx.conf`). `2026-12-21-sources-relay/data` is a symlink to `../2026-12-21-sources/data` so the follow-up run reuses the exact 10,000,000-row input files.
- `raw/` — Library benchmark stdout captures (`fbma.txt`, `fbmq-{duckdb,mariadb,mysql,postgres,sqlite,sqlserver}.txt`), end-to-end JSON (`e2e.json`), formatted Markdown tables (`tables.md`), and host/git snapshots (`commits.txt`, `environment.txt`, `environment-floors.txt`).
- `metrics.json` — Two-section JSON object:
  - `library`: Map of engine name (`fbma`, `fbmq-duckdb`, `fbmq-mariadb`, `fbmq-mysql`, `fbmq-postgres`, `fbmq-sqlite`, `fbmq-sqlserver`) to benchmark cases (`case`, `seconds`, `mPerSec`, `note`).
  - `endToEnd`: Map of workflow ID to aggregated multi-run stats (`runs`, `failed`, `records`, `bestSeconds`, `medianSeconds`, `worstSeconds`, `spreadPct`, `recordsPerSec`, `cpuSeconds`, `cores`, `wallSeconds`, `source`, `vsJsonl`).

## Data Flow Inside a Benchmark Run

```text
Archive ingestion runs (2026-12-05*, 2026-12-06):
  bench.py + dc.sh -> raw/bench.json, raw/samples.json
  psql / du checks -> raw/pg_db.txt, raw/pg_wal.txt, raw/pg_dir.txt, raw/pg_breakdown.txt, raw/integrity.txt
  latency.py       -> raw/latency.json
  metrics.py       -> metrics.json
  charts.py        -> charts/fig1_volume.png .. charts/fig6_latency.png
  report.js        -> data-ingestion-benchmark-2026-Dec-06.docx

Source reader runs (2026-12-21-sources*):
  run-all.sh       -> fbmq_bench / fbma_bench -> raw/fbmq-*.txt, raw/fbma.txt
                   -> gen_data.py -> data/10000000/{input/events.jsonl, api/p*.json}
                   -> e2e.py -> raw/e2e.json
                   -> metrics.py -> metrics.json, raw/tables.md
```

## Ignored Artifacts

`.gitignore` excludes `runs/*/data/`, `runs/*/data`, and `.DS_Store`. Large generated benchmark tables, JSONL files, and API page trees are rebuilt by `fbmq_bench` and `gen_data.py` rather than committed to git.
