# API REST

metasurvey incluye un API REST (Plumber) con autenticacion JWT para publicar y descubrir recetas y workflows.

## Configuracion

```r
# URL por defecto (produccion)
configure_api(url = "https://metasurvey-api-production.up.railway.app")

# O via variable de entorno
# METASURVEY_API_URL=https://mi-servidor.com
```

## Autenticacion

### Registrar cuenta

```r
api_register(
  name = "Juan Perez",
  email = "juan@example.com",
  password = "mi_password_seguro",  # 8-128 caracteres
  account_type = "individual",      # o "institutional_member", "institution"
  institution = "IECON"             # opcional
)
```

### Login / Logout

```r
api_login("juan@example.com", "mi_password_seguro")

# El token JWT se almacena en options (NO en env vars)
# Se refresca automaticamente si esta por expirar

api_me()
#> $name: "Juan Perez"
#> $email: "juan@example.com"
#> $account_type: "individual"

api_logout()
```

### Refresh de token

```r
api_refresh_token()
# Se ejecuta automaticamente cuando el token esta por expirar
```

## Recetas

### Publicar

```r
api_publish_recipe(mi_receta)
```

### Listar y buscar

```r
# Listar todas
api_list_recipes()

# Filtrar
api_list_recipes(
  survey_type = "ech",
  category = "income",
  certification = "official"
)

# Descargar una receta
receta <- api_get_recipe("recipe_id_123")
```

## Workflows

### Publicar

```r
api_publish_workflow(mi_workflow)
```

### Listar y buscar

```r
api_list_workflows()

api_list_workflows(
  survey_type = "ech",
  recipe_id = "recipe_id_123",
  certification = "reviewed"
)

wf <- api_get_workflow("workflow_id_456")
```

## ANDA (Metadata INE Uruguay)

```r
# Variables de una encuesta
vars <- anda_variables(catalog_id = 767)  # ECH 2024

# Descargar microdatos
anda_download_microdata(catalog_id = 767, dest = "ech_2024.sav")

# Via API
api_get_anda_variables(catalog_id = 767)
```

## Endpoints del servidor

El API Plumber (`inst/api/plumber.R`) expone:

| Metodo | Endpoint | Descripcion |
|--------|----------|-------------|
| POST | `/auth/register` | Registrar usuario |
| POST | `/auth/login` | Login (retorna JWT) |
| POST | `/auth/refresh` | Refresh token |
| GET | `/auth/me` | Info del usuario logueado |
| GET | `/recipes` | Listar recetas (con filtros query params) |
| GET | `/recipes/:id` | Detalle de receta |
| POST | `/recipes` | Publicar receta |
| PUT | `/recipes/:id` | Actualizar receta |
| GET | `/workflows` | Listar workflows |
| GET | `/workflows/:id` | Detalle de workflow |
| POST | `/workflows` | Publicar workflow |
| GET | `/anda/variables/:catalog_id` | Variables ANDA |

## Seguridad

- Tokens JWT almacenados solo en R options (no en variables de entorno)
- `token_expires_soon()` fuerza refresh si el claim `exp` es NULL o malformed
- Mensajes de error sanitizados (max 200 caracteres)
- IDs validados con whitelist alfanumerica
- Passwords: 8-128 caracteres
- Timeout: 15 segundos por request

## Despliegue

El API puede desplegarse con Docker:

```bash
# Desde inst/api/
docker build -t metasurvey-api .
docker run -p 8080:8080 metasurvey-api
```

Backend de datos: MongoDB (configurable via variables de entorno).
