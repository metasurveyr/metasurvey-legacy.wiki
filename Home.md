# metasurvey

An R package for reproducible survey data processing using metaprogramming. Wraps the `survey` package with R6 classes, lazy-evaluated transformation pipelines (steps, recipes, workflows), and infrastructure for publishing and discovering reusable survey processing pipelines.

## Installation

```r
# From CRAN (pending acceptance)
install.packages("metasurvey")

# Development version
remotes::install_github("metasurveyr/metasurvey")
```

**Runtime dependencies:** `data.table` (>=1.14.2), `survey` (>=4.2.1), `R6`, `httr2`, `jsonlite`, `glue`, `cli`, `lifecycle`, `methods`

**R requirement:** >= 4.1

## Core Concepts

```
Raw data --> Survey$new() --> step_*() --> bake_steps() --> workflow() --> data.table
                                 |                              |
                            recipe()                    RecipeWorkflow
                                 |                              |
                         save/publish                   save/publish
                                                              |
                                                         Indicator
                                                    (value + traceability)
```

1. **Survey** -- R6 container: `data.table` + sampling design + metadata
2. **Steps** -- Lazy transformations: `compute`, `recode`, `rename`, `remove`, `join`, `validate`
3. **Recipes** -- Serializable bundles of steps with provenance metadata
4. **Workflows** -- Captured `svymean`/`svytotal`/`svyratio`/`svyby` calls with results
5. **Indicators** -- Published estimation results with full traceability (indicator -> workflow -> recipe)

## Minimal Example

```r
library(metasurvey)

svy <- Survey$new(
  data = data.table::fread("ech_2023.csv"),
  edition = "2023", type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "pesoano")
)

svy <- svy |>
  step_compute(income_pc = ht11 / d26) |>
  step_recode(poor = as.integer(income_pc < lp)) |>
  step_validate(income_pc > 0, !is.na(poor), .action = "warn") |>
  bake_steps()

workflow(list(svy), svymean(~poor, na.rm = TRUE), estimation_type = "annual")
#>   stat  value      se     cv estimation_type survey_edition
#> 1: poor 0.1234  0.0056  0.045         annual           2023
```

## Wiki Contents

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | R6 class hierarchy, data flow, lazy evaluation internals |
| [Quick Start](Quick-Start) | End-to-end tutorial: load, transform, estimate, publish |
| [Step Pipeline](Step-Pipeline) | `step_compute`, `step_recode`, `step_rename`, `step_remove`, `step_join`, `step_validate` |
| [Recipe System](Recipe-System) | Recipe lifecycle: create, validate, serialize, registry, API |
| [Workflow System](Workflow-System) | `workflow()`, estimation types, auto-capture, reproducibility |
| [Complex Designs](Complex-Designs) | `svrepdesign`, rotating panels, `PoolSurvey`, weight specs |
| [API Reference](API-Reference) | REST endpoints, JWT auth, CRUD operations, stars, comments, indicators |
| [Indicators](Indicators) | Published estimation results with traceability |
| [Self-Hosting](Self-Hosting) | Deploy the full stack with Docker Compose |
| [Shiny Explorer](Shiny-Explorer) | Interactive recipe/workflow browser with ratings and comments |
| [Roadmap](Roadmap) | Planned features with links to GitHub Discussions |
| [FAQ](FAQ) | Common pitfalls, error resolution, performance tips |
| [Contributing](Contributing) | Dev setup, conventions, how to contribute |

## Links

- [pkgdown site](https://metasurveyr.github.io/metasurvey)
- [GitHub](https://github.com/metasurveyr/metasurvey)
- [CRAN](https://cran.r-project.org/package=metasurvey) (pending)
- [Discussions](https://github.com/orgs/metasurveyr/discussions) -- propose improvements and new features here
- [Issues](https://github.com/metasurveyr/metasurvey/issues) -- report bugs
