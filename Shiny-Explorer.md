# Shiny Explorer

metasurvey incluye una app Shiny interactiva para explorar recetas y workflows publicados.

## Lanzar

```r
explore_recipes()
# Abre la app en el browser
```

## Modulos

### Explorar Recetas

- **Busqueda** por nombre/descripcion (con debounce de 300ms)
- **Filtros**: tipo de encuesta (ECH, EAII, EPH, EAI), categoria (labor, income, education, health, demographics, housing), certificacion (official, reviewed, community)
- **Galeria** de cards con: nombre, autor, descripcion, descargas, certificacion
- **Modal de detalle**: variables de entrada/salida, visualizacion del pipeline, snippet de codigo R

### Explorar Workflows

- **Timeline** de estimaciones
- **Cross-reference** a recetas usadas
- **Contadores** de descargas

### Autenticacion

- Registro (nombre, email, password, tipo de cuenta)
- Login con email/password
- JWT token handling automatico

### Perfil de Usuario

- Informacion personal (nombre, email, institucion, nivel de confianza)
- "Mis Recetas" — recetas publicadas por el usuario
- Generacion de tokens API para acceso programatico
- Panel de admin (para revision de recetas pendientes)

## Codigo generado

Cuando se ve el detalle de una receta, la app genera un snippet de codigo R listo para copiar:

```r
library(metasurvey)

svy <- survey_empty(type = "ech", edition = "2023") %>%
  set_data(mis_datos)

receta <- api_get_recipe("recipe_id_123")

svy <- svy %>%
  add_recipe(receta) %>%
  bake_recipes()
```

## Navegacion cruzada

- Desde una receta se puede navegar a los workflows que la usan
- Desde un workflow se puede navegar a las recetas que lo componen

## Diseno UI

- Bootstrap 5 (bslib) con tema indigo
- Navbar oscura
- Layout flex (CSS `.search-row`)
- Iconos via bsicons
- Estilo minimalista

## Docker

La app se puede desplegar con Docker:

```bash
# Desde inst/shiny/
docker build -t metasurvey-shiny .
docker run -p 3838:3838 metasurvey-shiny
```
