# Sistema de Recetas

Las recetas son la pieza central de metasurvey para reproducibilidad. Una receta empaqueta un pipeline de steps junto con metadata (autor, descripcion, categorias, certificacion) para que otros investigadores puedan descubrirla, descargarla y aplicarla a sus propios datos.

## Crear una receta

```r
svy <- Survey$new(
  data = dt, edition = "2023", type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "pesoano")
)

mi_receta <- recipe(
  name = "pobreza_monetaria",
  user = "juan_perez",
  svy = svy,
  description = "Calcula pobreza monetaria segun metodologia INE 2023",
  step_compute(svy, ingreso_pc = ht11 / d26),
  step_recode(svy, pobre = ifelse(ingreso_pc < lp, 1, 0)),
  step_remove(svy, ht11, d26)
)
```

## Metadata de la receta

```r
# Agregar info del usuario
mi_receta <- set_user_info(mi_receta,
  recipe_user("Juan Perez", email = "juan@example.com",
              affiliation = "IECON")
)

# Agregar categorias
mi_receta <- add_category(mi_receta,
  recipe_category("income", "Indicadores de ingreso")
)
mi_receta <- add_category(mi_receta,
  recipe_category("poverty", "Indicadores de pobreza",
                  parent = "income")
)

# Certificar
mi_receta <- certify_recipe(mi_receta,
  recipe_certification("reviewed",
    certifier = "IECON",
    notes = "Revisada por equipo de investigacion"
  )
)
```

## Categorias predefinidas

```r
default_categories()
#> labor_market, income, education, health, demographics, housing
```

## Niveles de certificacion

| Nivel | Descripcion |
|-------|-------------|
| `official` | Publicada por la institucion responsable (ej: INE) |
| `reviewed` | Revisada por pares o instituciones academicas |
| `community` | Contribucion de la comunidad, sin revision formal |

## Guardar y cargar

```r
# JSON local
save_recipe(mi_receta, "pobreza_monetaria.json")
receta_cargada <- read_recipe("pobreza_monetaria.json")

# La receta incluye metasurvey_version para reproducibilidad
```

## Aplicar una receta

```r
svy_nuevo <- Survey$new(
  data = datos_2024, edition = "2024", type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "pesoano")
)

# Agregar y ejecutar
svy_nuevo <- svy_nuevo |>
  add_recipe(receta_cargada) |>
  bake_recipes()
```

## Validar una receta

Antes de aplicar, se puede verificar que el survey tiene las variables necesarias:

```r
mi_receta$validate(svy_nuevo)
#> OK: All dependencies found (ht11, d26, lp)
```

## Documentacion automatica

```r
mi_receta$doc()
#> Recipe: pobreza_monetaria
#> Author: Juan Perez (IECON)
#> Survey: ech / 2023
#> Certification: reviewed (IECON)
#>
#> Steps:
#>   1. step_compute: ingreso_pc = ht11 / d26
#>   2. step_recode: pobre = ifelse(ingreso_pc < lp, 1, 0)
#>   3. step_remove: ht11, d26
#>
#> Depends on: ht11, d26, lp
#> Creates: ingreso_pc, pobre
```

## Convertir steps existentes a receta

```r
# Si ya aplicaste steps directamente
svy <- svy |>
  step_compute(x = a + b) |>
  step_recode(cat = ifelse(x > 5, 1, 0))

# Convertir los steps del survey a receta
receta <- steps_to_recipe(
  svy,
  name = "mi_pipeline",
  user = "mi_nombre",
  description = "Pipeline convertido"
)
```

## Registry: descubrir recetas

El registry permite buscar, filtrar y rankear recetas de un backend (JSON local o MongoDB).

```r
# Configurar backend local
set_backend("local", path = "recipes.json")

# Publicar
publish_recipe(mi_receta)

# Buscar
search_recipes("pobreza")

# Filtrar
filter_recipes(survey_type = "ech", certification_level = "official")

# Ranking
rank_recipes(n = 10)  # Top 10 por descargas
```

## API remota

```r
configure_api(url = "https://metasurvey-api-production.up.railway.app")
api_login("email@example.com", "password")

# Publicar
api_publish_recipe(mi_receta)

# Listar
api_list_recipes(survey_type = "ech")

# Descargar
receta <- api_get_recipe("recipe_id_123")
```

## Explorador Shiny

```r
explore_recipes()
# Abre app interactiva con busqueda, filtros, y visualizacion
```

Ver [Shiny Explorer](Shiny-Explorer) para mas detalles.
