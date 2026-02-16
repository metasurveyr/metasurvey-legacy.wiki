# Roadmap

Features planificadas para futuras versiones de metasurvey. Cada item tiene una discusion abierta en GitHub donde se puede opinar y contribuir.

## P0 — Critico

| Feature | Discusion | Estado |
|---------|-----------|--------|
| `step_filter()` — Filtrar observaciones como step del pipeline | [#172](https://github.com/orgs/metasurveyr/discussions/172) | Propuesto |

## P1 — Alta prioridad

| Feature | Discusion | Estado |
|---------|-----------|--------|
| Procesamiento paralelo con `future` | [#173](https://github.com/orgs/metasurveyr/discussions/173) | Propuesto |
| Tablas formateadas con `gt` | [#174](https://github.com/orgs/metasurveyr/discussions/174) | Propuesto |
| Versionado de recetas + diff | [#175](https://github.com/orgs/metasurveyr/discussions/175) | Propuesto |
| `step_validate()` — Validacion de datos | [#176](https://github.com/orgs/metasurveyr/discussions/176) | Propuesto |

## P2 — Media prioridad

| Feature | Discusion | Estado |
|---------|-----------|--------|
| Soporte multi-pais (EPH, PNAD, CASEN, etc.) | [#177](https://github.com/orgs/metasurveyr/discussions/177) | Propuesto |
| Cache inteligente con `digest` | [#178](https://github.com/orgs/metasurveyr/discussions/178) | Propuesto |
| Provenance tracking (linaje de datos) | [#179](https://github.com/orgs/metasurveyr/discussions/179) | Propuesto |
| `step_pivot()` — Reshape long/wide | [#180](https://github.com/orgs/metasurveyr/discussions/180) | Propuesto |

## Dependencias sin usar

El paquete tiene estas dependencias declaradas en `Suggests` que aun no se usan en el codigo:

| Dependencia | Feature potencial |
|-------------|-------------------|
| `future` / `future.apply` | Paralelismo en bake_steps y workflow |
| `gt` | Tablas formateadas para workflow results |
| `digest` | Hashing para cache de steps |
| `DBI` | Cache en disco (SQLite) |
| `parallel` | Alternativa a future para paralelismo |

## Historial de versiones

| Version | Fecha | Highlights |
|---------|-------|------------|
| 0.0.7 | Feb 2026 | metasurvey_version en recipes, security fixes, Shiny memory leak fix |
| 0.0.6 | Jan 2026 | Documentacion completa roxygen2, CI fixes |
| 0.0.5 | 2025 | AST engine removed, Recipe/Workflow ecosystem, REST API, ANDA, Shiny |
| 0.0.1 | 2024 | Initial release |

## Como contribuir

Ver [Contributing](Contributing) para instrucciones sobre como participar en el desarrollo.
