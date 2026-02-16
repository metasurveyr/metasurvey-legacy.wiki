# Contributing

## Setup de desarrollo

```bash
git clone https://github.com/metasurveyr/metasurvey.git
cd metasurvey
```

```r
# Instalar dependencias
remotes::install_deps(dependencies = TRUE)

# Verificar que todo funciona
devtools::test()
devtools::check()
```

## Estructura del proyecto

```
R/
  survey.R          # Survey, PoolSurvey (clases R6 principales)
  PanelSurvey.R     # RotativePanelSurvey
  steps.R           # step_compute/recode/rename/remove/join + bake_steps
  Step.R            # Step R6 class
  Recipes.R         # Recipe R6 class + recipe()/save_recipe/read_recipe
  RecipeWorkflow.R  # RecipeWorkflow R6 class
  RecipeRegistry.R  # Registry con backend JSON
  RecipeAPI.R       # RecipeBackend (JSON/MongoDB)
  WorkflowRegistry.R # WorkflowRegistry
  WorkflowBackend.R # WorkflowBackend
  recipe_tidy_api.R # Wrappers funcionales para recetas
  workflow_tidy_api.R # Wrappers funcionales para workflows
  workflow.R        # workflow() - estimaciones
  api_client.R      # API REST client (JWT)
  anda.R            # Integracion ANDA5/INE Uruguay
  load_survey.R     # Carga de archivos
  set_engine.R      # Configuracion de engine
  utils.R           # Utilidades
  meta.R            # Opciones globales (.onLoad)
  run_app.R         # explore_recipes() launcher

inst/
  shiny/            # App Shiny (explorer)
  api/              # API Plumber

tests/
  testthat/
    helper-survey.R # Helpers: make_test_survey(), make_test_panel()
    test-*.R        # 45+ archivos de tests
```

## Convenciones

### Codigo

- **NO usar rlang** — toda metaprogramacion usa base R (`substitute`, `eval`, `match.call`, etc.)
- data.table como engine unico (por ahora)
- R6 para clases con estado
- Funciones exportadas con API tidy (pipe-friendly)
- `vapply()` en vez de `sapply()` para type safety

### Tests

- testthat edition 3
- Helpers: `make_test_survey(n)`, `make_test_data(n)`, `make_test_panel()`
- Tests de integracion con archivos: `skip_on_cran()` + `skip_if_not(file.exists(...))`
- Naming: `test-{topic}.R`

### Documentacion

- roxygen2 con markdown habilitado
- Todos los exports tienen `@return` y `@examples`
- Vignettes bilingues (ingles + espanol)

## Workflow de desarrollo

```bash
# Branch de feature
git checkout -b feature/mi-feature

# Desarrollo...

# Tests
Rscript -e 'devtools::test()'

# Check
Rscript -e 'devtools::check()'

# Documentar
Rscript -e 'devtools::document()'

# PR contra main
```

## Como agregar un nuevo step

1. Agregar funcion interna en `R/steps.R` (ver `compute()` como ejemplo)
2. Agregar funcion exportada `step_nuevo()` en `R/steps.R`
3. Agregar `"nuevo"` al whitelist en `R/Step.R`
4. Agregar manejo en `bake_step()` (switch case)
5. Tests en `tests/testthat/test-steps-basic.R`
6. Documentar con roxygen2

## Como agregar un nuevo backend

1. Crear clase en `R/NuevoBackend.R` siguiendo la interfaz de `RecipeBackend`
2. Metodos requeridos: `save()`, `load()`, `delete()`, `list_all()`, `search()`, `filter()`
3. Registrar en `set_backend()` / `set_workflow_backend()`
4. Tests correspondientes

## Reportar bugs

- [Issues](https://github.com/metasurveyr/metasurvey/issues)
- Incluir: version de metasurvey, version de R, reprex minimo
- Para features: abrir [Discussion](https://github.com/orgs/metasurveyr/discussions) en categoria "Ideas"
