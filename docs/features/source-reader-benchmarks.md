# Source Reader Benchmarks

Benchmarks measuring `fbma` (HTTP/JSON API reader) and `fbmq` (database reader across 6 engines) both as standalone native C++ libraries and end-to-end inside the `fbmcp-w` agent container, compared against `fbmp` reading JSONL files.

## Runs Included

- `runs/2026-12-21-sources` — Initial 10,000,000-row run on `fbmcp-w 4.0.0`, `fbma 4.0.0`, `fbmq 4.0.0`, `fbme 4.0.0`, `fbmp 4.0.0`, `fbmdr 4.0.0 (neon,curl,sqlite,xlsx)`.
- `runs/2026-12-21-sources-relay` — Follow-up 10,000,000-row run using identical harness scripts and symlinking `data -> ../2026-12-21-sources/data` so both runs read the same generated tables, JSONL file, and API page tree.

Host environment (`raw/environment.txt` in both runs): Apple M4 (10 cores, 24 GiB host RAM), Docker 29.5.3 (10 VM CPUs, ~19.75 GiB VM RAM), `postgres:17`, `mysql:8.4` (`8.4.13`, 128 MiB InnoDB buffer pool), `mariadb:11` (`11.8.10`, 128 MiB InnoDB buffer pool), and `mcr.microsoft.com/mssql/server:2022-latest`.

## Synthetic Dataset

Both `fbmq_bench` and `scripts/gen_data.py` produce 10,000,000 rows (`ROWS=10000000`) with identical schema and deterministic values:
- Columns/fields: `id` (1..10,000,000), `ts` (`2026-11-01T00:00:00.000Z` + 100 ms per row), `level` (`INFO`/`WARN`/`ERROR`), `host` (`web-0`..`web-36`), `msg` (5 rotating strings), `latency_ms`, and `status` (`200` or `500`).
- `gen_data.py` writes `data/10000000/input/events.jsonl` and 2,000 linked JSON pages (`data/10000000/api/p1.json`..`p2000.json`, 5,000 records per page, `1,515.4 MB` total over HTTP).

## Harness Scripts

### `scripts/run-all.sh`
Requires `LICENSE_DIR` pointing to a folder with all 6 license files (`fbmcp-w.lic`, `fbme.lic`, `fbmp.lic`, `fbmdr.lic`, `fbma.lic`, `fbmq.lic`). Execution flow:
1. Starts four ephemeral Docker database containers on loopback ports with fresh random passwords: `fbmq-run-pg` (`127.0.0.1:54339`), `fbmq-run-mysql` (`127.0.0.1:33071`), `fbmq-run-mariadb` (`127.0.0.1:33072`), and `fbmq-run-mssql` (`127.0.0.1:14339`). Removes them on exit unless `KEEP_SERVERS=1`.
2. Builds `ghcr.io/fbmcp/fbmcp-w:bench` via `fbmcp-docker` if not already present, and writes git commit hashes (`raw/commits.txt`) and environment details (`raw/environment.txt`).
3. Builds `fbmq_bench` and `fbma_bench` in Release mode via CMake from sibling repos `fbmq` and `fbma`.
4. Runs `fbmq_bench` across SQLite, DuckDB, PostgreSQL, MySQL, MariaDB, and SQL Server (also populating the tables) and `fbma_bench` (`10000000` rows, `5000` records/page), saving stdout to `raw/fbmq-*.txt` and `raw/fbma.txt`.
5. Runs `gen_data.py` if `events.jsonl` does not exist.
6. Runs `e2e.py` and `metrics.py`, saving `raw/e2e.json`, `metrics.json`, and `raw/tables.md`.

### `scripts/e2e.py`
- Generates 8 schema-version-7 workflow configs (`db-postgres`, `db-mysql`, `db-mariadb`, `db-sqlserver`, `db-sqlite`, `db-duckdb`, `api-paged`, `file-jsonl`) and `fbmcp.json` (`remote.enabled: false`, `report.reporters: [{"type": "null"}]`, attributes `level`, `host`, `msg`, `latency_ms`, `status`).
- Serves `data/10000000/api` from an `nginx:1.27-alpine` container (`bench-api:8080`) on Docker network `fbmq-bench`.
- Starts `ghcr.io/fbmcp/fbmcp-w:bench` with `--cpus 5.5`, `--read-only`, `--user 1654:1654`, `--cap-drop ALL`, `--security-opt no-new-privileges`.
- Executes `fbmcp run -w <wf> --json` 5 times per workflow in interleaved order, recording wall time, cgroup CPU seconds (`/sys/fs/cgroup/cpu.stat`), and record counts. Any run reading fewer than `ROWS` records is marked failed (`exit: -1`).

