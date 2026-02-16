# FAQ

## Steps and Pipeline

### Why don't my steps execute?

Default behavior is **lazy evaluation**. Steps are recorded but not materialized until `bake_steps()` is called:

```r
svy |> step_compute(x = a + b)        # data unchanged
svy |> step_compute(x = a + b) |> bake_steps()  # data modified
```

To switch to immediate execution: `options(metasurvey.lazy_processing = FALSE)`. However, this mode has a known issue where steps can be double-executed if `bake_steps()` is called later (the Step is created with `bake = FALSE` even though the data was already mutated).

### step_recode vs step_compute — when to use which?

Both create/modify columns via `data.table` `:=`. The difference is **semantic**:

- `step_compute()` — Derived variables (arithmetic, aggregation)
- `step_recode()` — Value recoding (categorization, thresholds)

This distinction affects `Recipe$doc()` output and pipeline visualization in the Shiny explorer. Functionally they are interchangeable.

### How does step_join handle the merge?

`step_join()` calls `merge.data.table()` directly (not `base::merge()`). This was fixed in v0.0.7 to avoid `data.table` class loss. The join is always a left join (`all.x = TRUE`).

### What happens to the survey design after steps modify data?

The design is lazily recomputed. After `bake_steps()` modifies the data, the next access to `design_active` rebuilds the `svydesign`/`svrepdesign` from the current data and weight columns.

## Recipes

### How are recipe steps serialized?

Steps are stored as deparsed call strings in JSON:

```json
{ "call": "step_compute(svy, income_pc = ht11/d26)" }
```

On deserialization, `parse(text = ...)` reconstructs the call object. Since v0.0.7, a warning is emitted when this parse fallback is used.

### Can I apply a recipe to a survey with different column names?

No — `Recipe$validate(svy)` will fail if the required variables don't exist. You'd need to `step_rename()` first, or modify the recipe.

### What does `metasurvey_version` in the JSON do?

It records which version of metasurvey created the recipe/workflow. This enables future compatibility checks. Added in v0.0.7.

## Design and Estimation

### When is `svydesign()` actually called?

On first access to the `design_active` active binding, or when `workflow()` needs it. Construction is deferred to avoid overhead during pipeline setup.

### Can I use pre-built `svydesign` objects?

Yes, pass them via the `design` parameter of `Survey$new()`:

```r
des <- survey::svydesign(ids = ~cluster, weights = ~w, data = dt)
svy <- Survey$new(data = dt, edition = "2023", type = "ech",
                  engine = "data.table", weight = add_weight(annual = "w"),
                  design = list(annual = des))
```

### How do replicate weight columns get detected?

`add_replicate()` accepts a regex pattern for `repweights`. It matches against `names(get_data(svy))` to identify replicate weight columns:

```r
add_replicate(svy, type = "annual", repweights = "w_rep_[0-9]+", type_rep = "bootstrap")
# Matches: w_rep_001, w_rep_002, ..., w_rep_100
```

## Performance

### Large datasets (>500K rows) are slow

- Set `options(use_copy = FALSE)` to avoid data cloning on each step (mutations happen in-place)
- Verify no duplicate steps via `get_steps(svy)`
- `data.table` uses multi-threaded operations internally; check `data.table::getDTthreads()`
- The `future`-based parallelism is [planned but not yet implemented](https://github.com/orgs/metasurveyr/discussions/173)

### Memory usage spikes during bake_steps

With `use_copy = TRUE` (default), each step clones the data.table via `shallow_clone()`. For N steps, peak memory is ~2x the dataset size (current + one clone). With `use_copy = FALSE`, memory is ~1x.

## Common Errors

### "attempt to apply non-function" in bake_recipes

This occurred in pre-v0.0.5 when steps stored as strings weren't parsed to call objects. Fixed: strings are now parsed via `parse(text = ...)` before `eval()`.

### "object 'x' not found" after step_compute

The step hasn't been materialized yet. Call `bake_steps()`:

```r
svy <- svy |> step_compute(x = a + b) |> bake_steps()
```

### Environment leakage between recipe steps

Fixed in v0.0.7: `bake_recipes()` now evaluates each step in an isolated `new.env()` instead of the calling `environment()`.

## Package Internals

### Why no rlang?

Design decision: all metaprogramming uses base R (`substitute()`, `eval()`, `deparse()`, `parse()`, `match.call()`). This eliminates the rlang dependency and keeps the non-standard evaluation semantics transparent.

### Why data.table exclusively?

`data.table` provides reference semantics (`:=` in-place modification), which is critical for performance with survey microdata (100K+ rows). The `set_engine()` API exists for future extensibility but currently only `"data.table"` is implemented.

### What's the `engine` parameter for?

Reserved for future backends. `set_engine()` validates with `requireNamespace()` (since v0.0.7, replacing the previous `eval(install.packages(...))` antipattern). Currently, only `"data.table"` is functional.
