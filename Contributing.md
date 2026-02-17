# Contributing

## How to Contribute

### Propose improvements and new features

**Use [GitHub Discussions](https://github.com/orgs/metasurveyr/discussions)** to propose new features, improvements, and ideas. Post in the "Ideas" category with a clear description of the problem and your proposed solution.

The metasurvey team reviews discussions and prioritizes which ideas get promoted to implementation. This keeps the roadmap focused and avoids feature creep.

### Report bugs

**Use [GitHub Issues](https://github.com/metasurveyr/metasurvey/issues)** to report bugs. Include: metasurvey version (`packageVersion("metasurvey")`), R version (`R.version.string`), and a minimal reproducible example.

Issues are triaged and prioritized by the metasurvey team.

> **In short:** Discussions = propose improvements. Issues = report bugs. The team decides what gets built and when.

## Development Setup

```bash
git clone https://github.com/metasurveyr/metasurvey.git
cd metasurvey
```

```r
remotes::install_deps(dependencies = TRUE)
devtools::test()    # 2800+ tests, 0 failures expected
devtools::check()   # 0 errors, 0 warnings, 0 notes expected
```

## Project Structure

```
R/
  survey.R            # Survey + PoolSurvey R6 classes
  PanelSurvey.R       # RotativePanelSurvey R6
  steps.R             # step_compute/recode/rename/remove/join/validate + bake_steps
  Step.R              # Step R6 class
  Recipes.R           # Recipe R6 + recipe()/save_recipe/read_recipe
  RecipeWorkflow.R    # RecipeWorkflow R6
  RecipeRegistry.R    # In-memory registry with JSON backend
  RecipeAPI.R         # RecipeBackend (JSON/MongoDB)
  WorkflowRegistry.R  # WorkflowRegistry
  WorkflowBackend.R   # WorkflowBackend
  recipe_tidy_api.R   # Functional wrappers: recipe_user(), recipe_category(), etc.
  workflow_tidy_api.R  # Functional wrappers: search_workflows(), etc.
  workflow.R          # workflow() — estimation dispatcher
  api_client.R        # REST client with JWT
  anda.R              # ANDA5/INE Uruguay DDI integration
  load_survey.R       # File I/O (sav, dta, csv, xlsx, zip)
  set_engine.R        # Engine configuration
  utils.R             # Internal utilities
  meta.R              # .onLoad() — global options
  run_app.R           # explore_recipes() Shiny launcher

inst/
  shiny/              # Shiny explorer app (bslib)
  api/                # Plumber REST API + Dockerfile

tests/testthat/
  helper-survey.R     # Test factories: make_test_survey(), make_test_panel()
  test-*.R            # 45+ test files
```

## Code Conventions

### Metaprogramming

**rlang is prohibited.** All NSE uses base R:

```r
# Capture expressions
.dots <- substitute(...)

# Evaluate in data.table context
.data[, (names(.exprs)) := .exprs]

# Serialize
deparse(call_obj)

# Deserialize
parse(text = call_string)
```

### data.table

- Use `:=` for in-place column creation/modification
- Use `merge.data.table()` explicitly (not `base::merge()`)
- Use `set_data()` instead of direct `$data` assignment
- `copy()` only when `use_copy = TRUE`

### Type Safety

- `vapply()` over `sapply()` everywhere (enforced since v0.0.7)
- `is(x, "ClassName")` for type checks (from `methods`)

### R6 Classes

- Public fields for data access
- Private fields prefixed with `.` (e.g., `private$.recipes`)
- Active bindings for computed properties (e.g., `design_active`)

## Testing Conventions

- **Framework:** testthat edition 3
- **Helpers:** `make_test_survey(n)`, `make_test_data(n)`, `make_test_panel()` in `helper-survey.R`
- **Naming:** `test-{topic}.R` (e.g., `test-steps-basic.R`, `test-recipe.R`, `test-workflow.R`)
- **Lazy mode:** All step tests assume `lazy_processing = TRUE` (default)
- **Integration tests:** Use `skip_on_cran()` + `skip_if_not(file.exists(...))` for file-dependent tests
- **Coverage:** 90%+ overall. Uncoverable: API functions requiring MongoDB (~36%), panel file loader (~42%)

### Test Factory

```r
make_test_survey(n = 10)
# Returns Survey with columns: id, x, y, age, income, region, status, group, w
# edition = "2023", type = "ech", weight = add_weight(annual = "w")

make_test_panel()
# Returns RotativePanelSurvey with implantation (n=20) + empty follow_up
```

## Adding a New Step Type

1. **Internal function** in `R/steps.R` -- implement the data transformation logic (see `compute()` as template)
2. **Exported function** `step_newtype()` in `R/steps.R` -- captures call, creates Step, dispatches to Survey/Panel/Pool
3. **Whitelist** in `R/Step.R` -- add `"newtype"` to the accepted types
4. **bake_step()** -- add case in the switch for the new type
5. **Tests** in `tests/testthat/test-steps-basic.R` (Survey), `test-steps-panel.R` (Panel)
6. **Documentation** -- roxygen2 with `@export`, `@return`, `@examples`
7. **Update `bake_steps_survey()`** if the step requires special handling

## Adding a New Backend

1. Create `R/NewBackend.R` implementing the `RecipeBackend` interface
2. Required methods: `save()`, `load()`, `delete()`, `list_all()`, `search()`, `filter()`
3. Register in `set_backend()` dispatcher
4. Mirror for workflows: implement `WorkflowBackend` interface, register in `set_workflow_backend()`
5. Tests with mock data

## Git Workflow

- `main` -- release branch, target for PRs
- `develop` -- active development
- Run `devtools::document()` after changing roxygen comments (regenerates NAMESPACE + man/)
- R CMD check must pass with 0 errors, 0 warnings before merge
