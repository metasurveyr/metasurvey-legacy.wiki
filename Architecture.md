# Architecture

## Component Diagram

```
┌──────────────────────────────────────────────────────────┐
│                     Public API                           │
│                                                          │
│  step_compute/recode/rename/remove/join()                │
│  bake_steps()    recipe()    workflow()                   │
│  bake_recipes()  save_recipe/read_recipe()               │
│  publish_recipe/workflow()                                │
└───────────┬──────────────┬────────────────┬──────────────┘
            │              │                │
┌───────────▼──────────────▼────────────────▼──────────────┐
│                    R6 Object Layer                        │
│                                                          │
│  Survey ◄──── RotativePanelSurvey                        │
│    │                                                     │
│    ├── data: data.table                                  │
│    ├── design: svydesign | svrepdesign  (lazy-init)      │
│    ├── weight: named list (annual/quarterly/monthly)     │
│    ├── steps[]: Step                                     │
│    ├── recipes[]: Recipe                                 │
│    └── workflows[]: RecipeWorkflow                       │
│                                                          │
│  PoolSurvey ──► nested list(period = list(group = svys)) │
│                                                          │
│  Step     ──► type + expressions + call + bake flag      │
│  Recipe   ──► steps[] + metadata + categories + cert     │
│  RecipeWorkflow ──► calls[] + recipe_ids + weight_spec   │
└───────────┬──────────────┬────────────────┬──────────────┘
            │              │                │
┌───────────▼──────────────▼────────────────▼──────────────┐
│                Persistence / Discovery                    │
│                                                          │
│  RecipeRegistry ◄── RecipeBackend (JSON | MongoDB)       │
│  WorkflowRegistry ◄── WorkflowBackend (JSON | MongoDB)   │
│                                                          │
│  REST API (Plumber + JWT) ──► /recipes, /workflows       │
│  Shiny Explorer (bslib) ──► explore_recipes()            │
└──────────────────────────────────────────────────────────┘
```

## R6 Class Hierarchy

### Survey (`R/survey.R`, 1148 LOC)

Primary container class. All pipeline operations flow through it.

| Field | Type | Description |
|-------|------|-------------|
| `data` | `data.table` | Microdata |
| `edition` | `character` | Time period identifier (e.g. `"2023"`, `"2024T1"`) |
| `type` | `character` | Survey program identifier (e.g. `"ech"`) |
| `periodicity` | `character` | Auto-detected: `"annual"`, `"quarterly"`, `"monthly"` |
| `weight` | `list` | Weight variable names keyed by estimation type |
| `design` | `list` | `survey::svydesign` or `survey::svrepdesign` objects |
| `design_initialized` | `logical` | Whether design has been materialized |
| `psu` | `formula`/`character`/`NULL` | Primary sampling unit variable |
| `steps` | `list` | Ordered list of `Step` objects |
| `recipes` | `list` | Attached `Recipe` objects |
| `workflows` | `list` | Captured `RecipeWorkflow` objects |

**Key design decision — lazy design initialization:** `Survey$new()` does **not** call `svydesign()` at construction time. The design is materialized on first access via the `design_active` active binding. This avoids the overhead of constructing complex survey designs during data loading and pipeline setup, deferring it to estimation time.

**Active bindings:**
- `design_active` — Recomputes `svydesign`/`svrepdesign` from current `data`, `weight`, and `psu`. Triggered on first access or after `update_design()`.

### RotativePanelSurvey (`R/PanelSurvey.R`, 544 LOC)

Models rotating panel designs (e.g., ECH where 1/4 of the sample rotates each quarter).

- `implantation` — Base sample (`Survey`)
- `follow_up` — List of follow-up waves (`Survey[]`)
- Steps accept `.level = "implantation" | "follow_up"` to target specific waves

### PoolSurvey (`R/survey.R`, extends Survey)

Groups multiple surveys by temporal hierarchy for pooled estimation:

```r
PoolSurvey$new(list(
  annual = list(
    "2023" = list(svy_jan, svy_feb, ..., svy_dec)
  )
))
```

