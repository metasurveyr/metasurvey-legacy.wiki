# Disenos Complejos

metasurvey soporta diseños muestrales complejos: estratificacion, clusters (PSU), pesos replicados (bootstrap), paneles rotativos y pooling de multiples encuestas.

## Diseño basico con PSU

```r
svy <- Survey$new(
  data = dt,
  edition = "2023",
  type = "ech",
  psu = ~cluster_id,  # Variable de PSU
  engine = "data.table",
  weight = add_weight(annual = "peso")
)

# El diseno se construye lazy (on-demand)
# Se materializa al llamar workflow() o acceder a design_active
```

## Pesos replicados (bootstrap)

Para encuestas con pesos replicados (como la ECH de Uruguay):

```r
svy <- Survey$new(
  data = dt,
  edition = "2023",
  type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "pesoano")
)

# Agregar pesos replicados
svy <- add_replicate(
  svy,
  type = "annual",
  repweights = "w_rep_[0-9]+",  # Patron regex para columnas de pesos
  rscales = 1,
  scale = 1,
  type_rep = "bootstrap"
)

# El diseno ahora usa svrepdesign en vez de svydesign
cat_design(svy)
#> Type: svrepdesign (bootstrap)
#> Weights: pesoano
#> Replicates: 100
```

## RotativePanelSurvey

Para encuestas con panel rotativo (cada mes se renueva una parte de la muestra):

```r
# Crear survey de implantacion
impl <- Survey$new(
  data = datos_mes1,
  edition = "2023M01",
  type = "ech",
  engine = "data.table",
  weight = add_weight(monthly = "pesomes")
)

# Crear seguimientos
fu1 <- Survey$new(
  data = datos_mes2, edition = "2023M02",
  type = "ech", engine = "data.table",
  weight = add_weight(monthly = "pesomes")
)

# Construir panel
panel <- RotativePanelSurvey$new(
  implantation = impl,
  follow_up = list(fu1),
  type = "ech",
  default_engine = "data.table"
)

# Steps por nivel
panel |>
  step_compute(x = a + b, .level = "implantation") |>
  step_compute(x = a + b, .level = "follow_up") |>
  bake_steps()

# Acceder a datos
get_implantation(panel)
get_follow_up(panel)
```

## PoolSurvey

Agrupa multiples surveys por jerarquia temporal para analisis conjunto:

```r
# Crear surveys mensuales
svys <- lapply(1:12, function(m) {
  Survey$new(
    data = datos_mes[[m]],
    edition = paste0("2023M", sprintf("%02d", m)),
    type = "ech",
    engine = "data.table",
    weight = add_weight(monthly = "pesomes", annual = "pesoano")
  )
})

# Agrupar
pool <- PoolSurvey$new(list(
  annual = list(
    "2023" = svys
  )
))

# Steps se aplican a todos
pool |>
  step_compute(ingreso_pc = ingreso / personas) |>
  bake_steps()

# Extraer surveys individuales
surveys <- extract_surveys(pool)

# Workflow sobre el pool
workflow(pool, svymean(~ingreso_pc), estimation_type = "annual")
```

## Cargar surveys desde archivos

```r
# Survey simple
svy <- load_survey(
  path = "ech_2023.sav",
  type = "ech",
  edition = "2023"
)

# Panel desde multiples archivos
panel <- load_panel_survey(
  path = "datos/",
  type = "ech",
  pattern = "ech_2023_*.sav"
)
```

## Diagnostico del diseno

```r
# Ver tipo de diseno
cat_design(svy)
cat_design_type(svy)

# Metadatos
get_metadata(svy)
#> $type: "ech"
#> $edition: "2023"
#> $periodicity: "annual"
#> $engine: "data.table"
#> $n_obs: 120450
#> $n_vars: 85
```

## Patrones temporales

metasurvey detecta automaticamente la periodicidad de las ediciones:

```r
extract_time_pattern("2023")      # annual
extract_time_pattern("2023T1")    # quarterly
extract_time_pattern("2023M01")   # monthly
extract_time_pattern("2019_2021") # multianual

validate_time_pattern("2023")     # TRUE
```
