# INLA Spatiotemporal Model Checks

This guide covers checks for spatiotemporal Bayesian models using Integrated nested Laplace approximation from SPARK Lab NYC: 

1) [Face validity (aka eyeball test)](#1-face-validity),
2) [Global model fit](#2-global-model-fit),
3) [Numerical stability](#3-numerical-stability),
4) [Hyperparameters and random effect plausibility](#4-hyperparameters-and-random-effect-plausibility),
5) [Residual diagnostics](#5-residual-diagnostics),
6) [Fitted vs. observed](#6-fitted-vs.-observed), and
7) [Prior assumptions and sensitivity](#7-prior-assumptions-and-sensitivity)

While all the described checks should be considered, not all methods covers is this guide may be relevant for a given model and additional checks may be needed. Examples of R code will be given throughout this guide.

```
# load packages
library(INLA)
library(dplyr)
library(ggplot2)
library(gstat)
library(sf)
library(ape)

# run INLA model that computes DIC, WAIC, and CPO
fit <- inla(
    model_formula,
    family  = "nbinomial",
    data    = dat,
    E       = dat$population,
    control.predictor = list(compute = TRUE, link = 1),
    control.inla      = list(strategy = "laplace", int.strategy = "auto"),
    control.compute   = list(dic = TRUE, waic = TRUE, cpo = TRUE, config = TRUE),
    keep    = FALSE,
    verbose = FALSE
  )

```

## Overview

| Check | Key Tools | Aim | 
| :--- | :--- | :--- | 
| Face validity | <ul><li>Visualization</li><li>Summary statistics</li></ul> | Do predictions ‘look right’ |
| Global model fit | <ul><li>Goodness-of-fit metrics</li><li>Predictive performance metrics</li></ul> | How well model explains data  |
| Numerical stability | <ul><li>Optimization log</li><li>Marginal log-likelihood</li></ul> | Did the model find the global maximum of the joint posterior distribution |
| Hyperparameters and random effect plausibility | <ul><li>Summaries</li></ul> | Do ‘unobserved’ effects make sense |
| Residual diagnostics | <ul><li>Moran's I</li><li>Variograms</li><li>ACF plots</li><li>Residual plots</li></ul> | Are residuals independent and reasonable |
| Fitted vs. observed | <ul><li>Scatterplots</li><li>Standardized Mortality Ratios</li></ul> | Is model accuracy consistent |
| Prior assumptions and sensitivity | <ul><li>Sensitivity analysis</li></ul> | Is data informing posterior distribution |

## 1. Face Validity

An initial model test should include an examination of model outputs through summary statistics and plots to confirm outcomes appear reasonable and contain valid values. For example do areas of high and low rates make sense and do county within states have similar temporal trends. Make sure to examine distributions of estimates across subpopulations, e.g. county-level rates over time across difference race/ethnicity groups. If the model has low face validity, it suggests issues with either input data or the model code. Visualizations are covered in the lab figure style guide (https://github.com/sparklabnyc/resources/wiki/Figures-style-guide).

```
# Example - function to plot temporal trends in county-level rates over time by state
# source: https://github.com/sparklabnyc/usa-adrd-bayesian-2025/blob/main/code/model_fit/e_07_state_county_asmr.R

plot_state_county <- function(county_dat, state_dat, sex_label) {

  lookup <- select(state_lookup, state_fips, code_name)

  county_plot <- county_dat %>%
    mutate(state_fips = str_sub(fips, 1, 2)) %>%
    left_join(lookup, by = "state_fips") %>%
    filter(!is.na(code_name))

  state_plot <- state_dat %>%
    left_join(lookup, by = "state_fips") %>%
    filter(!is.na(code_name))

  plot <- ggplot() +
    # County lines — grey, thin
    geom_line(data = county_plot,
              aes(x = year, y = asmr_mean, group = fips),
              colour = "grey70", linewidth = 0.3, alpha = 0.6) +
    # State line — red
    geom_line(data = state_plot,
              aes(x = year, y = asmr_mean),
              colour = "#cc0000", linewidth = 0.7) +
    scale_y_continuous(limits = c(0, NA)) +
    facet_wrap(~code_name, scales = "free_y", ncol = 9) +
    labs(
      title    = paste0(cause_label, " age-adjusted death rate by state and county"),
      subtitle = sex_label,
      x        = NULL,
      y        = "Age-adjusted death rate (per 100,000)"
    ) +
    theme_classic(base_size = 7) +
    theme(
      axis.text.x      = element_blank(),
      axis.ticks.x     = element_blank(),
      strip.background = element_blank(),
      strip.text       = element_text(size = 6, face = "bold"),
      axis.line        = element_line(linewidth = 0.2),
      axis.ticks.y     = element_line(linewidth = 0.2),
      plot.subtitle    = element_text(size = 9)
    )
 return(plot

}
```

## 2. Global Model Fit

The model structure should be selected to match the data and answer relevant research questions while remaining parsimonious to avoid overfitting. Unlike frequentist methods, Bayesian models depend on information criteria and predictive scores to determine the ability of the model to generalize.

### Relative metrics of fit
These relative metrics with no intrinsic meaning in isolation as baseline values are a function of the individual dataset but lower values generally suggesting a better balance of accuracy and simplicity relative to competing models.

* 	**_DIC (Deviance Information Criterion)_**: A measure of predictive fit that penalizes model complexity through evaluation of point estimates.
* 	**_WAIC (Watanabe-Akaike Information Criterion)_**: A fully Bayesian alternative to DIC that evaluates the full posterior distribution.

### Absolute metrics of fit
These metrics of fit explains the data on its own scale, without relying on comparisons to competing models. 

* 	**_CPO (Conditional Predictive Ordinate)_**: Evaluates the model's cross-validatory predictive power. For each data point, it calculates the probability of observing that point if it were left out of the model estimation. High CPO values indicate a good fit; low values point to outliers. CPO values can be examined as plots or summaries (Log Pseudo-Marginal Likelihood).
* 	**_PIT (Probability Integral Transform)_**: Used to check if the model's predictive distribution is well-calibrated with values ranging from 0 to 1. A histogram of PIT values should be uniform (flat), indicating the model is well-calibrated.

```
# DIC and WAIC
c(DIC=fit$dic$dic, WAIC=fit$waic$waic)

# CPO
## plot
cpo_df <- data.frame(fit$cpo) %>%
  mutate(index = row_number()) 

ggplot(data = dat, aes(y = cpo, x = index)) +
  geom_point() +
  theme_classic()

## log pseudo-marginal likelihood (LPML)
lpml <- sum(log(fit$cpo$cpo))

# PIT
pit_df <- data.frame(pit = fit$cpo$pit)
hist <- ggplot(data = pit_df, aes(x = pit)) +
    geom_histogram(binwidth = 0.01, fill = "skyblue", color = "black") +
    theme_classic()  

```

## 3. Numerical Stability

Examines whether the optimization algorithms found the global maximum of the joint posterior distribution. If the model is unstable the results are untrustworthy, even if model fit seems strong, as they lack reproducibility and small changes to the data or modelling can result in significant changes. Diagnostic measures include inspecting 1) model optimization log, and 2) Marginal Log-Likelihood (mlik). Additionally, extremely large standard errors or warnings about the Hessian Matrices might indicate model instability. 

