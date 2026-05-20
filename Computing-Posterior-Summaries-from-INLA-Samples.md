# Computing Posterior Summaries from INLA Samples

Once you have a fitted INLA model, the next step is to translate the latent field into the quantities you actually want to report — rates, age-standardised rates, changes between time periods, predictive checks against observed counts. INLA returns marginal posteriors for each latent element and hyperparameter, but most downstream quantities are *functions* of many elements at once (a sum across age groups, a ratio across years, a difference between two periods). For these, you need joint draws, not marginals.

This tutorial walks through the workflow using `inla.posterior.sample`. The data structure assumed throughout is the same long-format frame used for fitting: one row per spatial unit × time × demographic group, with columns for observed counts (`deaths`), an offset (`population`), and integer index variables. The fitted object is `fit`.

---

## Why sample instead of using marginals

INLA's `fit$summary.fitted.values` gives you the marginal posterior of the linear predictor at each row. That is enough for a single fitted rate, but as soon as you want a quantity that combines rows — say, age-standardised mortality for a county, or the change in rate between 2000 and 2024 — the marginals are not enough. The variance of a sum is not the sum of the variances unless the components are independent, and the components of a Bayesian model are almost never independent.

Joint posterior sampling solves this. Draw `N` samples from the joint posterior. For each sample, compute every derived quantity. Then summarise the *empirical distribution* of each derived quantity across the `N` draws. Credible intervals computed this way reflect the joint uncertainty correctly — including any negative correlations between, say, a county effect and the national trend.

The cost is compute and memory: each sample is a full draw of the latent field, which can be hundreds of thousands of elements long, plus all hyperparameters. 1000 samples is usually enough for stable 95% credible intervals; if you need extreme tail quantiles, draw more.

---

## Prerequisites: fitting the model with `config = TRUE`

`inla.posterior.sample` requires the fitted object to have been produced with `control.compute = list(config = TRUE)`. This stores the latent field structure needed to reconstruct joint draws. If your fit was produced with `config = FALSE` you will need to refit before you can sample.

---

## Drawing samples

```r
n_samples <- 1000
samples <- inla.posterior.sample(n_samples, fit, use.improved.mean = TRUE)
```

`use.improved.mean = TRUE` centers each sample's latent mean at the posterior mean rather than the posterior mode — usually what you want for downstream summaries.

Each element of `samples` is a list with:

- `$latent` — a single column matrix of the full latent field for that draw. Row names start with `Predictor:`, then one block per random effect term, then fixed effects.
- `$hyperpar` — named vector of hyperparameter draws (precisions, NB dispersion, BYM2 phi, etc.)

The linear predictor for each row of your data is in the `Predictor:` block, in the same row order as the data frame you passed to `inla()`. Extract it once per sample:

```r
eta <- s$latent[grep("^Predictor:", rownames(s$latent))]
```

---

## Reconstructing expected counts

For a Poisson or negative binomial model with offset, the expected count is `exp(eta) * population`. Compute this once per sample and store it on the data table:

```r
dt[, exp_deaths := exp(eta) * population]
```

Everything downstream — age-standardisation, geographic aggregation, change calculations — is just arithmetic on `exp_deaths` and `population`. Use `data.table` rather than `dplyr` here: you are inside a loop over 1000 samples, and the speed difference matters.

---

## Posterior-predictive draws

`exp_deaths` is the *expected* count under the model — useful for rates, but it does not include sampling variability. For posterior-predictive checks against observed counts (does the model reproduce the observed data?), you need a draw from the predictive distribution at each row. For a negative binomial model:

```r
theta <- s$hyperpar[grep("size for the nbinomial", names(s$hyperpar))]
dt[, pred_count := rnbinom(.N, mu = exp_deaths, size = theta)]
```

