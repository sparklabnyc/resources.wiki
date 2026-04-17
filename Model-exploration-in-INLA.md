# Model Exploration in INLA

Model exploration has two goals: finding a model that fits the data well without overfitting, and finding one that can realistically run on the available compute. The best approach is to add terms to the model one at a time, comparing fit at each step and noting which configurations succeed and which ones crash.

This tutorial walks through the process using R-INLA. The data structure assumed throughout is a long-format data frame with one row per spatial unit × time point × demographic group, with columns for observed counts (`deaths`), an expected count or population offset (`population`), and integer index variables for each dimension (`id_county`, `id_year`, `id_age`, `id_race`). You will also need a spatial adjacency graph (`g`, loaded with `inla.read.graph()`).

---

## Setting up for exploration

Fitting many models is slow. For exploration, use the simplified Laplace approximation with empirical Bayes integration over hyperparameters. This is much faster than the full Laplace strategy and produces DIC values accurate enough for model comparison:

```r
control.inla   <- list(strategy = "simplified.laplace", int.strategy = "eb")
control.compute <- list(dic = TRUE, waic = FALSE, cpo = FALSE, config = FALSE)
```

Save `config = TRUE` for your final model only — it is needed for posterior sampling but substantially increases memory use. Keep it `FALSE` during exploration.

Run each model as a separate script and save the fitted object to disk. This way, if a model crashes or times out, you do not lose the others, and you can compare all models after the batch finishes:

```r
fit <- inla(formula, family = "nbinomial", data = dat, E = dat$population,
            control.predictor = list(compute = TRUE, link = 1),
            control.inla = control.inla,
            control.compute = control.compute,
            keep = FALSE, verbose = FALSE)

saveRDS(fit, file.path(output_dir, paste0("model_name_", Sys.Date(), ".rds")))
```

---

## Comparing models

Once a batch of models has finished, load them and extract DIC:

```r
model_files <- list(
  "m0"              = "m0_2026-03-05.rds",
  "m1_ST_besag"     = "m1_ST_besag_2026-03-06.rds",
  "m1_linB_besag"   = "m1_linB_besag_2026-03-06.rds"
)

results <- lapply(names(model_files), function(label) {
  fit <- readRDS(file.path(output_dir, model_files[[label]]))
  data.frame(
    model    = label,
    DIC      = fit$dic$dic,
    p.eff    = fit$dic$p.eff,
    mlik     = fit$mlik[1, 1],
    cpu_mins = fit$cpu.used["Total"] / 60
  )
})

comparison <- do.call(rbind, results)
comparison <- comparison[order(comparison$DIC), ]
comparison$delta_DIC <- comparison$DIC - min(comparison$DIC)

print(comparison, digits = 4)
```

Report `delta_DIC` relative to the best model. Differences of a few hundred or more are meaningful; differences under ~10 warrant caution before preferring the more complex model. Also watch `p.eff` (effective number of parameters) — a very high `p.eff` relative to the sample size can indicate overfitting or numerical instability.

**Note on index variables:** INLA requires a unique index variable per random effect term. If you add interaction terms on top of a base formula, you will need copies of your index columns (e.g. `id_county2`, `id_county3`, ...). Create these in your data preparation step:

```r
dat$id_county2 <- dat$id_county
dat$id_county3 <- dat$id_county
dat$id_year2   <- dat$id_year
dat$id_race2   <- dat$id_race
# etc.
```

---

## Stage 1: Baseline model

Before adding any interactions, fit a model with only main effects. This is your reference point — every additional term should meaningfully reduce DIC to justify its complexity.

```r
f_m0 <- deaths ~ 1 +
  f(id_year,   model = "rw2", constr = TRUE, scale.model = TRUE) +
  f(id_county, model = "bym2", graph = g, scale.model = TRUE) +
  f(id_age,    model = "rw1", constr = TRUE, scale.model = TRUE) +
  f(id_race,   model = "iid")
```

The terms here are:

