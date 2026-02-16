# Roadmap

Planned features tracked as GitHub Discussions. Priorities reflect implementation complexity, user impact, and dependency readiness.

## P0 — Critical

| Feature | Discussion | Status | Notes |
|---------|------------|--------|-------|
| `step_filter()` | [#172](https://github.com/orgs/metasurveyr/discussions/172) | Proposed | Missing fundamental step type. Required for self-contained recipes. |

## P1 — High Priority

| Feature | Discussion | Status | Notes |
|---------|------------|--------|-------|
| Parallel `bake_steps()` / `workflow()` | [#173](https://github.com/orgs/metasurveyr/discussions/173) | Proposed | `future`/`future.apply` already in Suggests, unused. |
| `workflow_table()` with `gt` | [#174](https://github.com/orgs/metasurveyr/discussions/174) | Proposed | `gt` already in Suggests, unused. Closes data→publication loop. |
| Recipe versioning + `recipe_diff()` | [#175](https://github.com/orgs/metasurveyr/discussions/175) | Proposed | Semver for recipes, structural diffing between versions. |
| `step_validate()` | [#176](https://github.com/orgs/metasurveyr/discussions/176) | Proposed | Declarative data quality checks within the pipeline. |

## P2 — Medium Priority

| Feature | Discussion | Status | Notes |
|---------|------------|--------|-------|
| Multi-country catalog support | [#177](https://github.com/orgs/metasurveyr/discussions/177) | Proposed | Abstract ANDA into `CatalogProvider` interface. EPH (AR) as pilot. |
| Intelligent caching | [#178](https://github.com/orgs/metasurveyr/discussions/178) | Proposed | `digest` already in Suggests, unused. Hash-based step/workflow cache. |
| Provenance tracking | [#179](https://github.com/orgs/metasurveyr/discussions/179) | Proposed | Full data lineage from source file to estimation result. |
| `step_pivot()` | [#180](https://github.com/orgs/metasurveyr/discussions/180) | Proposed | Reshape via `data.table::melt`/`dcast`. `melt` already imported. |

## Unused Suggests Dependencies

These packages are declared in `DESCRIPTION` Suggests but have no references in `R/` source code:

| Package | Potential Use |
|---------|--------------|
| `future` + `future.apply` | Parallel `bake_steps()`, `workflow()` over survey lists |
| `gt` | Formatted estimation tables with CI, export to Word/PDF |
| `digest` | Step/workflow hashing for cache invalidation |
| `DBI` | Disk-backed cache via SQLite |
| `parallel` | Alternative parallelism backend |

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| 0.0.7 | 2026-02 | `metasurvey_version` in serialization, security hardening, Shiny memory leak fix |
| 0.0.6 | 2026-01 | Complete roxygen2 documentation (`@return`, `@examples`), CI fixes |
| 0.0.5 | 2025 | AST engine removed, Recipe/Workflow ecosystem, REST API, ANDA, Shiny app |
| 0.0.3 | 2024 | Incremental |
| 0.0.1 | 2024 | Initial release |
