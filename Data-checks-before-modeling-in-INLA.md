Before fitting a Bayesian hierarchical spatiotemporal model to NCHS natality or mortality data, run the checks below to verify that the data are structured as expected, that counts are internally consistent, and that outcomes have sufficient signal for modeling. 

# NCHS natality

These are the standard checks to run on a long-format natality file aggregated to the stratum level (county × year × month × race/ethnicity × maternal age × maternal education).

The data structure assumed throughout is a tibble with one row per stratum, with columns for demographic groupings (`fips_mr`, `year`, `month`, `race_eth`, `m_age`, `m_edu_grp`), a births denominator (`births_total`), outcome count variables (e.g. `ghtn`, `preterm_gestat`, `lbw`), and outcome-specific denominators (e.g. `ghtn_denom`, `preterm_gestat_denom`). Each outcome-specific denominator represents the number of individual birth records in that stratum where the outcome field was non-missing. Denominators can differ from `births_total` when outcome fields were missing or not collected.

---

## 1. Coverage checks

### Years and total births present

Confirm that all expected years are present and that national birth counts are stable and in the expected range (~3.6–4.3 million per year):

```r
# Years present
count(dat, year)

# Total births per year
dat %>%
  group_by(year) %>%
  summarise(births = sum(births_total, na.rm = TRUE), .groups = "drop") %>%
  print(n = Inf)
```

### Counties per year

The number of distinct counties per year should be approximately 3,000 and stable across years:

```r
dat %>%
  distinct(fips_mr, year) %>%
  count(year) %>%
  print(n = Inf)
```

### Demographic strata

Check that expected categories are present for each stratifying variable and that there are no unexpected values or empty strings:

```r
walk(c("race_eth", "m_age", "m_edu_grp"), function(v) {
  cat("\n---", v, "---\n")
  print(count(dat, .data[[v]], sort = TRUE), n = Inf)
})
```

### Missingness in stratifying variables

Check that every row has a valid value for each stratifying variable:

```r
dat %>%
  summarise(across(c(fips_mr, year, month, race_eth, m_age, m_edu_grp),
                   ~ sum(is.na(.x)), .names = "na_{.col}"))
```

All values should be zero.

---

## 2. Internal consistency checks

### Sex counts sum to total births

The sum of female and male births should equal `births_total` in every stratum:

```r
dat %>%
  mutate(sex_sum = female + male) %>%
  summarise(
    n_rows       = n(),
    n_mismatch   = sum(sex_sum != births_total, na.rm = TRUE),
    pct_mismatch = mean(sex_sum != births_total, na.rm = TRUE)
  )
```

### Outcome counts do not exceed their denominators

Run consistency checks at the county-year level. Each outcome count should never exceed its denominator (cases cannot exceed valid records), and each denominator should never exceed total births (valid records cannot exceed total births). 

```r
outcome_counts <- c(
  "ghtn", "eclamp", "gdiab", "delivery_adverse",
  "preterm_gestat", "preterm_oe", "lbw", "apgar_low",
  "vent", "seizure", "nicu", "surf", "antibiotic",
  "ca_anen", "ca_mnsb", "ca_cchd", "ca_cdh", "ca_omph",
  "ca_gast", "ca_limb", "ca_cleft", "ca_clpal", "ca_disor",
  "ca_hypo", "ca_down", "abd_wall_defect", "congenital",
  "any_complication"
)

# Aggregate to county-year
dat_cy <- dat %>%
  group_by(fips_mr, year) %>%
  summarise(
    births = sum(births_total, na.rm = TRUE),
    across(all_of(outcome_counts), ~ sum(.x, na.rm = TRUE)),
    across(ends_with("_denom"),    ~ sum(.x, na.rm = TRUE)),
    .groups = "drop"
  )

outcome_pairs <- tribble(
  ~count,              ~denom,
  "ghtn",              "ghtn_denom",
  "eclamp",            "eclamp_denom",
  "gdiab",             "gdiab_denom",
  "delivery_adverse",  "delivery_denom",
  "preterm_gestat",    "preterm_gestat_denom",
  "preterm_oe",        "preterm_oe_denom",
  "lbw",               "lbw_denom",
  "apgar_low",         "apgar_denom",
  "vent",              "vent_denom",
  "seizure",           "seizure_denom",
  "nicu",              "nicu_denom",
  "surf",              "surf_denom",
  "antibiotic",        "antibiotic_denom",
  "ca_anen",           "ca_anen_denom",
  "ca_mnsb",           "ca_mnsb_denom",
  "ca_cchd",           "ca_cchd_denom",
  "ca_cdh",            "ca_cdh_denom",
  "ca_omph",           "ca_omph_denom",
  "ca_gast",           "ca_gast_denom",
  "ca_limb",           "ca_limb_denom",
  "ca_cleft",          "ca_cleft_denom",
  "ca_clpal",          "ca_clpal_denom",
  "ca_disor",          "ca_disor_denom",
  "ca_hypo",           "ca_hypo_denom",
  "ca_down",           "ca_down_denom",
  "abd_wall_defect",   "abd_wall_defect_denom",
  "congenital",        "congenital_denom",
  "any_complication",  "any_complication_denom"
)

outcome_pairs %>%
  mutate(
    # cases exceed valid records — should always be 0
    n_count_gt_denom  = map2_int(count, denom,
      ~ sum(dat_cy[[.x]] > dat_cy[[.y]], na.rm = TRUE)),
    # valid records exceed total births — should always be 0
    n_denom_gt_births = map_int(denom,
      ~ sum(dat_cy[[.x]] > dat_cy[["births"]], na.rm = TRUE))
  )
```