- **RW2 year:** A global nonlinear trend over time, shared across all counties, age groups, and race groups. `constr = TRUE` and `scale.model = TRUE` are standard for identifiability and to put the precision prior on a common scale.
- **BYM2 county:** A spatial main effect for each county. BYM2 combines a spatially structured Besag component with an unstructured IID component, with a mixing parameter that is estimated from the data. The spatial structure comes from the adjacency graph `g`.
- **RW1 age:** A global age curve, smoothed across age groups. RW1 is appropriate here because we expect adjacent age groups to be similar to each other, but do not need to impose the stronger smoothness constraint of RW2.
- **IID race:** A global intercept shift for each race group, with no smoothing between groups since race is categorical with no natural ordering.

This model assumes that county effects are constant over time, age effects are the same in every county, and race effects are the same everywhere. The goal of subsequent stages is to relax these assumptions where the data support it.

---

## Stage 2: Space-time interactions

The baseline model assumes every county has the same temporal trend. A space-time (ST) interaction allows each county to have its own trend. There are two main strategies: **smooth** interactions and **linear** interactions.

### Smooth interactions

Smooth ST interactions model each county's temporal trend as a smooth curve. In INLA, this is implemented as a Kronecker product between a spatial model for counties and a temporal model for years. The `group` argument defines the grouping variable (years), and `control.group` specifies its model:

```r
# Type I: IID county × IID year — fully unstructured interaction
f_m1_ST_I <- deaths ~ 1 +
  f(id_year,    model = "rw2", constr = TRUE, scale.model = TRUE) +
  f(id_county,  model = "bym2", graph = g, scale.model = TRUE) +
  f(id_age,     model = "rw1", constr = TRUE, scale.model = TRUE) +
  f(id_race,    model = "iid") +
  f(id_county2, model = "iid",
    group = id_year2, control.group = list(model = "iid"))

# Type II: IID county × RW2 year — smooth trends, unsmoothed across space
f_m1_ST_II <- deaths ~ 1 +
  f(id_year,    model = "rw2", constr = TRUE, scale.model = TRUE) +
  f(id_county,  model = "bym2", graph = g, scale.model = TRUE) +
  f(id_age,     model = "rw1", constr = TRUE, scale.model = TRUE) +
  f(id_race,    model = "iid") +
  f(id_county2, model = "iid",
    group = id_year2, control.group = list(model = "rw2"))

# Type IV: Besag county × RW2 year — smooth trends, smoothed across space
f_m1_ST_IV <- deaths ~ 1 +
  f(id_year,    model = "rw2", constr = TRUE, scale.model = TRUE) +
  f(id_county,  model = "bym2", graph = g, scale.model = TRUE) +
  f(id_age,     model = "rw1", constr = TRUE, scale.model = TRUE) +
  f(id_race,    model = "iid") +
  f(id_county2, model = "besag", graph = g, scale.model = TRUE,
    group = id_year2, control.group = list(model = "rw2"))
```

The Type IV model (Besag × RW2) is generally the most desirable of the three — it borrows strength both across space (neighbouring counties have similar trends) and across time (trends are smooth). However, it creates a large latent field (~3000 counties × ~10 years = ~30,000 elements), which can strain memory when you later add race or age interactions on top.

### Linear interactions

An alternative is to give each county a **linear** temporal slope. This captures the most important feature of most ST patterns — counties diverging or converging over time — but with a much smaller latent field (one linear slope per county rather than one curve per county):

```r
# County IID linear slopes
f_linB_m1_ST_iid <- deaths ~ 1 +
  f(id_year,    model = "rw2", constr = TRUE, scale.model = TRUE) +
  f(id_county,  model = "bym2", graph = g, scale.model = TRUE) +
  f(id_age,     model = "rw1", constr = TRUE, scale.model = TRUE) +
  f(id_race,    model = "iid") +
  f(id_county2, id_year_c, model = "iid")

# County Besag linear slopes (spatially smoothed)
f_linB_m1_ST_besag <- deaths ~ 1 +
  f(id_year,    model = "rw2", constr = TRUE, scale.model = TRUE) +
  f(id_county,  model = "bym2", graph = g, scale.model = TRUE) +
  f(id_age,     model = "rw1", constr = TRUE, scale.model = TRUE) +
  f(id_race,    model = "iid") +
  f(id_county2, id_year_c, model = "besag", graph = g, scale.model = TRUE)
```

