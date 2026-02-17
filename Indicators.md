# Indicators

Since v0.0.17, metasurvey supports publishing **indicators** -- estimation results with full traceability back to the recipe and workflow that produced them.

## Concept

An indicator is the final output of the metasurvey pipeline:

```
Microdata --> Recipe (steps) --> Workflow (estimation) --> Indicator (published result)
```

Each indicator stores:

| Field | Description |
|-------|-------------|
| `name` | Human-readable name (e.g., "Poverty rate 2023") |
| `value` | Point estimate |
| `se` | Standard error |
| `cv` | Coefficient of variation |
| `confint_lower` / `confint_upper` | Confidence interval bounds |
| `recipe_id` | ID of the recipe used to transform the data |
| `workflow_id` | ID of the workflow (estimation call) |
| `survey_type` | Survey type (e.g., "ech") |
| `edition` | Survey edition (e.g., "2023") |
| `estimation_type` | "annual", "quarterly", etc. |
| `user` | Who published it |
| `published_at` | Timestamp |

## API Endpoints

All indicator endpoints are feature-gated via `METASURVEY_ENABLE_INDICATORS` (default: enabled).

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/indicators` | No | List/search/filter indicators |
| `GET` | `/indicators/:id` | No | Get single indicator |
| `GET` | `/indicators/:id/recipe` | No | Get the recipe that produced it |
| `GET` | `/indicators/:id/workflow` | No | Get the workflow (estimation + design) |
| `POST` | `/indicators` | JWT | Publish an indicator |
| `POST` | `/indicators/compute` | JWT | Request on-demand computation (requires worker) |

### Search and Filter

```bash
# All indicators
curl https://api.example.com/indicators

# Filter by survey type and edition
curl "https://api.example.com/indicators?survey_type=ech&edition=2023"

# Search by name
curl "https://api.example.com/indicators?search=poverty"

# Filter by recipe
curl "https://api.example.com/indicators?recipe_id=ech-poverty-2023"
```

### Traceability

Every indicator links to its recipe and workflow. Given an indicator ID, you can reconstruct the entire pipeline:

```bash
# Get the indicator
curl https://api.example.com/indicators/ind-001

# Get the recipe that transformed the data
curl https://api.example.com/indicators/ind-001/recipe

# Get the workflow (estimation call + design)
curl https://api.example.com/indicators/ind-001/workflow
```

## Compute Worker

When `METASURVEY_ENABLE_WORKER=1`, the API can dispatch on-demand computation requests to a worker service. The worker:

1. Loads private microdata from a mounted volume
2. Fetches the recipe from MongoDB
3. Applies the recipe steps via `bake_recipes()`
4. Runs `workflow()` with the specified estimation
5. Returns the result to the API, which stores it as an indicator

See [Self-Hosting](Self-Hosting) for deployment details.

## MongoDB Schema

```javascript
// indicators collection
{
  id: "ind-001",
  name: "Poverty rate",
  value: 0.1234,
  se: 0.0056,
  cv: 0.045,
  confint_lower: 0.1124,
  confint_upper: 0.1344,
  recipe_id: "ech-poverty-2023",
  workflow_id: "wf-poverty-annual",
  survey_type: "ech",
  edition: "2023",
  estimation_type: "annual",
  stat: "svymean: poor",
  user: "user@example.com",
  published_at: "2026-02-17T00:00:00Z",
  metasurvey_version: "0.0.17"
}
```

Indexes: `id` (unique), `recipe_id`, `workflow_id`, `survey_type`, `published_at`, `(survey_type, edition)`, text search on `(name, description)`.
