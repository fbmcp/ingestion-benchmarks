# ingestion-benchmarks

Benchmark harnesses, raw telemetry, aggregated metrics, charts, and published reports measuring data ingestion performance across the `fbmcp-suite`.

Full documentation map: [index.md](./index.md)

## What This Repository Contains

- **Published reports (root directory)**: Benchmark reports in PDF, DOCX, and Apple Pages formats for December 2, December 3, and December 6, 2026.
- **Archive ingestion runs (`runs/2026-12-05*`, `runs/2026-12-06`)**: End-to-end Docker stack runs measuring `fbmcp-w` (`fbme`, `fbmp`, `fbmdr`) -> `fbmcp-c` -> PostgreSQL 17 over 47 compressed archives (21.58 GB unpacked XML per scan, 7 concurrent workflows, 6,752,456 ingested rows). Includes container CPU/memory telemetry, PostgreSQL storage measurements, portal API query latency (`latency.py`), and chart/report generation scripts (`charts.py`, `report.js`).
- **Source reader runs (`runs/2026-12-21-sources`, `runs/2026-12-21-sources-relay`)**: Native library and end-to-end `fbmcp-w` benchmarks for `fbma` (paged HTTP/JSON API) and `fbmq` (PostgreSQL, MySQL, MariaDB, SQL Server, SQLite, DuckDB) compared against `fbmp` reading `events.jsonl` over 10,000,000 records.

## Repository Layout

```text
ingestion-benchmarks/
├── README.md
├── index.md
├── AGENTS.md
├── LICENSE
├── .gitignore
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

## Quick Start

### End-to-End Archive Ingestion Run (`runs/2026-12-06/scripts/`)

Requires a local `fbmcp-docker` stack (`docker-compose.yml` + `paths.override.yml`), the 7 workflow definitions in `fbmcp-workflows/alwayson`, and archive files in `fbmcp-docker/fbmcp-docker/input`.

```bash
cd runs/2026-12-06
python3 scripts/bench.py
python3 scripts/metrics.py
python3 scripts/latency.py
python3 scripts/charts.py
node scripts/report.js scripts/logo.png
```

### Source Reader Benchmark Run (`runs/2026-12-21-sources/scripts/`)

Requires Docker, CMake, sibling repositories (`fbmq`, `fbma`, `fbmcp-w`, `fbmcp-docker`), and a license folder containing `fbmcp-w.lic`, `fbme.lic`, `fbmp.lic`, `fbmdr.lic`, `fbma.lic`, and `fbmq.lic`.

```bash
cd runs/2026-12-21-sources
LICENSE_DIR=/path/to/licenses scripts/run-all.sh
```

Environment variables supported by `run-all.sh`: `ROWS` (default `10000000`), `RUNS` (default `5`), `FBMCP_CPUS` (default `5.5`), and `KEEP_SERVERS=1` to leave database containers running after completion.

## Documentation

See [index.md](./index.md) for the complete list of architecture and feature documents.
