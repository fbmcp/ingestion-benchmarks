# AGENTS.md

Mandatory rules for agents working in `ingestion-benchmarks`.

## Documentation Structure

- Keep `README.md` flat and starter-friendly, with a direct link to `[index.md](./index.md)`.
- Keep `index.md` updated whenever any document is added, renamed, or removed. Every Markdown document under the repo root and `docs/` must have an entry in `index.md` with a relative link and a one-sentence description.
- Place internal repository design in `docs/architecture.md`, suite-level integration in `docs/system-architecture.md`, and per-capability documentation in `docs/features/<feature>.md`.
- Preserve historical per-run artifacts (`runs/<run-id>/raw/*`, `runs/<run-id>/metrics.json`, `runs/<run-id>/scripts/*`, `runs/<run-id>/charts/*`) as recorded unless explicitly asked to re-run or regenerate a specific run.

## Ground-Truth Rule

- Base every statement, metric, file path, script argument, container name, and schema field strictly on actual files, scripts, and JSON/text outputs present in the repository.
- Verify numbers directly from `metrics.json`, `raw/*.json`, `raw/*.txt`, or scripts before writing them into documentation.
- Do not copy claims from older reports or READMEs without confirming them against the underlying raw data or scripts.

## Prohibited Content

- Never include unimplemented items, roadmaps, or placeholders.
- Never write `TODO`, `TBD`, `FIXME`, `planned`, `future`, `coming soon`, or `left for later`.
- Never use marketing fluff or rhetorical filler such as "not only ... but also ...", "seamlessly", "leverages", or "empowers".

## Writing Style

- Write technical, simple, direct, grounded prose.
- State exact filenames, paths, CLI flags, environment variables, and numeric units (seconds, rows/s, MB/s, MiB, GiB, ms).
- Use tables for structured comparisons across runs, workflows, or database engines.

## Repository Layout and Data Hygiene

- Root published reports follow `data-ingestion-benchmark-YYYY-Mon-DD.{pdf,docx,pages}`.
- Each benchmark run lives under `runs/<run-id>/` with `scripts/`, `raw/`, `metrics.json`, and optional `charts/`.
- Large generated input datasets live under `runs/<run-id>/data/` and are ignored by `.gitignore` (`runs/*/data/` and `runs/*/data`). A run directory may symlink `data` to an earlier run's `data` directory (for example, `runs/2026-12-21-sources-relay/data -> ../2026-12-21-sources/data`).
- Never commit generated datasets, license files (`.lic`), or database passwords.