Both columns should be zero for all outcomes. Note that `gdiab`, `nicu`, `surf`, `antibiotic`, `preterm_oe`, `ca_gast`, `ca_clpal`, `ca_limb`, `ca_hypo`, and `ca_cchd` will have denominators of zero for 1999–2002 by design — these fields were not collected on the pre-2003 birth certificate. Zero denominators in those years are expected and should not be treated as errors.

---

## 3. Outcome feasibility and denominator coverage

### Outcome sparsity at county-year level

```r
# Proportion of county-years with zero counts for each outcome 
dat_cy %>%
  summarise(across(
    all_of(outcome_counts),
    ~ mean(.x == 0, na.rm = TRUE),
    .names = "pct_zero_{.col}"
  )) %>%
  pivot_longer(everything(), names_to = "outcome", values_to = "pct_zero") %>%
  mutate(outcome = str_remove(outcome, "pct_zero_")) %>%
  arrange(desc(pct_zero)) %>%
  mutate(pct_zero = scales::percent(pct_zero, accuracy = 0.1)) %>%
  print(n = Inf)

# Proportion of county-years with zero counts for each outcome by year 
dat_cy %>%
  group_by(year) %>%
  summarise(across(
    all_of(outcome_counts),
    ~ mean(.x == 0, na.rm = TRUE),
    .names = "pct_zero_{.col}"
  )) %>%
  pivot_longer(-year, names_to = "outcome", values_to = "pct_zero") %>%
  mutate(outcome = str_remove(outcome, "pct_zero_")) %>%
  arrange(outcome, year) %>%
  mutate(pct_zero = scales::percent(pct_zero, accuracy = 0.1)) %>%
  pivot_wider(names_from = year, values_from = pct_zero) %>%
  print(n = Inf)
```

### Denominator coverage by year

Plot the ratio of each outcome-specific denominator to total births by year to determine denominator coverage by year: 

```r
dat %>%
  group_by(year) %>%
  summarise(
    births_total = sum(births_total, na.rm = TRUE),
    across(ends_with("_denom"), ~ sum(.x, na.rm = TRUE)),
    .groups = "drop"
  ) %>%
  pivot_longer(
    cols      = ends_with("_denom"),
    names_to  = "denom",
    values_to = "denom_sum"
  ) %>%
  mutate(coverage = denom_sum / births_total) %>%
  ggplot(aes(x = year, y = coverage)) +
  geom_line() +
  geom_point(size = 0.8) +
  facet_wrap(~ denom, scales = "free_y") +
  scale_y_continuous(labels = scales::percent) +
  labs(
    x = "Year",
    y = "Outcome coverage (% of total births)",
    title = "Denominator coverage by year"
  ) +
  theme_bw()
```

---

## 4. National trends

Plot national rates over time. Sharp discontinuities in any outcome series may indicate a coding change in the NCHS data rather than a true trend:

```r
dat %>%
  group_by(year) %>%
  summarise(
    births = sum(births_total, na.rm = TRUE),
    across(all_of(outcome_counts), ~ sum(.x, na.rm = TRUE)),
    .groups = "drop"
  ) %>%
  pivot_longer(
    cols      = all_of(outcome_counts),
    names_to  = "outcome",
    values_to = "count"
  ) %>%
  mutate(rate_per_1000 = 1000 * count / births) %>%
  ggplot(aes(x = year, y = rate_per_1000)) +
  geom_line() +
  geom_point(size = 0.8) +
  facet_wrap(~ outcome, scales = "free_y") +
  labs(x = "Year", y = "Rate per 1,000 births") +
  theme_bw()
```

---

## 5. Stratified trends

### By race/ethnicity

```r
dat %>%
  mutate(race_eth = na_if(race_eth, "")) %>%
  filter(!is.na(race_eth)) %>%
  group_by(year, race_eth) %>%
  summarise(
    births = sum(births_total, na.rm = TRUE),
    across(all_of(outcome_counts), ~ sum(.x, na.rm = TRUE)),
    .groups = "drop"
  ) %>%
  pivot_longer(cols = all_of(outcome_counts), names_to = "outcome", values_to = "count") %>%
  mutate(rate_per_1000 = if_else(births > 0, 1000 * count / births, NA_real_)) %>%
  ggplot(aes(x = year, y = rate_per_1000, color = race_eth)) +
  geom_line(linewidth = 0.8) +
  facet_wrap(~ outcome, scales = "free_y") +
  labs(x = "Year", y = "Rate per 1,000 births", color = "Race/ethnicity") +
  theme_bw()
```

### By maternal age

```r
dat %>%
  group_by(year, m_age) %>%
  summarise(
    births = sum(births_total, na.rm = TRUE),
    across(all_of(outcome_counts), ~ sum(.x, na.rm = TRUE)),
    .groups = "drop"
  ) %>%
  pivot_longer(cols = all_of(outcome_counts), names_to = "outcome", values_to = "count") %>%
  mutate(rate_per_1000 = 1000 * count / births) %>%
  ggplot(aes(x = year, y = rate_per_1000, color = m_age)) +
  geom_line(linewidth = 0.8) +
  facet_wrap(~ outcome, scales = "free_y") +
  labs(x = "Year", y = "Rate per 1,000 births", color = "Maternal age") +
  theme_bw()
```

---

## 6. Spatial coverage

Verify that the FIPS codes in the natality data align with your modeling geography:

```r
usa_map <- st_read(paste0(data.folder, "shapefiles/usa_merged_shp_census_500k.gpkg"))
modeling_fips <- usa_map$fips

dat_fips <- dat %>%
  mutate(fips_mr = str_pad(fips_mr, 5, pad = "0")) %>%
  distinct(fips_mr) %>%
  pull()

# Counties in shapefile but not in natality data
setdiff(modeling_fips, dat_fips)

# Counties in natality data but not in shapefile
setdiff(dat_fips, modeling_fips)
```

Check that no county has zero births across all years, which may indicate a retired or reassigned FIPS code:

```r
dat %>%
  group_by(fips_mr) %>%
  summarise(total_births = sum(births_total, na.rm = TRUE), .groups = "drop") %>%
  filter(total_births == 0)
```

---

## Known data limitations 

**2003 birth certificate revision.** Several outcomes (`gdiab`, `nicu`, `surf`, `antibiotic`, `preterm_oe`) were only introduced on the 2003 revised certificate. States adopted the revised certificate at different times between 2003 and 2014. This should be noted as a limitation for analyses and the denominator coverage plots in section 3 can be used to assess the extent of missing data for a given outcome.

**Race/ethnicity coding for 2003-2013.** The detailed race variable `mrace` is ~22% missing for 2003–2013 likely due to inconsistent state reporting during the certificate transition. For these years, `race_eth` is constructed primarily from mracehisp, which is complete but combines American Indian/Alaska Native and Asian/Pacific Islander into a single "Non-Hispanic Other" code (`mracehisp == 8`). Records within this group where `mrace` is missing cannot be assigned to AIAN or Asian/PI and are coded as Other/Unknown. AIAN counts are therefore undercounted during 2003–2013 and race-stratified estimates for that group should be interpreted with caution for those years.