* 	**_Model optimization log_**: INLA has a built-in check for model stability through `model$ok` and `model$mode$mode.status`

| `model$ok` | `model$mode$mode.status` | Interpretation | 
| :--- | :--- | :--- | 
| `TRUE` | `0` | **_Safe_**. Stable and true peak was found |
| `TRUE` | `1` | **_Caution_**. Optimizer settled but the peak cannot be confirmed. Usually means pre-set limit was reached or the gradient got small, but peak could not be confirmed.  Model may be useable but caution is needed and other checks should be done. |
| `TRUE` | `>1 (or negative)` | **_Failure_**. Model ran but peak was not found. Results cannot be trusted.  |
| `FALSE` | Any | **_Failure_**. Generally, it will be clear from looking at the output that model failed |


* **_Marginal Log-Likelihood_**: Gaussian (Laplace) vs Integration values should be similar. A large discrepancy suggests the posterior geometry is problematic and the Laplace approximation may be unreliable. Integration is the gold-standard while Gaussian uses Laplace approximation with assumes the hyperparameter posterior is strictly normal. 


```
# Model optimization log
if (!model$ok) {
  stop("INLA failure")
}
if (model$mode$mode.status != 0) {
  warning("Potential instability detected")
}

# Marginal Log-Likelihood
fit$mlik

```

## 4. Hyperparameter and Random Effect Plausibility

Hyperparameters and random effects should make physical and epidemiological sense which can be assessed by inspecting summaries.

