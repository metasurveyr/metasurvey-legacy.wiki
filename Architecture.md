# Arquitectura

## Diagrama de componentes

```
┌─────────────────────────────────────────────────────┐
│                    Usuario                          │
│                                                     │
│  step_compute() ──► bake_steps() ──► workflow()     │
│       │                  │                │         │
│  step_recode()      recipe()        svymean()       │
│  step_rename()      bake_recipes()  svytotal()      │
│  step_remove()                      svyratio()      │
│  step_join()                        svyby()         │
└──────────┬──────────────┬───────────────┬───────────┘
           │              │               │
┌──────────▼──────────────▼───────────────▼───────────┐
│                  Clases R6                          │
│                                                     │
│  Survey ◄─── RotativePanelSurvey                    │
│    │                                                │
│    ├── data (data.table)                            │
│    ├── design (svydesign/svrepdesign)  ◄── lazy     │
│    ├── weight spec                                  │
│    ├── steps[] ──► Step R6                          │
│    ├── recipes[] ──► Recipe R6                      │
│    └── workflows[] ──► RecipeWorkflow R6            │
│                                                     │
│  PoolSurvey ──► list(annual=list(group=list(svy)))  │
└──────────┬──────────────┬───────────────┬───────────┘
           │              │               │
┌──────────▼──────────────▼───────────────▼───────────┐
│              Persistencia / API                     │
│                                                     │
│  RecipeRegistry ◄──── RecipeBackend                 │
│                         ├── JSON file               │
│                         └── MongoDB                 │
│                                                     │
│  WorkflowRegistry ◄── WorkflowBackend              │
│                         ├── JSON file               │
│                         └── MongoDB                 │
│                                                     │
│  REST API (Plumber + JWT)                           │
│  Shiny Explorer (bslib)                             │
└─────────────────────────────────────────────────────┘
```

## Jerarquia de clases R6

### Survey (`R/survey.R`)

Clase base. Contiene:

| Campo | Tipo | Descripcion |
|-------|------|-------------|
| `data` | data.table | Datos de la encuesta |
| `edition` | character | Edicion (ej: "2023", "2024T1") |
| `type` | character | Tipo de encuesta (ej: "ech") |
| `periodicity` | character | Periodicidad detectada |
| `weight` | list | Especificacion de pesos por tipo de estimacion |
| `design` | list | Objetos svydesign/svrepdesign (lazy) |
| `steps` | list | Steps aplicados |
| `recipes` | list | Recetas asociadas |
| `workflows` | list | Workflows asociados |
| `psu` | formula/char | Unidad primaria de muestreo |

Metodos principales:
- `$new(data, edition, type, psu, engine, weight)` — Constructor
- `$get_data()` / `$set_data()` — Acceso a datos
- `$add_step()` / `$add_recipe()` / `$add_workflow()` — Agregar al pipeline
- `$shallow_clone()` — Copia shallow (data se comparte, metadata se copia)
- `design_active` — Active binding que recalcula el diseno on-demand

### RotativePanelSurvey (`R/PanelSurvey.R`)

Extiende el concepto de Survey para paneles rotativos:

- `implantation` — Survey de la muestra base
- `follow_up` — Lista de Surveys de seguimiento
- Steps pueden apuntar a `.level = "follow_up"` o `"implantation"`

### PoolSurvey (`R/survey.R`)

Agrupa multiples surveys por jerarquia temporal:

```r
PoolSurvey$new(list(
  annual = list(
    "2023" = list(svy_jan, svy_feb, ..., svy_dec)
  )
))
```

### Step (`R/Step.R`)

Almacena una transformacion individual:

| Campo | Descripcion |
|-------|-------------|
| `type` | "compute", "recode", "rename", "remove", "join" |
| `exprs` | Expresiones a evaluar |
| `call` | Llamada original (para serializar) |
| `bake` | TRUE si ya fue ejecutado |
| `depends_on` | Variables que necesita |

### Recipe (`R/Recipes.R`)

Bundle reproducible de steps + metadata:

| Campo | Descripcion |
|-------|-------------|
| `name` | Nombre descriptivo |
| `steps` | Lista de llamadas a step_* |
| `user` / `user_info` | Autor |
| `categories` | Categorias jerarquicas |
| `certification` | Nivel (official/reviewed/community) |
| `downloads` | Contador de descargas |

### RecipeWorkflow (`R/RecipeWorkflow.R`)

Captura de estimaciones estadisticas:

| Campo | Descripcion |
|-------|-------------|
| `calls` | Llamadas deparsed (svymean, etc.) |
| `recipe_ids` | IDs de recetas usadas |
| `estimation_type` | monthly/quarterly/annual |
| `weight_spec` | Pesos usados |

## Flujo de datos

```
Archivo ──► load_survey() ──► Survey$new()
                                  │
                         step_compute/recode/...
                                  │
                            bake_steps()
                                  │
                    ┌─────────────┤
                    ▼             ▼
               recipe()      workflow()
                    │             │
                    ▼             ▼
           save_recipe()   save_workflow()
           publish_recipe() publish_workflow()
```

## Evaluacion lazy

Por defecto (`metasurvey.lazy_processing = TRUE`), los steps **no se ejecutan** cuando se llaman. Solo se registran en el Survey. Se materializan al llamar `bake_steps()`.

```r
# Esto NO modifica los datos:
svy |> step_compute(x = a + b) |> step_recode(cat = ifelse(x > 5, 1, 0))

# Esto SI los modifica:
svy |> step_compute(x = a + b) |> step_recode(cat = ifelse(x > 5, 1, 0)) |> bake_steps()
```

## Opciones globales

| Opcion | Default | Descripcion |
|--------|---------|-------------|
| `metasurvey.engine` | `"data.table"` | Motor de datos |
| `metasurvey.lazy_processing` | `TRUE` | Evaluacion lazy de steps |
| `use_copy` | `TRUE` | Clonar datos en operaciones |