Steps applied to a `PoolSurvey` propagate to all contained surveys.

### Step (`R/Step.R`, 270 LOC)

Immutable record of a single transformation. Created by `step_*()` functions, consumed by `bake_steps()`.

| Field | Type | Description |
|-------|------|-------------|
| `type` | `character` | One of: `"compute"`, `"recode"`, `"rename"`, `"remove"`, `"join"` |
| `exprs` | `list` | Unevaluated expressions (via `substitute()`) |
| `call` | `call` | Original `step_*()` call for serialization |
| `bake` | `logical` | Whether this step has been materialized |
| `depends_on` | `character[]` | Variable names this step reads |
| `new_var` | `character[]` | Variable names this step creates/modifies |

**Type whitelist:** Only the 5 registered types are accepted. Unknown types throw immediately at `Step$new()`.

### Recipe (`R/Recipes.R`, 1063 LOC)

Serializable, publishable bundle of steps with provenance metadata.

Key methods:
- `$validate(svy)` — Checks that all `depends_on` variables exist in the survey's data
- `$doc()` — Auto-generates human-readable documentation
- `$to_list()` — JSON-serializable representation (includes `metasurvey_version`)
- `$add_category()` / `$certify()` — Metadata enrichment

### RecipeWorkflow (`R/RecipeWorkflow.R`, 411 LOC)

Captured estimation pipeline. Stores deparsed `svymean`/`svytotal`/`svyratio`/`svyby` calls alongside the recipe IDs that produced the input data.

## Data Flow

```
                    load_survey() / Survey$new()
                              │
                    ┌─────────▼─────────┐
                    │  Survey (lazy)     │
                    │  steps = []        │
                    │  design = NULL     │
                    └─────────┬─────────┘
                              │
              step_compute() / step_recode() / ...
              (appends Step to svy$steps, returns svy)
                              │
                    ┌─────────▼─────────┐
                    │  Survey (lazy)     │
                    │  steps = [s1,s2..] │
                    │  design = NULL     │
                    └─────────┬─────────┘
                              │
                        bake_steps()
              (iterates steps, evaluates expressions
               against data.table, marks bake=TRUE)
                              │
                    ┌─────────▼─────────┐
                    │  Survey (baked)    │
                    │  data = modified   │
                    │  steps[].bake=TRUE │
                    └─────────┬─────────┘
                              │
                         workflow()
              (builds svydesign on-demand,
               calls svymean/svytotal/...,
               captures RecipeWorkflow)
                              │
                    ┌─────────▼─────────┐
                    │  data.table        │
                    │  (stat,value,se,cv)│
                    └───────────────────┘
```

## Lazy Evaluation Model

By default (`options(metasurvey.lazy_processing = TRUE)`), `step_*()` functions:

1. Capture the call via `substitute()`
2. Create a `Step` object with `bake = FALSE`
3. Append it to `svy$steps`
4. Return the survey **unchanged**

`bake_steps()` then iterates pending steps and evaluates them sequentially against the survey's `data.table`, using `data.table`'s reference semantics (`:=`) or copy semantics depending on `options(use_copy)`.

This design allows building complex pipelines declaratively before any computation occurs, enabling:
- Recipe serialization (steps stored as unevaluated calls)
- Pipeline inspection via `get_steps()`
- Deferred design construction (design only needed at `workflow()` time)

## Global Options

Set in `R/meta.R` via `.onLoad()`:

| Option | Default | Description |
|--------|---------|-------------|
| `metasurvey.engine` | `"data.table"` | Data backend engine |
| `metasurvey.lazy_processing` | `TRUE` | Defer step execution to `bake_steps()` |
| `use_copy` | `TRUE` | Clone data before mutations (safe but slower) |

## Metaprogramming Approach

metasurvey uses **base R metaprogramming exclusively** (no rlang). Key patterns:

- `substitute()` to capture user expressions in `step_*()` calls
- `eval()` with `data.table` environments for expression evaluation
- `deparse()` for serializing calls to JSON
- `parse(text=)` for deserializing calls from JSON/API responses
- `match.call()` for recording the original function invocation