Here `id_year_c` is a centered continuous year covariate (e.g. `id_year_c = year - mean(year)`). The random effect `f(id_county2, id_year_c, model = "besag")` gives each county a random slope on `id_year_c`, with the Besag prior smoothing slopes across adjacent counties.

The trade-off: linear models typically fit worse than smooth ST models, but are much faster and use far less memory. If you need to add race or age interactions on top of the ST term, you may find that smooth ST models run out of memory, making the linear version the only viable option.

---

## Stage 3: Race interactions

Once you have selected an ST structure, the next question is whether race modifies the spatial or temporal patterns. There are two types of race interaction to consider:

**RT (race × time):** Do different race groups have different temporal trends?

```r
# RT_rw: race-specific smooth trends (RW2 × race IID)
f_linB_m2_RT_rw <- deaths ~ 1 +
  # ... base terms ...
  f(id_county2, id_year_c, model = "besag", graph = g, scale.model = TRUE) +
  f(id_year2,   model = "rw2", constr = TRUE, scale.model = TRUE,
    group = id_race2, control.group = list(model = "iid"))

# RT_lin: race-specific linear temporal slopes (cheaper)
f_linB_m2_RT_lin <- deaths ~ 1 +
  # ... base terms ...
  f(id_county2, id_year_c, model = "besag", graph = g, scale.model = TRUE) +
  f(id_race2,   id_year_c, model = "iid")
```

`RT_rw` allows each race group to have a fully flexible smooth trend; `RT_lin` constrains each group to a linear slope. `RT_lin` is substantially cheaper (each race group gets one slope rather than a full curve).

**RS (race × space):** Do different race groups have different spatial patterns of mortality?

```r
# RS_besag: race-specific spatial fields (spatially smoothed)
f_linB_m2_RT_rw_RS_besag <- deaths ~ 1 +
  # ... base + RT_rw terms ...
  f(id_county3, model = "besag", graph = g, scale.model = TRUE,
    group = id_race3, control.group = list(model = "iid"))

# RS_iid: race-specific spatial fields (unstructured)
f_linB_m2_RT_rw_RS_iid <- deaths ~ 1 +
  # ... base + RT_rw terms ...
  f(id_county3, model = "iid",
    group = id_race3, control.group = list(model = "iid"))
```

RS terms create a separate spatial field for each race group. The Besag variant smooths across space; the IID variant does not. Both are computationally expensive — adding RS on top of a smooth ST model is likely to cause OOM failures. Test RS first on a linear ST base.

---

## Stage 4: Age interactions

With the ST and race interaction structure settled, add age interactions using the same logic.

**AT (age × time):** Do different age groups have different temporal trends?

```r
# AT_rw: age-specific smooth trends (RW2 × age RW1)
f_linB_m3_AT_rw <- deaths ~ 1 +
  # ... base + RT + RS terms ...
  f(id_year3,   model = "rw2", constr = TRUE, scale.model = TRUE,
    group = id_age2, control.group = list(model = "rw1"))

# AT_lin: age-specific linear temporal slopes
f_linB_m3_AT_lin <- deaths ~ 1 +
  # ... base + RT + RS terms ...
  f(id_age2, id_year_c, model = "iid")
```

Note that for AT_rw the group model is `rw1` rather than `iid`, because age groups have a natural ordering. This means the temporal trends themselves are smoothed across adjacent age groups.

**AS (age × space):** Do different age groups have different spatial patterns?

**AS (age × space):** Do different age groups have different spatial patterns?

The naive approach — a separate Besag field per age group — is very expensive. If you have 9 age groups this means 9 separate latent fields of size ~3000. A much cheaper alternative is to use INLA's `copy` feature: fit one base spatial field and give each age group a scaled copy of it. Only the scaling factor is estimated per age group.

The trick relies on passing `NA` as the index for rows that do not belong to a given age group. INLA ignores `NA` index values, so each `id_county_as*` variable is only "active" for rows of its own age group. Create these variables in your data preparation step:

