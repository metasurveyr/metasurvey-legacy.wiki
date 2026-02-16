# Recipe System

A `Recipe` is an R6 object that bundles a sequence of step calls with provenance metadata (author, description, categories, certification level). Recipes are the unit of sharing and reproducibility in metasurvey.

## Lifecycle

```
recipe() ──► $validate(svy) ──► add_recipe(svy, r) ──► bake_recipes(svy)
   │                                                         │
   ├── save_recipe(r, path)                          steps applied to data
   ├── publish_recipe(r)
   └── api_publish_recipe(r)
```

## Creating a Recipe

```r
r <- recipe(
  name = "poverty_indicators",
  user = "researcher_id",
  svy = svy,                          # source survey (for type/edition metadata)
  description = "Monetary poverty based on per-capita income",
  step_compute(svy, income_pc = ht11 / d26),
  step_recode(svy, poor = as.integer(income_pc < lp)),
  step_remove(svy, ht11, d26)
)
```

The `...` arguments accept `step_*()` calls. These are captured as unevaluated expressions and stored in `r$steps`.

Alternatively, convert existing steps from a survey:

```r
svy <- svy |>
  step_compute(income_pc = ht11 / d26) |>
  step_recode(poor = as.integer(income_pc < lp))

r <- steps_to_recipe(svy,
  name = "poverty_indicators",
  user = "researcher_id",
  description = "Converted from existing pipeline"
)
```

## Metadata Enrichment

### User Info

```r
user <- recipe_user("Juan Perez",
  email = "juan@iecon.edu.uy",
  affiliation = "IECON"
)

# Institutional member
inst <- recipe_user("IECON", type = "institution", verified = TRUE)
member <- recipe_user("Juan", type = "institutional_member", institution = inst)

r <- set_user_info(r, user)
```

### Categories

Hierarchical classification:

```r
r <- add_category(r, recipe_category("income", "Income indicators"))
r <- add_category(r, recipe_category("poverty", "Poverty measures", parent = "income"))

# Predefined categories
default_categories()
#> [1] "labor_market" "income" "education" "health" "demographics" "housing"
```

### Certification

Three levels with increasing trust:

| Level | Numeric | Use Case |
|-------|---------|----------|
| `community` | 1 | User-contributed, no formal review |
| `reviewed` | 2 | Peer-reviewed by academic institution |
| `official` | 3 | Published by the statistical office (e.g., INE) |

```r
r <- certify_recipe(r,
  recipe_certification("reviewed",
    certifier = "IECON",
    notes = "Methodology validated against INE publication"
  )
)
```

## Validation

Before applying a recipe to a new survey, verify that all required variables exist:

```r
r$validate(svy_2024)
#> OK: All dependencies found (ht11, d26, lp)

# Or will throw an error listing missing variables
```

The validator inspects `depends_on` fields from the recipe's steps.

## Serialization

### JSON

```r
save_recipe(r, "recipe.json")
r2 <- read_recipe("recipe.json")
```

The JSON includes `metasurvey_version` for reproducibility tracking. Steps are stored as deparsed call strings. On deserialization, `read_recipe()` parses them back to call objects (with a warning on parse fallback).

### Programmatic

```r
r$to_list()    # Returns a plain list suitable for jsonlite::toJSON()
```

## Auto-Documentation

```r
r$doc()
#> Recipe: poverty_indicators
#> Author: Juan Perez (IECON)
#> Survey: ech / 2023
#> Certification: reviewed
#>
#> Pipeline:
#>   1. [compute] income_pc = ht11 / d26
#>   2. [recode]  poor = as.integer(income_pc < lp)
#>   3. [remove]  ht11, d26
#>
#> Dependencies: ht11, d26, lp
#> Outputs: income_pc, poor
```

## Registry

The registry pattern provides local discovery and ranking:

```r
# Configure backend
set_backend("local", path = "recipes.json")

# CRUD
publish_recipe(r)
get_recipe("recipe_id")

# Discovery
search_recipes("poverty")                                    # text search
filter_recipes(survey_type = "ech", certification_level = "official")
rank_recipes(n = 10)                                         # by download count
```

Backend implementations: `RecipeBackend` (JSON file) and MongoDB adapter. The backend is pluggable via `set_backend()`.

## Remote API

```r
configure_api(url = "https://metasurvey-api-production.up.railway.app")
api_login("email", "password")

api_publish_recipe(r)
api_list_recipes(survey_type = "ech")
api_get_recipe("recipe_id")
```

See [API Reference](API-Reference) for full endpoint documentation.

## Applying Recipes

```r
svy <- svy |>
  add_recipe(r) |>
  bake_recipes()
```

`bake_recipes()` iterates `svy$recipes`, parses each step call (if stored as string), evaluates it in an isolated `new.env()`, and applies the transformation to the survey's data. The environment isolation (added in v0.0.7) prevents leakage of variables between recipe steps.