| Parameter | Interpretation | 
| :--- | :--- | 
| NBinomial Size | Values between 5–30 suggest healthy overdispersion. Very large values mean a simpler Poisson model might suffice while very low values suggest high overdispersion and a zero-inflated negative binomial model might better fit the data | 
| BYM2 Phi | Represents the proportion of spatial variance that is structured. Values >0.5 indicate strong spatial clustering | 
| Precision | If the posterior distribution "piles up" at the boundaries, your priors may be dominating the data | 
| Credible Intervals| Extremely wide CIs (spanning orders of magnitude) suggest the parameter is poorly identified | 
| Race | Ensure directions and magnitudes aligns with known health disparities | 
| Age | Ensure directions and magnitudes  aligns with known health disparities, many mortality models should show a monotonic increase with age | 

```
# Hyperparameter summary
print(fit$summary.hyperpar)

# Age Effect Visualization
plot(fit$summary.random$id_age$mean, type = "b", 
     main = "Age Random Effect", ylab = "Log-Relative Risk")

# Race Effects
race_df <- dat %>% distinct(race, id_race) %>% arrange(id_race)
fit$summary.random$id_race %>%
  left_join(race_df, by = c("ID" = "id_race")) %>%
  select(race, mean, `0.025quant`, `0.975quant`) 

```

## 5. Residual Diagnostics 

Residuals should have no discernible trends. If the residuals are not independent, it might suggest the model has missing elements. Concerns include lack of spatial and temporal autocorrelation, symmetry, systemic bias, and extreme values. While extreme values can normally be a concern, in the case of small area estimation models where the model aims to smooth extreme rates resulting from small populations, this is less of a concern.

| Check | Concern | Interpretation | 
| :--- | :--- | :--- | 
| Moran's I | Spatial autocorrelation | _**Ideal result**_: A statistically insignificant score near zero. This indicates residuals are spatially random and the models is accounting for spatial structures in the data. <br>_**Failure**_: A statistically significant score close to +1/-1 indicating residuals are positively/negatively spatially autocorrelated. |
| Variogram | Spatial autocorrelation | _**Ideal result**_: A "Cloud" or a flat horizontal line. This means the distance between two counties has no impact on how similar their residuals are. <br>_**Failure**_: A curve that starts low and rises as distance increases (a "Sill" and "Range"). This means the spatial effect didn't fully capture the spatial dependency. |
| ACF plot | Temporal autocorrelation | _**Ideal result**_: Only Lag 0 is significant (the bar at 0). All other lags should fall within the confidence bounds. <br>_**Failure**_: Other lags are significant |
| Residual plot | Lack of symmetry, systemic bias, and extreme values | _**Ideal result**_: Residuals symmetric around zero and consistent across groups, e.g. race and age. <br>_**Failure**_: Residuals are not consistent (e.g. heteroscedasticity) and not centered around zero |

```
year_slice <- subset(Posterior_summaries$obs_fitted_county, year == 2024) %>%
  mutate(res = obs_deaths - count_med)
county_map <- st_read("usa_merged_shp_census_500k.gpkg") %>%
  filter(!fips %in% c("60010", "60020", "60030", "60040", "60050", "66010", "69085", "69100", "69110", "69120", "72001", "78010")) %>%
  st_centroid()
coords <- st_coordinates(county_map)

# Moran's I
sample.dist <- as.matrix(dist(cbind(year_slice$X, year_slice$Y)))
sample.dist.inv <- 1/sample.dist
sample.dist.inv[!is.finite(sample.dist.inv)] <- 0
ape::Moran.I(year_slice$res, sample.dist.inv)

# Variogram
year_slice <- cbind(year_slice, coords)
coordinates(year_slice) <- ~X + Y
res_variogram <- variogram(res ~ 1, data = year_slice)
ggplot(res_variogram, aes(x = dist, y = gamma)) +
  geom_point(size = 3, color = "darkblue") +
  geom_line(color = "steelblue", linewidth = 0.8) +
  labs(
    title = "Empirical Variogram of Spatiotemporal Residuals",
    subtitle = "Evaluated on a single time slice | Ideal: Flat line (no remaining spatial structure)",
    x = "Distance (Lag)",
    y = "Semivariance (Gamma)"
  ) +
  theme_classic() +
  theme(plot.title = element_text(face = "bold")) 

# ACF plots
resid_ts <- Posterior_summaries$obs_fitted_county %>% 
  group_by(year) %>% 
  mutate(res = obs_deaths -count_med) %>%
  summarise(res = mean(res, na.rm = TRUE))
acf_values <- acf(resid_ts$res, plot = FALSE)
acf_df <- tibble(
  Lag = acf_values$lag[,1,1],
  ACF = acf_values$acf[,1,1]
)
ci <- qnorm((1 + 0.95) / 2) / sqrt(nrow(resid_ts))
acf_plot <- ggplot(acf_df, aes(x = Lag, y = ACF)) +
  geom_segment(aes(xend = Lag, yend = 0), color = "steelblue", linewidth = 1) +
  geom_hline(yintercept = c(ci, -ci), linetype = "dashed", color = "red") +
  geom_hline(yintercept = 0, color = "black") +
  labs(title = "Temporal ACF of Residuals", x = "Lag", y = "ACF") +
  theme_minimal()

# Residual plot
resid_df <- Posterior_summaries$obs_fitted_county %>% 
  mutate(res = obs_deaths - count_med) 
res_plot <- ggplot(resid_df, aes(x = obs_deaths, y = res)) +
  geom_point(alpha = 0.4, color = "darkslategrey") +
  # Add a smooth trend line to check for non-linear patterns or bias
  geom_smooth(method = "gam", color = "cyan4", se = TRUE) +
  labs(
    title = "Residual Diagnostics: Residuals vs. Expected Deaths",
    subtitle = "Cyan line: Smooth trend of residuals | Ideal: Points randomly scattered around 0",
    x = "Expected Deaths (Fitted Values)",
    y = "Standardized Pearson Residuals"
  ) +
  theme_minimal(base_size = 14) +
  theme(
    plot.title = element_text(face = "bold", hjust = 0.5),
    plot.subtitle = element_text(size = 10, color = "gray40", hjust = 0.5)
  ) + 
  theme_classic()

```


