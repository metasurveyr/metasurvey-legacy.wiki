# Step Pipeline

Los steps son la unidad basica de transformacion en metasurvey. Cada step modifica los datos del survey de forma declarativa y reproducible.

## Tipos de steps

| Step | Descripcion | Ejemplo |
|------|-------------|---------|
| `step_compute()` | Crear o modificar columnas | `step_compute(svy, x = a + b)` |
| `step_recode()` | Recodificar valores | `step_recode(svy, cat = ifelse(x > 5, 1, 0))` |
| `step_rename()` | Renombrar columnas | `step_rename(svy, nuevo = viejo)` |
| `step_remove()` | Eliminar columnas | `step_remove(svy, col1, col2)` |
| `step_join()` | Unir con otro dataset | `step_join(svy, otro_dt, by = "id")` |

## step_compute()

Crea nuevas columnas o modifica existentes. Internamente usa la sintaxis `j` de data.table.

```r
# Una columna
svy |> step_compute(ingreso_pc = ingreso_total / n_personas)

# Multiples columnas
svy |> step_compute(
  ingreso_pc = ingreso_total / n_personas,
  log_ingreso = log(ingreso_total)
)

# Con .by para agregaciones
svy |> step_compute(
  ingreso_medio_depto = mean(ingreso_total),
  .by = departamento
)
```

## step_recode()

Recodifica valores. Ideal para crear variables categoricas.

```r
# Recodificacion simple
svy |> step_recode(
  pobre = ifelse(ingreso_pc < linea_pobreza, 1, 0)
)

# Multiples categorias
svy |> step_recode(
  quintil = cut(ingreso_pc,
    breaks = quantile(ingreso_pc, probs = 0:5/5, na.rm = TRUE),
    labels = 1:5, include.lowest = TRUE
  )
)

# Recodificacion condicional compleja
svy |> step_recode(
  condicion_actividad = ifelse(
    trabaja == 1, "ocupado",
    ifelse(busca_trabajo == 1, "desocupado", "inactivo")
  )
)
```

## step_rename()

Renombra columnas.

```r
svy |> step_rename(
  departamento = d9,
  edad = e27,
  sexo = e26
)
```

## step_remove()

Elimina columnas del dataset.

```r
# Columnas individuales
svy |> step_remove(temp_var, aux_col)

# Util para limpiar variables intermedias despues de computos
svy |>
  step_compute(temp = x * 2, resultado = temp + y) |>
  step_remove(temp)
```

## step_join()

Une el survey con otro dataset.

```r
# Join con tabla externa
tabla_lpz <- data.table::data.table(
  departamento = 1:19,
  linea_pobreza = c(15000, 12000, ...)
)

svy |> step_join(tabla_lpz, by = "departamento")
```

## Evaluacion lazy vs inmediata

Por defecto, los steps son **lazy**: se registran pero no se ejecutan.

```r
# Lazy (default): solo registra
svy <- svy |>
  step_compute(x = a + b) |>
  step_recode(cat = ifelse(x > 5, 1, 0))

get_steps(svy)
#> [[1]] step_compute: x = a + b (pending)
#> [[2]] step_recode: cat = ifelse(x > 5, 1, 0) (pending)

# Materializar
svy <- bake_steps(svy)
```

Para ejecucion inmediata:

```r
options(metasurvey.lazy_processing = FALSE)
# Ahora los steps se ejecutan al llamarlos
```

## Steps en paneles rotativos

Con `RotativePanelSurvey`, los steps pueden apuntar a un nivel especifico:

```r
panel |> step_compute(x = a + b, .level = "implantation")
panel |> step_compute(x = a + b, .level = "follow_up")
```

## Steps en PoolSurvey

Los steps se aplican a cada survey dentro del pool:

```r
pool |> step_compute(x = a + b) |> bake_steps()
# Aplica a todos los surveys del pool
```

## Pipeline completo tipico

```r
svy <- load_survey("ech_2023.sav") |>
  step_rename(
    departamento = dpto,
    ingreso = ht11,
    personas = d26,
    edad = e27
  ) |>
  step_compute(
    ingreso_pc = ingreso / personas,
    menor_edad = as.integer(edad < 18)
  ) |>
  step_recode(
    pobre = ifelse(ingreso_pc < 15000, 1, 0),
    tramo = cut(edad, breaks = c(0,18,30,60,Inf), labels = c("menor","joven","adulto","mayor"))
  ) |>
  step_remove(ht11, d26, e27) |>  # Limpiar variables originales
  bake_steps()
```
