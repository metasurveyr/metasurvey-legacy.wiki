# Workflow System

`workflow()` executes statistical estimations from the `survey` package on `Survey` objects and returns structured `data.table` results. When the survey has attached recipes, the estimation is automatically captured as a `RecipeWorkflow` for reproducibility.

## Basic Usage

```r
result <- workflow(
  survey = list(svy),
  svymean(~income_pc, na.rm = TRUE),
  svytotal(~poor, na.rm = TRUE),
  estimation_type = "annual"
)
```

**Return type:** `data.table` with columns:

| Column | Type | Description |
|--------|------|-------------|
| `stat` | character | Variable name from the formula |
| `value` | numeric | Point estimate |
| `se` | numeric | Standard error (from `survey::SE()`) |
| `cv` | numeric | Coefficient of variation (from `survey::cv()`) |
| `estimation_type` | character | The estimation type used |
| `survey_edition` | character | Edition of the source survey |

## Estimation Types and Weight Selection

`estimation_type` determines which weight column is used to construct the `svydesign`:

```r
weight = add_weight(
  annual = "pesoano",
  monthly = "pesomes",
  quarterly = "pesotri"
)

workflow(list(svy), svymean(~x), estimation_type = "annual")    # uses pesoano
workflow(list(svy), svymean(~x), estimation_type = "monthly")   # uses pesomes
workflow(list(svy), svymean(~x), estimation_type = "quarterly") # uses pesotri
```

## Supported Estimation Functions

All functions from the `survey` package that operate on `svydesign` objects:

```r
# Mean
svymean(~variable, na.rm = TRUE)

# Total
svytotal(~variable, na.rm = TRUE)

# Ratio
svyratio(~numerator, ~denominator, na.rm = TRUE)

# Domain estimation (cross-tabulation)
svyby(~variable, ~domain, svymean, na.rm = TRUE)
```

Multiple estimation calls in a single `workflow()`:

```r
result <- workflow(
  survey = list(svy),
  svymean(~poor, na.rm = TRUE),
  svymean(~income_pc, na.rm = TRUE),
  svytotal(~active_pop, na.rm = TRUE),
  svyby(~income_pc, ~department, svymean, na.rm = TRUE),
  estimation_type = "annual"
)
# Returns a single data.table with all results row-bound
```

## Time Series (Multiple Surveys)

Pass a list of surveys for multi-period estimation:

```r
result <- workflow(
  survey = list(ech_2020, ech_2021, ech_2022, ech_2023),
  svymean(~poor, na.rm = TRUE),
  estimation_type = "annual"
)
#>   stat  value    se     cv estimation_type survey_edition
#> 1: poor 0.145  0.006  0.041         annual          2020
#> 2: poor 0.138  0.005  0.036         annual          2021
#> 3: poor 0.130  0.005  0.038         annual          2022
#> 4: poor 0.125  0.005  0.040         annual          2023
```

Each survey is processed independently with its own design and weights.

## PoolSurvey

For pooled estimation across grouped surveys:

```r
pool <- PoolSurvey$new(list(
  annual = list("2023" = list(svy_jan, svy_feb, ..., svy_dec))
))

result <- workflow(pool, svymean(~income_pc), estimation_type = "annual")
```

## Auto-Capture (RecipeWorkflow)

When a survey has recipes attached, `workflow()` automatically creates a `RecipeWorkflow` object:

```r
svy <- svy |> add_recipe(r) |> bake_recipes()

result <- workflow(list(svy), svymean(~poor), estimation_type = "annual")

# Captured workflow
wf <- svy$workflows[[1]]
wf$name             # auto-generated
wf$calls            # deparsed estimation calls
wf$recipe_ids       # IDs of recipes used
wf$estimation_type  # "annual"
wf$weight_spec      # weight configuration
```

This capture happens via the internal `.capture_workflow()` function.

## RecipeWorkflow Serialization

```r
save_workflow(wf, "workflow.json")
wf <- read_workflow("workflow.json")

# Reproduce on new data
reproduce_workflow(wf, svy_new)
```

The JSON includes `metasurvey_version`, deparsed calls, recipe IDs, and weight specs.

## Workflow Registry

Parallel to the recipe registry:

```r
set_workflow_backend("local", path = "workflows.json")

publish_workflow(wf)
search_workflows("poverty")
filter_workflows(survey_type = "ech", recipe_id = "recipe_001")
rank_workflows(n = 10)
find_workflows_for_recipe("recipe_001")  # cross-reference
```

## CV Quality Assessment

```r
evaluate_cv(result)
```

Classifies coefficients of variation against standard statistical publication thresholds.
