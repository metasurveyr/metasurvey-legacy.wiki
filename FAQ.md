# FAQ

## Generales

### Que encuestas soporta metasurvey?

Cualquier encuesta con diseno muestral complejo. El paquete es generico, pero tiene integracion especifica con:
- **ECH** (Encuesta Continua de Hogares, INE Uruguay)
- Metadata via **ANDA5** (catalogo del INE Uruguay)

El sistema de recetas permite compartir pipelines para cualquier encuesta.

### Necesito el paquete `survey` instalado?

Si, `survey` es una dependencia obligatoria (Imports). metasurvey usa `svydesign`, `svrepdesign`, `svymean`, `svytotal`, `svyratio` y `svyby` internamente.

### Puedo usar tibbles en vez de data.table?

metasurvey trabaja internamente con `data.table`. Se puede convertir el resultado:

```r
survey_to_tibble(svy)      # Datos como tibble
survey_to_data_frame(svy)  # Datos como data.frame
survey_to_data.table(svy)  # Datos como data.table (default)
```

## Steps

### Por que mis steps no se ejecutan?

Por defecto, metasurvey usa **evaluacion lazy**. Los steps se registran pero no se ejecutan hasta llamar `bake_steps()`:

```r
# Esto NO ejecuta nada:
svy |> step_compute(x = a + b)

# Esto SI:
svy |> step_compute(x = a + b) |> bake_steps()
```

Para ejecucion inmediata: `options(metasurvey.lazy_processing = FALSE)`

### Puedo ver los steps pendientes?

```r
get_steps(svy)
```

### step_recode vs step_compute: cual uso?

- `step_compute()`: Para crear columnas nuevas con expresiones aritmeticas/logicas
- `step_recode()`: Para recodificar valores existentes (ifelse, cut, etc.)

En la practica, ambos crean/modifican columnas. La distincion es semantica para documentacion y recetas.

### Por que step_join usa merge.data.table?

Para evitar conflictos con `base::merge()` que no respeta la clase data.table. Desde v0.0.7 se usa `merge.data.table()` directamente.

## Recetas

### Como comparto una receta?

Tres opciones:
1. **JSON local**: `save_recipe(r, "archivo.json")` — compartir el archivo
2. **API**: `api_publish_recipe(r)` — publicar al servidor central
3. **Registry local**: `publish_recipe(r)` — guardar en registry JSON local

### Que pasa si la receta usa variables que mi survey no tiene?

```r
mi_receta$validate(svy)
#> ERROR: Missing variables: ht11, d26
```

`validate()` chequea que todas las dependencias existan antes de ejecutar.

### Como actualizo una receta publicada?

Actualmente se sobreescribe con el mismo ID. Ver [Discusion #175](https://github.com/orgs/metasurveyr/discussions/175) para la propuesta de versionado.

## Workflows

### Que devuelve workflow()?

Un `data.table` con columnas: `stat`, `value`, `se`, `cv`, `estimation_type`, `survey_edition`.

### Como evaluo la calidad de una estimacion?

```r
resultado <- workflow(list(svy), svymean(~x), estimation_type = "annual")
evaluate_cv(resultado)
# Clasifica el CV segun umbrales estandar de publicacion
```

### Puedo reproducir un workflow guardado?

```r
wf <- read_workflow("workflow.json")
reproduce_workflow(wf, mi_survey)
```

## Diseno muestral

### Cuando se construye el diseno (svydesign)?

**Lazy**: el diseno se construye la primera vez que se necesita (al llamar `workflow()` o acceder a `design_active`). Esto mejora performance al crear surveys grandes.

### Como agrego pesos replicados bootstrap?

```r
svy <- add_replicate(svy,
  type = "annual",
  repweights = "w_rep_[0-9]+",
  type_rep = "bootstrap"
)
```

## Errores comunes

### "attempt to apply non-function" en bake_recipes

Esto ocurria en versiones anteriores cuando los steps se guardaban como strings. Solucionado en v0.0.5: los strings se parsean a call objects antes de evaluar.

### "object not found" despues de step_compute

Verificar que `bake_steps()` se llamo antes de acceder a la nueva variable:

```r
# MAL: la variable aun no existe
svy |> step_compute(x = a + b)
get_data(svy)$x  # NULL!

# BIEN
svy <- svy |> step_compute(x = a + b) |> bake_steps()
get_data(svy)$x  # OK
```

### Memory issues con datasets grandes

- Usar `options(use_copy = FALSE)` para evitar copias innecesarias (modifica in-place)
- Verificar que no hay steps duplicados con `get_steps(svy)`
