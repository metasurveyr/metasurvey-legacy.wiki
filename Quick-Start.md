# Quick Start

## 1. Construct a Survey Object

```r
library(metasurvey)

dt <- data.table::fread("microdata.csv")

svy <- Survey$new(
  data = dt,
  edition = "2023",
  type = "ech",
  psu = NULL,                          # NULL → simple random sampling
  engine = "data.table",
  weight = add_weight(annual = "w_ano", monthly = "w_mes")
)
```

`add_weight()` returns a named list mapping estimation types to weight column names. The design (`svydesign`) is **not** constructed here — it's deferred until needed.

Alternative — functional constructor:

```r
svy <- survey_empty(type = "ech", edition = "2023") |>
  set_data(dt)
```

## 2. Apply Steps

Steps are lazy by default. They record transformations without executing them.

```r
svy <- svy |>
  step_compute(income_pc = ht11 / d26) |>
  step_recode(poor = as.integer(income_pc < poverty_line)) |>
  step_rename(department = dpto) |>
  step_remove(ht11, d26) |>
  bake_steps()  # ← materializes all pending steps
```

At this point `get_data(svy)` contains the transformed `data.table` with columns `income_pc`, `poor`, `department` added and `ht11`, `d26` removed.

## 3. Bundle into a Recipe

```r
r <- recipe(
  name = "poverty_indicators",
  user = "researcher",
  svy = svy,
  description = "Per-capita income and monetary poverty flag",
  step_compute(svy, income_pc = ht11 / d26),
  step_recode(svy, poor = as.integer(income_pc < poverty_line)),
  step_remove(svy, ht11, d26)
)

save_recipe(r, "poverty_indicators.json")
```

## 4. Apply Recipe to New Data

```r
svy_2024 <- Survey$new(
  data = data.table::fread("microdata_2024.csv"),
  edition = "2024", type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "w_ano")
)

r <- read_recipe("poverty_indicators.json")
r$validate(svy_2024)  # checks that ht11, d26, poverty_line exist

svy_2024 <- svy_2024 |>
  add_recipe(r) |>
  bake_recipes()
```

## 5. Run Estimation

```r
result <- workflow(
  survey = list(svy, svy_2024),
  svymean(~poor, na.rm = TRUE),
  svytotal(~poor, na.rm = TRUE),
  estimation_type = "annual"
)
```

Returns a `data.table`:

| stat | value | se | cv | estimation_type | survey_edition |
|------|-------|----|----|-----------------|----------------|
| poor | 0.125 | 0.005 | 0.040 | annual | 2023 |
| poor | 0.118 | 0.005 | 0.042 | annual | 2024 |
| poor | 125000 | 3200 | 0.026 | annual | 2023 |
| poor | 115000 | 3100 | 0.027 | annual | 2024 |

## 6. Publish (Optional)

```r
configure_api(url = "https://metasurvey-api-production.up.railway.app")
api_login("email@example.com", "password")
api_publish_recipe(r)

# Interactive browser
explore_recipes()
```
