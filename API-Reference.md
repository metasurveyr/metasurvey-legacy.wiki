# API Reference

metasurvey ships a self-hosted REST API (Plumber) with JWT authentication for remote recipe and workflow publishing. The API client (`R/api_client.R`) provides R wrappers for all endpoints.

## Configuration

```r
configure_api(url = "https://metasurvey-api-production.up.railway.app")
```

Or via environment variable: `METASURVEY_API_URL`

## Authentication

JWT-based. Tokens are stored in R `options()` only (never in environment variables, as of v0.0.7).

### Register

```r
api_register(
  name = "Juan Perez",
  email = "juan@example.com",
  password = "secure_password",      # 8–128 characters enforced
  account_type = "individual",       # "individual" | "institutional_member" | "institution"
  institution = "IECON"              # optional
)
```

### Login / Logout

```r
api_login("juan@example.com", "secure_password")
api_me()       # returns user profile
api_logout()   # clears stored token
```

### Token Lifecycle

- `api_login()` stores JWT in `options("metasurvey.api_token")`
- `token_expires_soon()` checks the `exp` claim with a margin; returns `TRUE` on `NULL`/malformed/missing `exp`
- `api_refresh_token()` is called automatically by `api_request()` when needed
- Tokens are **never** written to `Sys.setenv()`

## Endpoints

### Recipes

| Method | Endpoint | R Function | Description |
|--------|----------|------------|-------------|
| GET | `/recipes` | `api_list_recipes()` | List/filter recipes |
| GET | `/recipes/:id` | `api_get_recipe()` | Fetch single recipe |
| POST | `/recipes` | `api_publish_recipe()` | Publish new recipe |
| PUT | `/recipes/:id` | `api_publish_recipe()` | Update existing recipe |

Query parameters for listing: `survey_type`, `category`, `certification`

### Workflows

| Method | Endpoint | R Function | Description |
|--------|----------|------------|-------------|
| GET | `/workflows` | `api_list_workflows()` | List/filter workflows |
| GET | `/workflows/:id` | `api_get_workflow()` | Fetch single workflow |
| POST | `/workflows` | `api_publish_workflow()` | Publish new workflow |

Query parameters: `survey_type`, `recipe_id`, `certification`

### Stars (Ratings)

| Method | Endpoint | R Function | Description |
|--------|----------|------------|-------------|
| PUT | `/recipes/:id/star` | `api_star_recipe(id, value)` | Rate recipe 1-5 (upsert) |
| GET | `/recipes/:id/stars` | `api_get_recipe_stars(id)` | Star summary: average, count, user_value |
| PUT | `/workflows/:id/star` | `api_star_workflow(id, value)` | Rate workflow 1-5 (upsert) |
| GET | `/workflows/:id/stars` | `api_get_workflow_stars(id)` | Star summary |

One rating per user per target. PUT replaces the previous rating.

### Comments

| Method | Endpoint | R Function | Description |
|--------|----------|------------|-------------|
| POST | `/recipes/:id/comments` | `api_comment_recipe(id, text)` | Add comment to recipe |
| GET | `/recipes/:id/comments` | `api_get_recipe_comments(id)` | List recipe comments |
| POST | `/workflows/:id/comments` | `api_comment_workflow(id, text)` | Add comment to workflow |
| GET | `/workflows/:id/comments` | `api_get_workflow_comments(id)` | List workflow comments |
| DELETE | `/comments/:id` | `api_delete_comment(comment_id)` | Delete own comment |

Comments are flat (no threads), sorted chronologically. Max 2000 characters. Authors can delete their own comments.

### Backlinks (Dependents)

| Method | Endpoint | R Function | Description |
|--------|----------|------------|-------------|
| GET | `/recipes/:id/dependents` | `api_get_recipe_dependents(id)` | Recipes that depend on this one |

Resolved via `depends_on_recipes` field — no separate collection needed.

### Authentication

| Method | Endpoint | R Function | Description |
|--------|----------|------------|-------------|
| POST | `/auth/register` | `api_register()` | Create account |
| POST | `/auth/login` | `api_login()` | Get JWT token |
| POST | `/auth/refresh` | `api_refresh_token()` | Refresh JWT |
| GET | `/auth/me` | `api_me()` | Current user profile |

### ANDA Integration

| Method | Endpoint | R Function | Description |
|--------|----------|------------|-------------|
| GET | `/anda/variables/:catalog_id` | `api_get_anda_variables()` | INE Uruguay variable metadata |

## Security Model

| Measure | Implementation |
|---------|---------------|
| Token storage | R `options()` only, not `Sys.setenv()` |
| Token expiry | `TRUE` on `NULL`/malformed `exp` -> forces refresh |
| Error messages | Sanitized to 200 char max |
| ID validation | Alphanumeric whitelist via `validate_api_id()` |
| Password policy | 8-128 characters |
| Request timeout | 15 seconds |

## Internal Architecture

```r
api_request(method, path, body = NULL)
```

Central dispatcher that:
1. Resolves URL via `api_url()`
2. Attaches JWT header via `api_token()`
3. Auto-refreshes token if `token_expires_soon()` returns `TRUE`
4. Executes via `httr2` (supports GET, POST, PUT, DELETE)
5. Parses JSON response
6. Sanitizes error messages on non-2xx status

## Server Deployment

The Plumber API is in `inst/api/plumber.R` with Docker support:

```bash
docker build -t metasurvey-api inst/api/
docker run -p 8080:8080 \
  -e MONGODB_URI="mongodb://..." \
  -e JWT_SECRET="..." \
  metasurvey-api
```

Backend: MongoDB for recipe/workflow/stars/comments storage. Deployed on Railway (production).

## ANDA5 Catalog (Direct Client)

Independent of the REST API, metasurvey includes direct functions for INE Uruguay's ANDA5 catalog:

```r
# Search catalog
anda_catalog_search("ECH")

# List editions
anda_list_editions("ECH")

# Fetch DDI XML metadata
anda_fetch_ddi(catalog_id = 767)

# Parse variable definitions
vars <- anda_variables(catalog_id = 767)

# Download microdata
anda_download_microdata(catalog_id = 767, dest = "ech_2024.sav")
```

These functions hit `https://www4.ine.gub.uy/Anda5/` directly with `httr2`.
