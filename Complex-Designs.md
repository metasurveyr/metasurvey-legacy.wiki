# Complex Designs

metasurvey supports stratified multistage designs, bootstrap replicate weights, rotating panels, and pooled multi-survey estimation.

## Sampling Design Construction

Designs are lazy-initialized. `Survey$new()` does **not** call `survey::svydesign()`. The design is materialized on first access via `design_active` or when `workflow()` needs it.

### Simple Random Sampling

```r
svy <- Survey$new(
  data = dt,
  edition = "2023", type = "ech",
  psu = NULL,                    # NULL → ~1 (SRS)
  engine = "data.table",
  weight = add_weight(annual = "peso")
)
```

### Clustered Design with PSU

```r
svy <- Survey$new(
  data = dt,
  edition = "2023", type = "ech",
  psu = ~cluster_id,             # formula specifying PSU variable
  engine = "data.table",
  weight = add_weight(annual = "peso")
)
```

Internally this produces: `survey::svydesign(ids = ~cluster_id, weights = ~peso, data = dt)`

### Design Inspection

```r
cat_design(svy)       # prints design summary
cat_design_type(svy)  # "svydesign" or "svrepdesign"
```

## Replicate Weights (Bootstrap)

For surveys distributed with bootstrap replicate weight columns (common in Latin American household surveys):

```r
svy <- Survey$new(
  data = dt,
  edition = "2023", type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "pesoano")
)

svy <- add_replicate(
  svy,
  type = "annual",                # which estimation type gets replicate weights
  repweights = "w_rep_[0-9]+",   # regex matching replicate weight columns
  rscales = 1,
  scale = 1,
  type_rep = "bootstrap"          # passed to survey::svrepdesign as type
)
```

This creates a `survey::svrepdesign` instead of `svydesign` for the `"annual"` estimation type. The replicate weights are identified by regex pattern matching against column names.

**Supported replicate types:** `"bootstrap"`, `"JK1"`, `"JKn"`, `"BRR"`, `"Fay"` — anything accepted by `survey::svrepdesign(type = ...)`.

## Weight Specification

`add_weight()` maps estimation types to weight column names:

```r
w <- add_weight(
  annual = "pesoano",
  monthly = "pesomes",
  quarterly = "pesotri"
)
```

`resolve_weight_spec()` resolves the correct weight for a given estimation type:

```r
resolve_weight_spec(svy, "annual")
#> "pesoano"
```

## RotativePanelSurvey

Models rotating panel designs where a fraction of the sample is replaced each period.

### Construction

```r
# Implantation (base sample)
impl <- Survey$new(
  data = wave1_data,
  edition = "2023M01", type = "ech",
  engine = "data.table",
  weight = add_weight(monthly = "pesomes")
)
impl$periodicity <- "monthly"

# Follow-up waves
fu1 <- Survey$new(
  data = wave2_data,
  edition = "2023M02", type = "ech",
  engine = "data.table",
  weight = add_weight(monthly = "pesomes")
)

panel <- RotativePanelSurvey$new(
  implantation = impl,
  follow_up = list(fu1),
  type = "ech",
  default_engine = "data.table",
  steps = list(),
  recipes = list(),
  workflows = list(),
  design = NULL
)
```

### Level-Targeted Steps

```r
# Apply only to implantation
panel |> step_compute(x = a + b, .level = "implantation")

# Apply only to follow-ups
panel |> step_compute(x = a + b, .level = "follow_up")

# Apply to all (default)
panel |> step_compute(x = a + b) |> bake_steps()
```

### Accessors

```r
get_implantation(panel)  # returns Survey
get_follow_up(panel)     # returns list of Surveys
```

## PoolSurvey

Groups surveys by temporal hierarchy for pooled estimation.

### Construction

```r
# Nested structure: period → group → surveys
pool <- PoolSurvey$new(list(
  annual = list(
    "2023" = list(svy_jan, svy_feb, svy_mar, ..., svy_dec),
    "2024" = list(svy_jan_24, svy_feb_24, ...)
  )
))
```

### Operations

```r
# Steps propagate to all contained surveys
pool |>
  step_compute(income_pc = income / persons) |>
  bake_steps()

# Extract individual surveys
surveys <- extract_surveys(pool)

# Workflow uses pooled methodology
workflow(pool, svymean(~income_pc), estimation_type = "annual")
```

## Time Pattern Detection

metasurvey auto-detects periodicity from edition strings:

```r
extract_time_pattern("2023")       # list(type = "annual", year = 2023)
extract_time_pattern("2023T1")     # list(type = "quarterly", year = 2023, quarter = 1)
extract_time_pattern("2023M01")    # list(type = "monthly", year = 2023, month = 1)
extract_time_pattern("2019_2021")  # list(type = "multiannual", years = c(2019, 2021))

validate_time_pattern("2023")      # TRUE
validate_time_pattern("invalid")   # FALSE
```

`group_dates()` groups edition strings by period for PoolSurvey construction.

## Data Loading

```r
# Single survey from file
svy <- load_survey(path = "ech_2023.sav", type = "ech", edition = "2023")

# Panel from directory pattern
panel <- load_panel_survey(path = "data/", type = "ech", pattern = "ech_2023_*.sav")

# Built-in example
svy <- load_survey_example()
```

`load_survey()` supports formats via `haven` (.sav, .dta), `foreign` (.dbf), `openxlsx` (.xlsx), `archive` (.zip), and `rio` as fallback.
