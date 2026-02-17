# Step Pipeline

Steps are the atomic transformation unit. Each `step_*()` call captures an unevaluated expression, wraps it in a `Step` R6 object, and appends it to the survey's step list. Execution is deferred to `bake_steps()`.

## Step Types

| Type | Function | Internal Implementation |
|------|----------|------------------------|
| `compute` | `step_compute()` | `data.table` `:=` assignment |
| `recode` | `step_recode()` | `data.table` `:=` with conditional expressions |
| `rename` | `step_rename()` | `data.table::setnames()` |
| `remove` | `step_remove()` | Column deletion via `:=`(col = NULL) |
| `join` | `step_join()` | `merge.data.table()` |
| `validate` | `step_validate()` | Non-mutating data quality checks |

## step_compute()

Creates or modifies columns. Expressions are evaluated in the `data.table` environment.

```r
# Single column
svy |> step_compute(income_pc = total_income / household_size)

# Multiple columns in one call
svy |> step_compute(
  income_pc = total_income / household_size,
  log_income = log(total_income)
)

# Grouped aggregation via .by
svy |> step_compute(
  mean_income_dept = mean(total_income, na.rm = TRUE),
  .by = department
)
```

**Internals:** When `.by` is specified, `compute()` evaluates the expression per-group via `dt[, j, by = .by]`, then merges back via `merge.data.table()`. Without `.by`, it evaluates inline with `:=`.

## step_recode()

Semantically identical to `step_compute()` but signals intent: value recoding rather than derived computation. Useful for recipe documentation and `doc()` output.

```r
svy |> step_recode(
  poverty_status = ifelse(income_pc < poverty_line, 1L, 0L)
)

svy |> step_recode(
  age_group = cut(age,
    breaks = c(0, 18, 30, 60, Inf),
    labels = c("minor", "young", "adult", "senior"),
    right = FALSE
  )
)
```

## step_rename()

Renames columns. Syntax: `new_name = old_name`.

```r
svy |> step_rename(
  department = d9,
  age = e27,
  sex = e26
)
```

**Note:** With `lazy_processing = FALSE`, rename executes immediately via `setnames()`. With lazy (default), it's recorded and applied at `bake_steps()`.

## step_remove()

Drops columns from the data.table.

```r
svy |> step_remove(temp_var, auxiliary_col)
```

Common pattern — compute intermediate, then clean up:

```r
svy |>
  step_compute(temp = x * 2, result = temp + y) |>
  step_remove(temp) |>
  bake_steps()
```

## step_join()

Merges external data into the survey. Uses `merge.data.table()` internally.

```r
poverty_lines <- data.table::data.table(
  department = 1:19,
  poverty_line = c(15000, 12000, ...)
)

svy |> step_join(poverty_lines, by = "department")
```

## step_validate()

*Since v0.0.18.* Non-mutating data quality checks within the pipeline. Validates invariants without modifying data — if checks fail, the pipeline stops (or warns) before downstream steps consume invalid data.

```r
svy |> step_validate(
  income > 0,
  !is.na(age),
  positive_age = age > 0,
  .min_n = 100,
  .action = "stop"
)
```

### Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `...` | Logical expressions evaluated row-wise against data | (required) |
| `.min_n` | Minimum row count before row-level checks | `NULL` (skip) |
| `.action` | `"stop"` (error) or `"warn"` (non-fatal warning) | `"stop"` |

### Named vs unnamed checks

- **Unnamed:** `income > 0` — failure message shows the expression
- **Named:** `positive_income = income > 0` — failure message uses the name `"positive_income"`

### Behavior

1. If `.min_n` is set, checks `nrow(data) >= .min_n` first
2. Each logical expression is evaluated row-wise against the data
3. Rows where the expression is `FALSE` are counted as failures
4. With `.action = "stop"`, any failure raises an error; with `"warn"`, it emits a warning and continues
5. Data passes through unchanged — `step_validate()` never adds, removes, or modifies columns

### Pipeline example

```r
svy |>
  step_compute(income_pc = ht11 / d26) |>
  step_validate(
    income_pc > 0,
    !is.na(income_pc),
    .action = "stop"
  ) |>
  step_recode(poor = as.integer(income_pc < lp)) |>
  bake_steps()
```

### With RotativePanelSurvey

`step_validate()` delegates to implantation + follow-up surveys, running checks on each wave independently.

## Execution Model

### Lazy (default)

```r
options(metasurvey.lazy_processing = TRUE)  # default

svy <- svy |>
  step_compute(x = a + b) |>   # Step appended, data unchanged
  step_recode(cat = x > 5)     # Step appended, data unchanged

length(get_steps(svy))  # 2
get_data(svy)$x         # NULL — not materialized yet

svy <- bake_steps(svy)  # Executes all pending steps sequentially
get_data(svy)$x         # numeric vector — now materialized
```

`bake_steps()` iterates `svy$steps`, evaluates each where `bake == FALSE`, sets `bake <- TRUE`, and returns the modified survey. Already-baked steps are skipped.

### Immediate

```r
options(metasurvey.lazy_processing = FALSE)

svy <- svy |> step_compute(x = a + b)  # Executes immediately
get_data(svy)$x  # numeric vector — already materialized
```

**Caveat:** Even with immediate execution, a `Step` object is still created with `bake = FALSE` and appended. This can cause double-execution if `bake_steps()` is called later. Prefer lazy mode.

## Copy Semantics

Controlled by `options(use_copy)`:

- `TRUE` (default): `svy$shallow_clone()` is called before mutations. Safe but allocates memory.
- `FALSE`: Mutations happen in-place on the original `data.table`. Faster, but the original survey is modified.

```r
options(use_copy = FALSE)
svy |> step_compute(x = a + b) |> bake_steps()
# svy$data is modified in-place — no copy created
```

## Panel and Pool Dispatch

### RotativePanelSurvey

Steps target a specific level:

```r
panel |> step_compute(x = a + b, .level = "implantation")
panel |> step_compute(x = a + b, .level = "follow_up")
```

Without `.level`, the step applies to all waves.

### PoolSurvey

Steps propagate to every survey in the nested hierarchy:

```r
pool |> step_compute(x = a + b) |> bake_steps()
# Equivalent to applying step_compute + bake_steps to each survey in the pool
```

## Step Serialization

Steps are serialized to JSON via `deparse()` of the captured `call`:

```json
{
  "type": "compute",
  "call": "step_compute(svy, income_pc = ht11/d26)"
}
```

When loading from JSON, `parse(text = call_string)` reconstructs the call object. A warning is emitted when this fallback is used (since v0.0.7).
