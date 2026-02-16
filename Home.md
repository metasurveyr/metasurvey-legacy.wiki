# metasurvey

Paquete de R para procesamiento reproducible de encuestas usando metaprogramming. Envuelve el paquete `survey` con clases R6, pipelines reproducibles (steps/recipes/workflows) y soporte para diseños complejos como paneles rotativos con pesos replicados.

## Instalacion

```r
# Desde GitHub
remotes::install_github("metasurveyr/metasurvey")
```

## Ejemplo rapido

```r
library(metasurvey)

# Crear un Survey
svy <- Survey$new(
  data = data.table::fread("ech_2023.csv"),
  edition = "2023",
  type = "ech",
  engine = "data.table",
  weight = add_weight(annual = "pesoano")
)

# Pipeline de transformaciones (lazy por defecto)
svy <- svy |>
  step_compute(ingreso_pc = ht11 / d26) |>
  step_recode(pobre = ifelse(ingreso_pc < lp, 1, 0)) |>
  step_remove(ht11) |>
  bake_steps()

# Estimacion
resultado <- workflow(
  survey = list(svy),
  svymean(~pobre, na.rm = TRUE),
  estimation_type = "annual"
)
```

## Contenido de la Wiki

| Pagina | Descripcion |
|--------|-------------|
| [Arquitectura](Architecture) | Estructura del paquete, clases R6, diagrama de componentes |
| [Quick Start](Quick-Start) | Guia paso a paso para empezar |
| [Step Pipeline](Step-Pipeline) | step_compute, step_recode, step_rename, step_remove, step_join |
| [Recetas](Recipe-System) | Sistema de recetas: crear, guardar, publicar, descubrir |
| [Workflows](Workflow-System) | Estimaciones estadisticas con svymean/svytotal/svyratio |
| [Disenos Complejos](Complex-Designs) | Paneles rotativos, pesos replicados, PoolSurvey |
| [API REST](API-Reference) | Endpoints, autenticacion JWT, publicacion |
| [Shiny Explorer](Shiny-Explorer) | App interactiva para explorar recetas y workflows |
| [Roadmap](Roadmap) | Features planificadas y discusiones abiertas |
| [FAQ](FAQ) | Preguntas frecuentes y gotchas conocidos |
| [Contributing](Contributing) | Como contribuir al paquete |

## Links

- [Documentacion pkgdown](https://metasurveyr.github.io/metasurvey)
- [GitHub](https://github.com/metasurveyr/metasurvey)
- [Issues](https://github.com/metasurveyr/metasurvey/issues)
- [Discussions](https://github.com/orgs/metasurveyr/discussions)