```r
dat <- dat %>%
  mutate(
    id_county_as1 = ifelse(id_age == 1, id_county, NA_integer_),
    id_county_as2 = ifelse(id_age == 2, id_county, NA_integer_),
    id_county_as3 = ifelse(id_age == 3, id_county, NA_integer_),
    # ... one column per age group ...
    id_county_as9 = ifelse(id_age == 9, id_county, NA_integer_)
  )
```

Then in the formula, designate one age group as the base field (fitted as a full Besag) and attach all other age groups as scaled copies of it:

```r
f_linB_m3_AT_rw_AS <- deaths ~ 1 +
  # ... base + RT + RS + AT terms ...
  f(id_county_as6, model = "besag", graph = g, scale.model = TRUE) +  # base field (age group 6)
  f(id_county_as1, copy = "id_county_as6", fixed = FALSE) +           # age group 1 scaling
  f(id_county_as2, copy = "id_county_as6", fixed = FALSE) +           # age group 2 scaling
  f(id_county_as3, copy = "id_county_as6", fixed = FALSE) +
  # ... one copy term per remaining age group ...
```

Choose the age group with the most data (usually the oldest group with the highest counts) as the base field, since its spatial pattern will be estimated most precisely. `fixed = FALSE` means the scaling factor is estimated; `fixed = TRUE` would fix it at 1.0, which is equivalent to assuming all age groups have the same spatial pattern (and is equivalent to an additive AS term rather than an interaction).

**RA (race × age):** Do different race groups have different age curves?

```r
f_m_RA <- deaths ~ 1 +
  # ... other terms ...
  f(id_age4, model = "rw1", constr = TRUE, scale.model = TRUE,
    group = id_race4, control.group = list(model = "iid"))
```

This gives each race group its own smooth age curve, borrowing strength across age groups via the RW1 prior.

---

## When models crash

Two types of failure are common:

**Out of memory (OOM):** The latent field is too large for available RAM. This usually happens when you combine a smooth ST interaction with RS or AS terms. Diagnostic: the job is killed without an R error — check the SLURM output for `Out of memory` or `Killed`. Fixes to try in order:
1. Switch to a linear ST interaction to reduce the base latent field size.
2. Use AS copy terms instead of separate AS Besag fields.
3. If on a cluster, submit to a high-memory node.
4. If still failing, the interaction term may simply not be feasible at this data scale.

**Timeout:** The model does not converge within the wall time. This usually happens with smooth (RW2) interactions where the hyperparameter search is slow. Fixes:
1. Switch to linear slopes — they have fewer hyperparameters.
2. Warm-start from a faster model: run a rough Gaussian-mode fit first, then pass its hyperparameter estimates as the starting point for the full Laplace fit.
3. Request a longer wall time.

When a model crashes, record it in your comparison table with `NA` for DIC and a note on the failure mode. This is useful information: it tells you the boundary of what is computationally feasible and helps justify why you chose a simpler parameterisation.

---

## Final fitting strategy

Once you have selected the best model structure, refit it using the full Laplace approximation for accurate posteriors:

```r
# Stage 1 (rough): fast Gaussian mode — used to warm-start Stage 2
fit_rough <- inla(formula, family = "nbinomial", data = dat, E = dat$population,
                  control.predictor = list(compute = TRUE, link = 1),
                  control.inla = list(strategy = "gaussian", int.strategy = "eb"),
                  control.compute = list(dic = TRUE, config = FALSE),
                  keep = FALSE, verbose = FALSE)

# Stage 2 (full): full Laplace, warm-started from rough mode hyperparameters
fit_full <- inla(formula, family = "nbinomial", data = dat, E = dat$population,
                 control.predictor = list(compute = TRUE, link = 1),
                 control.inla = list(strategy = "laplace", int.strategy = "auto"),
                 control.compute = list(dic = TRUE, config = TRUE),
                 control.mode = list(result = fit_rough, restart = TRUE),
                 keep = FALSE, verbose = FALSE)
```

The warm start passes the rough-mode hyperparameter estimates to the full Laplace run, saving the time that would otherwise be spent searching for the mode. `config = TRUE` is required if you plan to draw posterior samples from the fitted model.
