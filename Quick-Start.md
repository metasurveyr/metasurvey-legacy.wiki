# Quick Start

## Instalar

```r
remotes::install_github("metasurveyr/metasurvey")
library(metasurvey)
```

## 1. Crear un Survey

```r
# Desde un data.table
dt <- data.table::data.table(
  id = 1:1000,
  ingreso = runif(1000, 5000, 50000),
  edad = sample(18:80, 1000, replace = TRUE),
  departamento = sample(1:19, 1000, replace = TRUE),
  peso = runif(1000, 0.5, 3)
)

svy <- Survey$new(
  data = dt,
  edition = "2023",
  type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "peso")
)

# O con survey_empty + set_data
svy <- survey_empty(type = "ech", edition = "2023") |>
  set_data(dt)
```

## 2. Aplicar steps

Los steps son transformaciones lazy que se registran pero no se ejecutan hasta `bake_steps()`.

```r
svy <- svy |>
  step_compute(ingreso_pc = ingreso / 4.2) |>
  step_recode(
    tramo_edad = ifelse(edad < 30, "joven",
                 ifelse(edad < 60, "adulto", "mayor"))
  ) |>
  step_rename(depto = departamento) |>
  step_remove(id) |>
  bake_steps()

# Ver los datos
head(get_data(svy))
```

## 3. Crear una receta

Una receta empaqueta steps + metadata para reproducibilidad.

```r
mi_receta <- recipe(
  name = "indicadores_ingreso",
  user = "mi_nombre",
  svy = svy,
  description = "Calcula ingreso per capita y tramos de edad",
  step_compute(svy, ingreso_pc = ingreso / 4.2),
  step_recode(svy, tramo_edad = ifelse(edad < 30, "joven",
                    ifelse(edad < 60, "adulto", "mayor")))
)

# Guardar como JSON
save_recipe(mi_receta, "mi_receta.json")

# Cargar
mi_receta <- read_recipe("mi_receta.json")
```

## 4. Aplicar receta a otro survey

```r
svy_2024 <- Survey$new(
  data = data.table::fread("ech_2024.csv"),
  edition = "2024", type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "pesoano")
)

svy_2024 <- svy_2024 |>
  add_recipe(mi_receta) |>
  bake_recipes()
```

## 5. Estimar con workflow

```r
resultado <- workflow(
  survey = list(svy),
  svymean(~ingreso_pc, na.rm = TRUE),
  svytotal(~tramo_edad, na.rm = TRUE),
  estimation_type = "annual"
)

print(resultado)
#>           stat    value      se       cv estimation_type survey_edition
#> 1:  ingreso_pc 12345.67  234.56  0.019          annual           2023
#> 2: tramo_edad1   450000 12000.0  0.027          annual           2023
#> ...
```

## 6. Publicar (opcional)

```r
# Configurar API
configure_api(url = "https://metasurvey-api-production.up.railway.app")
api_login("mi@email.com", "password")

# Publicar receta
api_publish_recipe(mi_receta)

# Explorar recetas de la comunidad
explore_recipes()  # Abre Shiny app
```

## Siguiente

- [Step Pipeline](Step-Pipeline) — Todos los tipos de steps en detalle
- [Recipe System](Recipe-System) — Sistema de recetas completo
- [Workflow System](Workflow-System) — Estimaciones estadisticas
