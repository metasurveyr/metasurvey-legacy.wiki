# Shiny Explorer

`explore_recipes()` launches a bslib-based Shiny app for interactively browsing published recipes and workflows. Located in `inst/shiny/`.

## Launch

```r
explore_recipes()
# Opens browser to the app
```

Requires `shiny`, `bslib`, `bsicons`, `htmltools` (all in Suggests).

## Module Architecture

```
app.R (158 LOC)
  ├── mod_explore.R      — Recipe search, filter, gallery grid, detail modal
  ├── mod_explore_workflows.R — Workflow gallery, timeline, recipe cross-refs
  ├── mod_auth.R         — Login/register forms, JWT handling
  ├── mod_profile.R      — User profile, token generation, admin panel
  ├── ui_components.R    — Shared UI builders (cards, forms, CSS) — 75KB
  └── api_utils.R        — API integration layer — 32KB
```

### mod_explore (Recipe Browser)

- **Search:** Text input with `debounce(300)` on the reactive to reduce excessive API calls
- **Filters:** Survey type (ECH, EAII, EPH, EAI), category (labor, income, education, health, demographics, housing), certification level (official, reviewed, community)
- **Gallery:** Card grid showing name, author, description, download count, certification badge
- **Detail modal:** Variable inputs/outputs, pipeline step visualization, R code snippet

Generated code snippet example:

```r
library(metasurvey)

svy <- survey_empty(type = "ech", edition = "2023") %>%
  set_data(my_data)

recipe <- api_get_recipe("recipe_id")

svy <- svy %>%
  add_recipe(recipe) %>%
  bake_recipes()
```

### mod_explore_workflows (Workflow Browser)

- Timeline view of estimations
- Cross-references to source recipes
- Download counts and certification badges

### mod_auth (Authentication)

- Registration form: name, email, password, account type, institution
- Login form: email + password
- Stores JWT token in reactive values, shared across modules

### mod_profile (User Profile)

- Display: name, email, institution, trust level
- "My Recipes" list
- API token generation for programmatic access
- Admin panel: pending recipe review queue

## Cross-Navigation

Reactive values `pending_recipe_id` and `pending_workflow_id` enable:
- Recipe card → linked workflows tab
- Workflow card → source recipe detail

## UI Stack

- **Framework:** Bootstrap 5 via `bslib`
- **Theme:** Indigo primary, dark navbar
- **Layout:** CSS flex (`.search-row`), not Bootstrap grid columns
- **Icons:** `bsicons`
- **Design principle:** Minimal, data-focused, no decorative elements

## Deployment

```bash
# Docker
docker build -t metasurvey-explorer inst/shiny/
docker run -p 3838:3838 metasurvey-explorer
```

The app connects to the REST API (configured via `METASURVEY_API_URL`) for data fetching.