## 6. Fitted vs. Observed

While fitted vs observed analysis is overlaps residuals diagnostics, it can better highlight ranges or groups in which the model worked or didn’t work. This can be examined with correlation, visualizations (scatterplot of fitted vs observed data), and standardized mortality ratio. Correlation should be high and scatterplot of fitted vs observed data should have a tight 45-degree diagonal line (1-to-1) with deviations suggesting the the models is poor at predicting that range of values. The Standardized Mortality Ratio (SMR) should hover around 1.0 for every subgroup. If it is >1, the models is underpredicting for the group and if <1, it is overpredicting. 

```
# Additional examples: https://github.com/sparklabnyc/usa-adrd-bayesian-2025/blob/main/code/model_fit/e_04_model_fit.R

resid_df <- Posterior_summaries$obs_fitted_county %>% 
  mutate(res = obs_deaths - count_med) 

# Fitted vs. observed scatterplot
ggplot(resid_df, aes(x = count_med, y = obs_deaths)) +
  geom_point(alpha = 0.4, color = "midnightblue") +
  # Add 1:1 reference line (y = x)
  geom_abline(intercept = 0, slope = 1, color = "darkred", linetype = "dashed", linewidth = 1) +
  # Add a smooth trend line 
  geom_smooth(method = "lm", color = "darkorange", se = FALSE, linetype = "solid") +
  labs(
    title = "Model Diagnostics: Fitted vs. Observed Deaths",
    subtitle = "Dashed line: Perfect prediction (1:1) | Orange line: Actual model fit trend",
    x = "Expected Deaths (Fitted Values)",
    y = "Observed Deaths"
  ) +
  theme_minimal(base_size = 14) +
  theme(
    plot.title = element_text(face = "bold", hjust = 0.5),
    plot.subtitle = element_text(size = 10, color = "gray40", hjust = 0.5)
  ) +
  theme_classic() 

# Correlation
calc_cor <- function(df, group_var) {
  df %>% group_by({{group_var}}) %>%
    summarise(r = cor(obs_deaths, count_med)) %>% pull(r)
}
print(calc_cor(resid_df, year))

# Standardized Mortality Ratio (SMR)
Posterior_summaries$obs_fitted_national_race %>%
  group_by(race) %>%
  summarise(SMR = sum(obs_deaths) / sum(count_med)) %>%
  mutate(Status = ifelse(abs(1-SMR) < 0.05, "Good", "Review Bias")) %>%
  print()

```

## 7. Prior Assumptions and Sensitivity

Posterior distributions should not be identical to priors as this means the data was too weak or uninformative estimate the parameter (prior dominance) and the model is just relying on the prior distribution. This can be tested by comparing the prior density function with the estimate posterior marginal distributions. Additionally, the model can be run with difference priors. If the results change significantly, it can suggest the model is strongly influenced by the prior selection.