### `scripts/metrics.py`
Parses `raw/fbma.txt`, `raw/fbmq-*.txt`, and `raw/e2e.json` into `metrics.json` (`library` and `endToEnd` objects) and prints Markdown tables saved to `raw/tables.md`.

## Verified Results (10,000,000 Records)

### End-to-End `fbmcp-w` Throughput (`endToEnd` in `metrics.json`, best of 5 runs)

| Workflow | `2026-12-21-sources` Best | `2026-12-21-sources` Rec/s | `2026-12-21-sources-relay` Best | `2026-12-21-sources-relay` Rec/s | Relay Cores | Relay vs JSONL |
| --- | --- | --- | --- | --- | --- | --- |
| `db-duckdb` | `9.40 s` | `1,063,685` | `6.09 s` | `1,642,629` | `5.15` | `x0.66` |
| `api-paged` | `8.54 s` | `1,170,918` | `7.37 s` | `1,357,833` | `4.95` | `x0.79` |
| `db-sqlite` | `11.00 s` | `909,374` | `7.40 s` | `1,352,192` | `4.64` | `x0.80` |
| `file-jsonl` | `10.31 s` | `969,703` | `9.29 s` | `1,076,779` | `3.81` | `x1.00` |
| `db-mariadb` | `11.77 s` | `849,955` | `10.87 s` | `920,075` | `3.44` | `x1.17` |
| `db-postgres` | `13.87 s` | `720,898` | `12.13 s` | `824,123` | `3.39` | `x1.31` |
| `db-sqlserver` | `20.27 s` | `493,245` | `14.05 s` | `711,813` | `2.96` | `x1.51` |
| `db-mysql` | `21.95 s` | `455,567` | `20.59 s` | `485,728` | `1.43` | `x2.22` |

### Native Library Benchmarks (`library` in `metrics.json`, `all rows` / `every record, paged` vs driver floor)

| Engine | `2026-12-21-sources` Floor | `2026-12-21-sources` Reader | `2026-12-21-sources-relay` Floor | `2026-12-21-sources-relay` Reader |
| --- | --- | --- | --- | --- |
| `fbma` (paged) | `0.571 s` (`17.51 M/s`) | `1.636 s` (`6.11 M/s`) | `0.571 s` (`17.50 M/s`) | `1.654 s` (`6.05 M/s`) |
| `fbmq-duckdb` | `0.324 s` (`30.91 M/s`) | `4.520 s` (`2.21 M/s`) | `0.307 s` (`32.52 M/s`) | `2.478 s` (`4.04 M/s`) |
| `fbmq-sqlite` | `2.751 s` (`3.63 M/s`) | `3.582 s` (`2.79 M/s`) | `2.731 s` (`3.66 M/s`) | `3.593 s` (`2.78 M/s`) |
| `fbmq-postgres` | `5.079 s` (`1.97 M/s`) | `5.289 s` (`1.89 M/s`) | `5.254 s` (`1.90 M/s`) | `4.934 s` (`2.03 M/s`) |
| `fbmq-mariadb` | `8.213 s` (`1.22 M/s`) | `6.393 s` (`1.56 M/s`) | `7.272 s` (`1.38 M/s`) | `5.117 s` (`1.95 M/s`) |
| `fbmq-sqlserver` | `16.293 s` (`0.61 M/s`) | `11.828 s` (`0.85 M/s`) | `16.370 s` (`0.61 M/s`) | `9.536 s` (`1.05 M/s`) |
| `fbmq-mysql` | `17.334 s` (`0.58 M/s`) | `14.527 s` (`0.69 M/s`) | `16.231 s` (`0.62 M/s`) | `14.017 s` (`0.71 M/s`) |
