# Sistema de Workflows

Los workflows capturan estimaciones estadisticas (`svymean`, `svytotal`, `svyratio`, `svyby`) aplicadas a surveys procesados con recetas. Son el ultimo eslabon de la cadena de reproducibilidad: datos -> steps -> receta -> workflow.

## Ejecutar un workflow

```r
resultado <- workflow(
  survey = list(svy),
  svymean(~ingreso_pc, na.rm = TRUE),
  svytotal(~pobre, na.rm = TRUE),
  estimation_type = "annual"
)

print(resultado)
#>         stat    value      se       cv estimation_type survey_edition
#> 1: ingreso_pc 23456.7  456.78  0.019          annual           2023
#> 2:      pobre  125000 3200.00  0.026          annual           2023
```

## Tipos de estimacion

| Tipo | Peso que usa | Descripcion |
|------|-------------|-------------|
| `"annual"` | `weight$annual` | Estimaciones anuales |
| `"quarterly"` | `weight$quarterly` | Estimaciones trimestrales |
| `"monthly"` | `weight$monthly` | Estimaciones mensuales |

El peso se selecciona automaticamente segun la especificacion del survey:

```r
svy <- Survey$new(
  data = dt, edition = "2023", type = "ech",
  engine = "data.table",
  weight = add_weight(
    annual = "pesoano",
    monthly = "pesomes",
    quarterly = "pesotri"
  )
)
```

## Estimaciones soportadas

```r
# Media
workflow(svy_list, svymean(~variable, na.rm = TRUE), estimation_type = "annual")

# Total
workflow(svy_list, svytotal(~variable, na.rm = TRUE), estimation_type = "annual")

# Ratio
workflow(svy_list, svyratio(~numerador, ~denominador, na.rm = TRUE), estimation_type = "annual")

# Estimacion por dominio
workflow(svy_list, svyby(~variable, ~grupo, svymean, na.rm = TRUE), estimation_type = "annual")
```

## Multiples surveys (serie temporal)

```r
resultado <- workflow(
  survey = list(ech_2020, ech_2021, ech_2022, ech_2023),
  svymean(~pobre, na.rm = TRUE),
  estimation_type = "annual"
)

# Resultado tiene una fila por survey x estimacion
#>    stat  value    se     cv estimation_type survey_edition
#> 1: pobre 0.145  0.006  0.041         annual          2020
#> 2: pobre 0.138  0.005  0.036         annual          2021
#> 3: pobre 0.130  0.005  0.038         annual          2022
#> 4: pobre 0.125  0.005  0.040         annual          2023
```

## Multiples estimaciones

```r
resultado <- workflow(
  survey = list(svy),
  svymean(~pobre, na.rm = TRUE),
  svymean(~indigente, na.rm = TRUE),
  svytotal(~poblacion_activa, na.rm = TRUE),
  svyby(~ingreso_pc, ~departamento, svymean, na.rm = TRUE),
  estimation_type = "annual"
)
```

## Auto-captura con recetas

Cuando un survey tiene recetas asociadas, `workflow()` captura automaticamente metadata del pipeline para crear un `RecipeWorkflow`:

```r
svy <- svy |>
  add_recipe(mi_receta) |>
  bake_recipes()

resultado <- workflow(list(svy), svymean(~pobre), estimation_type = "annual")

# El survey ahora tiene un workflow registrado
length(svy$workflows)
#> [1] 1
```

## RecipeWorkflow

El objeto `RecipeWorkflow` almacena la estimacion completa para publicar:

```r
wf <- svy$workflows[[1]]

wf$name
wf$calls           # Llamadas deparsed
wf$recipe_ids      # IDs de recetas usadas
wf$estimation_type
wf$weight_spec

# Documentacion auto-generada
wf$doc()
```

## Guardar y publicar workflows

```r
# Local
save_workflow(wf, "workflow_pobreza.json")
wf_cargado <- read_workflow("workflow_pobreza.json")

# Reproducir
reproduce_workflow(wf_cargado, svy)

# Publicar a registry
set_workflow_backend("local", path = "workflows.json")
publish_workflow(wf)

# Buscar
search_workflows("pobreza")
filter_workflows(survey_type = "ech")
find_workflows_for_recipe("recipe_id_pobreza")
```

## PoolSurvey workflows

Para surveys agrupados:

```r
pool <- PoolSurvey$new(list(
  annual = list(
    "2023" = list(svy_jan, svy_feb, ..., svy_dec)
  )
))

resultado <- workflow(
  survey = pool,
  svymean(~ingreso_pc, na.rm = TRUE),
  estimation_type = "annual"
)
```

## Columnas del resultado

| Columna | Descripcion |
|---------|-------------|
| `stat` | Nombre de la variable estimada |
| `value` | Valor de la estimacion |
| `se` | Error estandar |
| `cv` | Coeficiente de variacion |
| `estimation_type` | Tipo de estimacion |
| `survey_edition` | Edicion del survey |

Para evaluar calidad:

```r
evaluate_cv(resultado)
# Clasifica CVs segun umbrales estandar
```
