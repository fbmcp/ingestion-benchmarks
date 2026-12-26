# Documentation Index

Complete map of all documentation in `ingestion-benchmarks`.

## Root Documents

- [README.md](./README.md) — Flat overview of repository contents, directory layout, and quick-start commands for running the benchmark harnesses.
- [AGENTS.md](./AGENTS.md) — Mandatory rules for agents editing or documenting this repository, including style constraints and data-grounding requirements.

## Architecture

- [docs/architecture.md](./docs/architecture.md) — Internal structure of `ingestion-benchmarks`, including run directory conventions, raw telemetry artifacts, `metrics.json` schemas, and report-generation scripts.
- [docs/system-architecture.md](./docs/system-architecture.md) — How `ingestion-benchmarks` fits into the `fbmcp-suite` topology and measures the ingestion pipeline across native engines, `fbmcp-w`, `fbmcp-c`, and PostgreSQL.

## Features

- [docs/features/archive-ingestion-benchmarks.md](./docs/features/archive-ingestion-benchmarks.md) — End-to-end Docker stack archive ingestion harness (`bench.py`, `dc.sh`, `metrics.py`, `latency.py`) and verified results across the December 5–6, 2026 runs.
- [docs/features/source-reader-benchmarks.md](./docs/features/source-reader-benchmarks.md) — Native library and `fbmcp-w` end-to-end source reader harness (`run-all.sh`, `gen_data.py`, `e2e.py`, `metrics.py`) for `fbma` and `fbmq` across the December 21, 2026 runs.
- [docs/features/published-reports.md](./docs/features/published-reports.md) — Published PDF, DOCX, and Apple Pages benchmark reports at the repository root and the `charts.py` / `report.js` generation pipeline.

## Benchmark Run Directories

- [runs/2026-12-05/README.md](./runs/2026-12-05/README.md) — Baseline end-to-end archive ingestion run (`fbmcp-w 2.0.0.0`, 47 archives, 7 workflows).
- [runs/2026-12-05-rules/README.md](./runs/2026-12-05-rules/README.md) — End-to-end archive ingestion run with rules enabled.
- [runs/2026-12-05-rules-rollup-fix/README.md](./runs/2026-12-05-rules-rollup-fix/README.md) — End-to-end archive ingestion run with rules and rollup storage fix.
- [runs/2026-12-06/README.md](./runs/2026-12-06/README.md) — Full archive ingestion run with rules, storage breakdown, portal API latency, charts, and DOCX report generation.
- [runs/2026-12-21-sources/README.md](./runs/2026-12-21-sources/README.md) — Native library and end-to-end source reader benchmark run (`fbmcp-w 4.0.0`, `fbma 4.0.0`, `fbmq 4.0.0`) over 10,000,000 rows.
- [runs/2026-12-21-sources-relay/README.md](./runs/2026-12-21-sources-relay/README.md) — Follow-up source reader benchmark run reusing the `2026-12-21-sources` dataset via symlink.