Use `exp_deaths` for rate-based summaries (where you want the model's smoothed estimate) and `pred_count` for predictive-check summaries (where you want to compare to raw observed counts on the same scale).

---

## Within-sample aggregation

For each sample, aggregate to the level you want to report. A typical age-standardised rate looks like:

```r
asmr_by_dt <- function(dt, by_vars, who_dt) {
  by_age <- c(by_vars, "age_group")
  agg <- dt[, .(pop = sum(population), exp_deaths = sum(exp_deaths)), by = by_age]
  agg[, rate_per_100k := fifelse(pop > 0, exp_deaths / pop * 1e5, NA_real_)]
  agg <- merge(agg, who_dt, by = "age_group")
  agg[, .(asmr = sum(rate_per_100k * weight)), by = by_vars]
}
```

`by_vars` is whatever you want to stratify on: `"year"` for national-by-year, `c("year", "fips")` for county-by-year, `c("year", "fips", "race")` for county-by-year-by-race. The function aggregates expected deaths and population to the `by_vars × age_group` level, computes an age-specific rate, then weights by a standard population (WHO weights here).

The key principle: do all aggregation *within each sample*, before collapsing across samples. Aggregating expected deaths and then dividing preserves the joint uncertainty; averaging rates across samples and then aggregating does not.

---

## Within-sample change calculations

The same principle applies even more strongly to change quantities. To compute the posterior of "ASMR change from 2000 to 2024," you must take the difference *within each sample*, then summarise across samples:

```r
asmr_change_dt <- function(dt, by_vars, who_dt, yr_from, yr_to) {
  by_year  <- c("year", by_vars)
  dt_years <- dt[year %in% c(yr_from, yr_to)]
  asmr     <- asmr_by_dt(dt_years, by_year, who_dt)
  a_from   <- asmr[year == yr_from, !"year"]
  setnames(a_from, "asmr", "asmr_from")
  a_to     <- asmr[year == yr_to,   !"year"]
  setnames(a_to, "asmr", "asmr_to")
  result <- merge(a_from, a_to, by = by_vars)
  result[, change     := asmr_to - asmr_from]
  result[, rel_change := fifelse(asmr_from > 0, change / asmr_from, NA_real_)]
  result[]
}
```

If you instead summarised ASMR by year first (collapsing samples to means and CIs), then took the difference of those summaries, your CI would be wrong — typically much too wide, because it ignores the strong positive correlation between adjacent years.

The same logic applies to ratios, differences between groups, attributable fractions, anything that combines model elements.

---

## Compute-all-summaries-per-sample pattern

Wrap all the per-sample work into a single function that returns a named list of every summary you'll need:

```r
compute_all <- function(s, dt, who_dt) {
  eta   <- s$latent[grep("^Predictor:", rownames(s$latent))]
  theta <- s$hyperpar[grep("size for the nbinomial", names(s$hyperpar))]
  dt[, exp_deaths := exp(eta) * population]
  dt[, pred_count := rnbinom(.N, mu = exp_deaths, size = theta)]

  list(
    national_overall = asmr_by_dt(dt, "year",                           who_dt),
    national_race    = asmr_by_dt(dt, c("year", "race"),                who_dt),
    state_overall    = asmr_by_dt(dt, c("year", "state_fips"),          who_dt),
    county_overall   = asmr_by_dt(dt, c("year", "fips"),                who_dt),
    change_2000_2024 = asmr_change_dt(dt, "fips", who_dt, 2000, 2024)
    # ... etc
  )
}

all_draws <- lapply(samples, compute_all, dt = dt, who_dt = who_dt)
rm(samples); gc()
```

Drop the samples object as soon as you have the per-draw summaries — it is by far the largest object in memory.

---

## Collapsing draws to posterior summaries

Once you have `all_draws` — a list of length `N`, each element a named list of per-sample summaries — stack each named slot across draws and collapse to mean / median / 95% CI:

```r
collect_draws <- function(all_draws, slot) rbindlist(lapply(all_draws, `[[`, slot))

summarise_asmr <- function(draws, by_vars) {
  draws[, .(asmr_mean = mean(asmr, na.rm = TRUE),
            asmr_med  = median(asmr, na.rm = TRUE),
            asmr_lo   = quantile(asmr, 0.025, na.rm = TRUE),
            asmr_hi   = quantile(asmr, 0.975, na.rm = TRUE)),
        by = by_vars]
}

out <- list(
  national_overall = summarise_asmr(collect_draws(all_draws, "national_overall"), "year"),
  county_overall   = summarise_asmr(collect_draws(all_draws, "county_overall"),   c("year", "fips"))
  # ... etc
)
```

For changes, also report `P(change > 0)`, the posterior probability that the rate increased — this is often more interpretable than a CI that may or may not cross zero:

```r
summarise_change <- function(draws, by_vars) {
  draws[, .(change_mean = mean(change),
            change_lo   = quantile(change, 0.025),
            change_hi   = quantile(change, 0.975),
            p_increase  = mean(change > 0)),
        by = by_vars]
}
```

For obs-vs-fitted (predictive checks), report the posterior predictive of counts (`pred_count`, includes sampling noise) alongside the observed value — the obs should fall inside the count CI roughly 95% of the time.

---

## Saving outputs

Save the full summary list as a single RDS keyed by date:

```r
out_file <- paste0("posterior_summaries_", Sys.Date(), ".rds")
saveRDS(out, file.path(output_dir, out_file))
```

Each downstream visualization script then reads this file and pulls the slot it needs. The advantage of computing every summary in one pass is that you only pay the sampling cost once: every map, every trend line, every change table reads from the same set of draws.
