# Roadmap

Planned features tracked as GitHub Discussions. Priorities reflect implementation complexity, user impact, and dependency readiness.

## P0 -- Critical

| Feature | Discussion | Status | Notes |
|---------|------------|--------|-------|
| `step_filter()` | [#172](https://github.com/orgs/metasurveyr/discussions/172) | Proposed | Missing fundamental step type. Required for self-contained recipes. |

## P1 -- High Priority

| Feature | Discussion | Status | Notes |
|---------|------------|--------|-------|
| Parallel `bake_steps()` / `workflow()` | [#173](https://github.com/orgs/metasurveyr/discussions/173) | Proposed | Needs `future`/`future.apply` (not currently in Suggests). |
| `workflow_table()` with `gt` | [#174](https://github.com/orgs/metasurveyr/discussions/174) | Proposed | Needs `gt` (not currently in Suggests). Closes data to publication loop. |
| Recipe versioning + `recipe_diff()` | [#175](https://github.com/orgs/metasurveyr/discussions/175) | Proposed | Semver for recipes, structural diffing between versions. |
| STATA cross-validation | [#168](https://github.com/metasurveyr/metasurvey/issues/168) | Open | Validate metasurvey results match STATA output on same data. |

## P2 -- Medium Priority

| Feature | Discussion | Status | Notes |
|---------|------------|--------|-------|
| Multi-country catalog support | [#177](https://github.com/orgs/metasurveyr/discussions/177) | Proposed | Abstract ANDA into `CatalogProvider` interface. EPH (AR) as pilot. |
| Intelligent caching | [#178](https://github.com/orgs/metasurveyr/discussions/178) | Proposed | `digest` already in Suggests. Hash-based step/workflow cache. |
| Provenance tracking | [#179](https://github.com/orgs/metasurveyr/discussions/179) | Proposed | Full data lineage from source file to estimation result. |
| `step_pivot()` | [#180](https://github.com/orgs/metasurveyr/discussions/180) | Proposed | Reshape via `data.table::melt`/`dcast`. |
| Tidyverse engine | [#147](https://github.com/metasurveyr/metasurvey/issues/147) | Open | Evaluate dplyr/tibble as alternative engine. |
| `view_graph` redesign | [#141](https://github.com/metasurveyr/metasurvey/issues/141) | Open | R6 `GraphViewer` class with pluggable renderers. |

## P3 -- Low Priority / STATA Integration

| Feature | Discussion | Status | Notes |
|---------|------------|--------|-------|
| `statar` complement | [#184](https://github.com/orgs/metasurveyr/discussions/184) | Proposed | Convenience functions for exploratory analysis. |
| Transpiler validator | [#185](https://github.com/orgs/metasurveyr/discussions/185) | Proposed | `validate_transpilation()` for STATA to metasurvey validation. |
| `statar` bridge | [#186](https://github.com/orgs/metasurveyr/discussions/186) | Proposed | Complex models in STATA, transformations in metasurvey. |

## Completed

| Feature | Version | Notes |
|---------|---------|-------|
| `step_validate()` | v0.0.18 | Declarative data quality checks within the pipeline. ([#176](https://github.com/orgs/metasurveyr/discussions/176)) |
| Stars + comments + backlinks | v0.0.18 | Rate (1-5) and comment on recipes/workflows. Auto-linking via `depends_on_recipes`. |
| `optimize_steps()` | v0.0.18 | Collapse consecutive `step_compute()` calls. ([#194](https://github.com/metasurveyr/metasurvey/issues/194)) |
| CRAN submission | v0.0.17 | Submitted 2026-02-17. 0 errors, 0 warnings, 1 NOTE (size). |
| Indicators API | v0.0.17 | `/indicators` endpoints with traceability. Feature-gated. |
| Compute worker | v0.0.17 | Docker service for on-demand estimation with private microdata. |
| Self-hosting guide | v0.0.17 | Vignette with Docker Compose deployment and hybrid mode. |
| `crayon` to `cli` | v0.0.16 | Terminal output coloring migrated. |
| `httr` to `httr2` | v0.0.16 | HTTP requests migrated to pipe-based API. |
| `strata` support | v0.0.15 | `strata` parameter in `Survey$new()`. |
| International surveys | v0.0.15 | Vignette with ECH, EPH, CASEN, PNADc, CPS, ENIGH, DHS. |
| dplyr UX alignment | v0.0.14 | `.copy` prefix, state predicates, required `svy` argument. |
| Memory leak fix | v0.0.12 | Eliminated N-copy chain in step pipeline. |
| CRAN compliance | v0.0.8-0.0.11 | Examples, NAMESPACE, options, translations. |
| Security hardening | v0.0.7 | JWT token handling, API input validation, error sanitization. |
| Documentation | v0.0.6 | Complete roxygen2 coverage for all exports. |
| Recipe/Workflow ecosystem | v0.0.5 | REST API, Shiny explorer, ANDA integration. |

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| 0.0.18 | 2026-02 | `step_validate()`, stars/comments/backlinks, `optimize_steps()` |
| 0.0.17 | 2026-02 | Indicators API, compute worker, self-hosting, CRAN submission |
| 0.0.16 | 2026-02 | `crayon` to `cli`, `httr` to `httr2`, clean Suggests |
| 0.0.15 | 2026-02 | `strata` support, international surveys vignette |
| 0.0.14 | 2026-02 | dplyr UX alignment, breaking changes, bug fixes |
| 0.0.12 | 2026-02 | Memory leak fix, performance improvements |
| 0.0.8-0.0.11 | 2026-01/02 | CRAN compliance, security, examples, Docker |
| 0.0.7 | 2026-02 | Security hardening, Shiny memory leak fix |
| 0.0.6 | 2026-01 | Complete roxygen2 documentation |
| 0.0.5 | 2025 | AST engine removed, Recipe/Workflow ecosystem, REST API |
| 0.0.1 | 2024 | Initial release |
