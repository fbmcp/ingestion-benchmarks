# Archive Ingestion Benchmarks

End-to-end ingestion benchmarks measuring the full `fbmcp-docker` stack (`fbmcp-w` -> `fbmcp-c` -> PostgreSQL 17) over 47 compressed log archives and 7 concurrent always-on workflows.

## Runs Included

| Run Directory | Timestamp (UTC) | `fbmcp-w` Version | Wall Time | Throughput (rows/s) | XML Streamed (MB/s) | CPU Avg / Peak (cores) | Mem Peak (GiB) | PG DB / WAL / Dir (MB) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `runs/2026-12-05` | `2026-12-05T08:27:17.089Z` | `2.0.0.0` | `36.03 s` | `187,389` | `4,191.6` | `2.49 / 4.26` | `2.01` | `199.3 / 218.1 / 441.1` |
| `runs/2026-12-05-rules` | `2026-12-05T08:39:09.399Z` | `2.0.0.0` | `40.71 s` | `165,868` | `3,710.2` | `2.93 / 5.46` | `2.23` | `458.2 / 553.6 / 1,035.6` |
| `runs/2026-12-05-rules-rollup-fix` | `2026-12-05T08:49:25.443Z` | `2.0.0.0` | `40.22 s` | `167,905` | `3,755.8` | `2.69 / 4.26` | `2.23` | `284.2 / 335.5 / 643.5` |
| `runs/2026-12-06` | `2026-12-06T14:30:47.798Z` | `2.0.0.0` | `46.87 s` | `144,070` | `3,222.6` | `2.78 / 4.90` | `2.14` | `289.3 / 335.5 / 648.6` |

All four runs ingested the exact same dataset:
- **Archives**: 47 compressed files (`.cab` / `.zip`, `359,245,427` bytes total in `charts.py`)
- **Unpacked XML per scan**: `21,577,389,182` bytes (21.58 GB)
- **Total XML streamed across 7 workflows**: `151,041,724,274` bytes (151.04 GB)
- **Total rows ingested**: `6,752,456` (`rowsRejected: 0`, `failures: 0`, `malformed: 0`)
- **Agent concurrency**: `maxConcurrentRuns: 4`, `FBMCP_CPU_CORES=5.5`, `FBMCP_SEGMENT_WINDOW=16`
- **Host environment (`2026-12-06/raw/environment.txt`)**: Apple M4 (10 cores, 24 GiB host RAM), macOS 15.7.9, Docker Desktop 29.5.3 (10 VM CPUs, ~11.67 GiB VM RAM), PostgreSQL 17.12 (`shared_buffers=2GB`).

## Workflows Measured

Each run submits 7 work items via `POST /api/v1/work` targeting `docker-agent-01`. Per-workflow row counts are identical across all four runs (verified in `runs/2026-12-06/raw/integrity.txt`):

| Workflow ID | Display Name | Rows | `2026-12-06` Duration | `2026-12-06` Queued | `2026-12-06` Log MB/s |
| --- | --- | --- | --- | --- | --- |
| `always-on-warnings` | Warnings | `6,678,632` | `35.47 s` | `8.02 s` | `608.3` |
| `always-on-errors` | All Errors | `34,493` | `15.05 s` | `0.18 s` | `1,434.0` |
| `always-on-other-exceptions` | Other Exceptions | `23,211` | `7.64 s` | `0.15 s` | `2,825.2` |
| `always-on-xfs-deposit-errors` | Specific Category B Errors | `9,771` | `33.03 s` | `9.80 s` | `653.2` |
| `always-on-xfs-dispense-errors` | Specific Category A Errors | `6,277` | `34.51 s` | `12.09 s` | `625.2` |
| `always-on-reboots` | Reboots | `68` | `9.70 s` | `0.14 s` | `2,223.7` |
| `always-on-ueh-exceptions` | Unhandled Exceptions | `4` | `11.98 s` | `0.12 s` | `1,801.0` |

## Harness Scripts

### `scripts/dc.sh` and `scripts/paths.override.yml`
Runs `docker compose -p fbmcp-docker -f docker-compose.yml -f paths.override.yml` from `/Users/ioannis/Documents/GitHub/fbmcp-docker/fbmcp-docker`. `paths.override.yml` maps service build contexts (`fbmcp-c`, `daph`, `fbmcp-query`, `fbmcp-assist`, `fbmcp-w` with additional contexts `fbme`, `fbmp`, `fbmdr`, plus `fbmcp-admin` in `2026-12-06`) to their sibling directories under `/Users/ioannis/Documents/GitHub/`.

### `scripts/bench.py`
1. Authenticates to Keycloak (`http://localhost:8080/realms/fbmcp/protocol/openid-connect/token`, `client_id=fbmcp-portal`, demo `admin` user).
2. Uploads the 7 JSON files from `/Users/ioannis/Documents/GitHub/fbmcp-workflows/alwayson` via `PUT /api/v1/workflows/{wf}/config` with `If-None-Match: *`.
3. Starts `fbmcp-w` via `dc.sh up -d fbmcp-w` and polls `GET /api/v1/agents` until `docker-agent-01` is online with all 7 workflows registered.
4. Starts a background thread sampling `docker stats --no-stream` every 1 second across `fbmcp-docker-*` containers (with a 5-second idle lead-in and 5-second post-run tail).
5. Lists `.cab` and `.zip` files in `/Users/ioannis/Documents/GitHub/fbmcp-docker/fbmcp-docker/input` and creates one work item per workflow via `POST /api/v1/work`.
6. Polls `GET /api/v1/work?PageSize=100` every second until all 7 items reach `finished`, `cancelled`, or `abandoned` (1-hour timeout), fetches each run record via `GET /api/v1/runs/{runId}`, and writes `bench.json` and `samples.json`.

### `scripts/metrics.py`
Reads `raw/bench.json`, `raw/samples.json`, and `raw/pg_{db,wal,dir}.txt` (in `2026-12-06`; `2026-12-05` had WAL and data-dir bytes hardcoded). Computes wall time from earliest `work.createdAt` to latest `work.finishedAt`, aggregates per-workflow throughput and HTTP payload metrics, filters `docker stats` samples to the `[created, finished]` window, writes `metrics.json`, and prints a Markdown summary table.

### `scripts/latency.py` (`2026-12-06` only)
Times 8 `fbmcp-c` portal API endpoints over the 6,752,456 ingested rows (1 cold call followed by 10 warm calls each) and writes `raw/latency.json`:

| Endpoint Case | Path | Cold (ms) | Warm Median (ms) | Warm p95 (ms) |
| --- | --- | --- | --- | --- |
| Totals by day (all workflows, 17 days) | `/api/v1/summaries/totals` | `20.1` | `2.0` | `3.3` |
| Totals by terminal (all workflows, 17 days) | `/api/v1/summaries/totals` | `1.8` | `1.8` | `2.0` |
| Histogram 24 h by workflow | `/api/v1/rows/histogram` | `21.6` | `1.0` | `1.7` |
| Histogram 1 h by terminal | `/api/v1/rows/histogram` | `2.4` | `1.1` | `1.3` |
| Rows page, one workflow | `/api/v1/rows` | `20.3` | `12.4` | `16.5` |
| Rows page, attribute filter `level=12` | `/api/v1/rows` | `36.8` | `24.2` | `28.5` |
| Single row by id | `/api/v1/rows/4819461` | `14.4` | `3.4` | `7.9` |
| Numeric series `level` 24 h | `/api/v1/rows/series` | `12.8` | `1.2` | `1.6` |
