# SPARK Lab NYC's R Visualization Style Guide for Mortality/Natality Data

This page is a guide for figures for scientific papers, presentations, theses, and other publications from SPARK Lab NYC. It covers the [colour pallets](#1-colour-palettes), [layouts](#2-typography-and-plot-layout), and [export specification](#3-export). Example [R code](#4-example-r-code) is included at the bottom of the page. This code should be used as a template for lab figures.

## 1. Colour Palettes

* **Age Groups (Sequential):**
The full age variable consists of 18 levels: 17 five-year intervals (starting at 0-4 years old) and a top-coded group for ages 85 and older matching the 18 colours contained in this pallet. If a subset of age groups is being plotted, still use the full pallet.

<p align="center">
  <img width="591" height="108" alt="image" src="https://github.com/user-attachments/assets/894179d3-813e-4280-b51b-2c4514ff9c67" />
</p>

```
# colour palette for age groups
age_group_colors <- c(
  "#770042", "#8E0052", "#AA0265", "#CB0A7A", "#E1218A", "#EB3A94",
  "#EF549E", "#F06EA9", "#F495BF", "#AA9FCE", "#61CDF6", "#00B9F0",
  "#00ACE8", "#00A2DD", "#0094CB", "#007CAA", "#005A7E", "#003A57"
)
```

* **Mortality Data Race/Ethnicity (Categorical):** The combined race-ethnicity variable contains 6 groups and reflects the proposed 2030 census joint question on race-ethnicity. The group 'Non-Hispanic more than one race' was introduced starting 2021.

| Colour | Race/Ethnicity | Hex Code | 
| :--- | :--- | :--- | 
| ![Apricot](https://img.shields.io/badge/Apricot-FBAF5C?style=flat-square) | Hispanic and/or Latino | `#FBAF5C` |
| ![Teal](https://img.shields.io/badge/Teal-19BBB4?style=flat-square&logoColor=black) | Non-Hispanic Black or African American | `#19BBB4` |
| ![Green](https://img.shields.io/badge/Light_Olive_Green-ACD372?style=flat-square) | Non-Hispanic Asian or Pacific Islander | `#ACD372` |
| ![Purple](https://img.shields.io/badge/Iris_Orchid_Purple-A763A8?style=flat-square) | Non-Hispanic American Indian or Alaska Native | `#A763A8` |
| ![Red](https://img.shields.io/badge/Bright_Copper_Red-F26C4F?style=flat-square) | Non-Hispanic White | `#F26C4F` |
| ![Grey](https://img.shields.io/badge/Slate_Grey-9BA7B0?style=flat-square) | Non-Hispanic more than one race | `#9BA7B0` |

```
# colour palette for race/ethnicity for mortality data
race_ethnicity_mort_colors <- c(
  "Hispanic and/or Latino"                         = "#FBAF5C",  # orange
  "Non-Hispanic Black or African American"         = "#19BBB4",  # teal
  "Non-Hispanic Asian or Pacific Islander"         = "#ACD372",  # green
  "Non-Hispanic American Indian or Alaska Native"  = "#A763A8",  # purple
  "Non-Hispanic White"                             = "#F26C4F",  # red
  "Non-Hispanic more than one race"                = "#9BA7B0"   # grey
)
```

* **Natality Data Race/Ethnicity (Categorical):** For natality data the combined race-ethnicity variable contains 5 groups. The group 'Non-Hispanic Other' contains 'Non-Hispanic Asian or Pacific Islander' and 'Non-Hispanic American Indian or Alaska Native' individuals.

| Colour | Race/Ethnicity | Hex Code | 
| :--- | :--- | :--- | 
| ![Apricot](https://img.shields.io/badge/Apricot-FBAF5C?style=flat-square) | Hispanic and/or Latino | `#FBAF5C` |
| ![Teal](https://img.shields.io/badge/Teal-19BBB4?style=flat-square&logoColor=black) | Non-Hispanic Black or African American | `#19BBB4` |
| ![Navy](https://img.shields.io/badge/Navy-3d518B?style=flat-square) | Non-Hispanic Other | `#3d518B` |
| ![Red](https://img.shields.io/badge/Bright_Copper_Red-F26C4F?style=flat-square) | Non-Hispanic White | `#F26C4F` |
| ![Grey](https://img.shields.io/badge/Dark_Grey-555555?style=flat-square) | Non-Hispanic more than one race/Unknown | `#555555` |

```
# colour palette for race/ethnicity for natality data
race_ethnicity_nat_colors <- c(
  "Hispanic and/or Latino"                         = "#FBAF5C",  
  "Non-Hispanic Black or African American"         = "#19BBB4", 
  "Non-Hispanic Other"                             = "#3d518B",  
  "Non-Hispanic White"                             = "#F26C4F",  
  "Non-Hispanic more than one race/Unknown"        = "#555555"   
)
```
* **Sex Group (Categorical):** This variable refers to an individual's biological sex at birth.

| Colour | Sex | Hex Code | 
| :--- | :--- | :--- | 
| ![Dark Cyan](https://img.shields.io/badge/Dark_Cyan-3f6961?style=flat-square) | Female | `#3f6961` |
| ![Mustard Yellow](https://img.shields.io/badge/Mustard_Yellow-EAB63E?style=flat-square&logoColor=black) | Male | `#EAB63E` |


```
# colour palette for sex
sex_colors <- c(
  "Female"       = "#3f6961",  
  "Male"         = "#EAB63E"  
)
```

* **U.S. Census Region (Categorical):** Geographic regions are based on the U.S. Census Bureau regional classification. These four regions are used for visualization and descriptive analyses.
| Colour | Region | States Included | Hex Code |
| :--- | :--- | :--- | :--- | 
| ![Olive Green](https://img.shields.io/badge/Olive_Green-828857?style=flat-square) | Northeast | CT, ME, MA, NH, NJ, NY, PA, RI, VT | `#828857` |
| ![Sand](https://img.shields.io/badge/Sand-EBD894?style=flat-square)  | Midwest | IL, IN, IA, KS, MI, MN, MO, NE, ND, OH, SD, WI | `#EBD894` |
| ![Taupe](https://img.shields.io/badge/Taupe-B3936C?style=flat-square) | South | AL, AR, DE, DC, FL, GA, KY, LA, MD, MS, NC, OK, SC, TN, TX, VA, WV | `#B3936C` |
| ![Blush Pink](https://img.shields.io/badge/Blush_Pink-FABAB7?style=flat-square) | West | AK, AZ, CA, CO, HI, ID, MT, NV, NM, OR, UT, WA, WY | `#FABAB7` |

```
 # colour palette for U.S. Census regions
region_colors <- c(
  "Northeast" = "#828857",  # olive green
  "Midwest"   = "#EBD894",  # sand
  "South"     = "#B3936C",  # taupe
  "West"      = "#FABAB7"   # blush pink
)
```

* **Mortality/Natality Rates (Sequential):** 
This palette is for mortality/natality rates being presented sequentially (lowest to highest) (e.g. mapping county-level age-standardized mortality rates).

| Colour | Level | Hex Code | 
| :--- | :--- | :--- | 
| ![Cream](https://img.shields.io/badge/Cream-F2EBCF?style=flat-square) | Low | `#F2EBCF` |
| ![Lavender](https://img.shields.io/badge/Lavender-C4AEDB?style=flat-square&logoColor=black) | Mid-Low | `#C4AEDB` |
| ![Purple](https://img.shields.io/badge/Purple-6B4A9A?style=flat-square) | Mid-High | `#6B4A9A` |
| ![Grape](https://img.shields.io/badge/Grape-32135C?style=flat-square) | High | `#32135C` |

```
# colour palette for sequential rates
sequential_rate_colors <- c("#F2EBCF", "#C4AEDB", "#6B4A9A", "#32135C")
```

* **Mortality/Natality Ratios (Diverging):**
In these ratios, 1 represents the national average; values less than 1 indicate lower-than-average rates, while values greater than 1 indicate higher-than-average rates. This palette can be used for mapping standardized mortality ratios (SMR).

| Colour | Meaning | Hex Code | Point |
| :--- | :--- | :--- | :--- |
| ![Blue](https://img.shields.io/badge/Steel_Blue-2D6FA3?style=flat-square) | Below National Avg | `#2D6FA3` | Low |
| ![Cream](https://img.shields.io/badge/Cream-F2EBCF?style=flat-square&logoColor=black) | At National Avg | `#F2EBCF` | Midpoint (1.0) |
| ![High](https://img.shields.io/badge/Crimson_Red-C9405A?style=flat-square) | Above National Avg | `#C9405A` | High |

```
# colour palette for diverging rates
diverging_rate_colors <- c(
  "low"    = "#2D6FA3",  
  "mid"    = "#F2EBCF", 
  "high"   = "#C9405A" 
)
```

## 2. Typography and Plot Layout

* **Font:** 
<br>_Avenir_ for body text 
<br>_Avenir_Heavy_ for titles and facet strips

* **Text Size:** 
  * For maps
<br>_size 12_ for titles
<br>_size 11_ for titles and facet strips
<br>_size 7_ for legend titles and text
  * For all other plots
<br>_size 11_ theme_classic default size

| Plot Element | Stacked Bar | Line Time Series Plot | Map |
| :--- | :--- | :--- | :--- |
| Plot Title | 11pt | 11pt | 12pt |
| Facet Strip Text | 11pt | 11pt | 11pt |
| Axis Labels | 11pt | 11pt |  |
| Axis Tick Text | 11pt | 11pt |  |
| Legend Title | 11pt | 11pt | 7pt |
| Legend Text | 11pt | 11pt | 7pt |

* **Default ggplot Theme:** 
<br> _theme_void_ for maps 
<br> _theme_classic()_ for all other plots

* **Legend Configuration:** 
<br> _bottom_ placement for figure with justification centered for maps

* **Map Projection:** 
<br> _Albers Equal Area Conic projection_ for US national maps 

```
# set the crs to 5070
library(sf)
us_counties_sf <- st_read("~/usa_merged_shp.gpkg") %>%
  st_transform(crs = 5070)
```
* **Faceting:** Facet by sex with female first (alphabetically ordered)

| Figure Type | Facet Position |
| :--- | :--- |
| Stacked Bar | Vertical (Stacked) |
| Line Time Series Plot | Vertical (Stacked) |
| Map | Horizontal |

## 3. Export

* **Resolution:** 300 DPI

* **Dimensions:**

| Figure Type | Width (in inches) | Height (in inches) |
| :--- | :--- | :--- |
| Stacked Bar | 6 | 8 |
| Line Time Series Plot | 4 | 6 |
| Map | 12 | 4 |



## 4. Example R Code

This section contains example code that should be used a template for figures.

All figures in this guide were generated using the ggplot2 package and used dplyr for data management.
```
# load in required packages
library(ggplot2)
library(dplyr)
```

* **Stacked Bar: all-cause deaths by age group and year**

<img width="450" height="600" alt="image" src="https://github.com/user-attachments/assets/064b695c-76c3-42a2-bd05-19307b4ef12a" />

```
# load raw death count data
dat <- readRDS(x) 

age_levels <- dat %>%
  distinct(age_group) %>%
  mutate(age_start = as.numeric(str_extract(age_group, "^\\d+"))) %>%
  arrange(age_start) %>%
  pull(age_group)

deaths_by_age <- dat %>%
  filter(!is.na(deaths)) %>%
  group_by(sex, year, age_group) %>%
  summarise(deaths = sum(deaths, na.rm = TRUE), .groups = "drop") %>%
  mutate(
    age_group = factor(age_group, levels = age_levels),
    sex       = recode(sex, "F" = "Females", "M" = "Males")
  )

# create colour palette
colors <- c(
  "#770042", "#8E0052", "#AA0265", "#CB0A7A", "#E1218A", "#EB3A94",
  "#EF549E", "#F06EA9", "#F495BF", "#AA9FCE", "#61CDF6", "#00B9F0",
  "#00ACE8", "#00A2DD", "#0094CB", "#007CAA", "#005A7E", "#003A57"
)

ggplot(deaths_by_age, aes(x = year, y = deaths, fill = age_group)) +
  geom_col() +
  scale_fill_manual(values = colors, 
                    guide = guide_legend(title.position = "top", nrow = 2, byrow = TRUE)) +
  facet_wrap(~sex, ncol = 1) +
  scale_x_continuous(breaks = seq(2000, 2024, by = 2)) +
  scale_y_continuous(labels = scales::comma) +
  labs(
    x     = NULL,
    y     = "Total deaths",
    fill  = "Age group (years)"
  ) +
  theme_classic(base_family = "Avenir") +
  theme(
    axis.text.x      = element_text(angle = 45, hjust = 1),
    axis.line        = element_line(linewidth = 0.25 / .pt),
    axis.ticks       = element_line(linewidth = 0.25 / .pt),
    plot.title       = element_text(family = "Avenir Heavy", hjust = 0),
    strip.background = element_blank(),
    strip.text       = element_text(family = "Avenir Heavy", hjust = 0, size = rel(1)),
    legend.position  = "bottom",
    legend.key.size = unit(8, "pt")
  )

ggsave(file.path(figures.folder, "deaths_by_age.png"),
       width = 6, height = 8, dpi = 300)
```

* **Line Plot: Alzheimer's disease and related dementias age-standardized mortality rate by race** 

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/3612351e-fe2e-4171-a8b9-6d26980caa4a" />

```
# load in modelled posterior summaries
out_F <- readRDS(x)
out_M <- readRDS(y)

race_colors <- c(
  "Hispanic and/or Latino"                         = "#FBAF5C",  # orange
  "Non-Hispanic Black or African American"         = "#19BBB4",  # teal
  "Non-Hispanic Asian or Pacific Islander"         = "#ACD372",  # green
  "Non-Hispanic American Indian or Alaska Native"  = "#A763A8",  # purple
  "Non-Hispanic White"                             = "#F26C4F",  # red
  "Non-Hispanic more than one race"                = "#9BA7B0"   # grey
)

race_levels <- c(
  "Non-Hispanic White",
  "Non-Hispanic Black or African American",
  "Hispanic and/or Latino",
  "Non-Hispanic American Indian or Alaska Native",
  "Non-Hispanic Asian or Pacific Islander",
  "Non-Hispanic more than one race"
)

national_race <- bind_rows(
  out_F$national_race %>% mutate(sex = "Females"),
  out_M$national_race %>% mutate(sex = "Males")
) %>%
  mutate(
    race = factor(race, levels = race_levels),
    sex  = factor(sex, levels = c("Females", "Males"))
  )

ggplot(national_race, aes(x = year, y = asmr_med, colour = race, fill = race)) +
  geom_ribbon(aes(ymin = asmr_lo, ymax = asmr_hi), alpha = 0.2, colour = NA) +
  geom_line(linewidth = 0.5) +
  scale_colour_manual(values = race_colors, guide = guide_legend(ncol = 1)) +
  scale_fill_manual(values = race_colors) +
  scale_x_continuous(breaks = seq(2000, 2024, by = 2)) +
  scale_y_continuous(limits = c(0, NA), labels = scales::comma) +
  facet_wrap(~sex, ncol = 1) +
  labs(
    x      = NULL,
    y      = "Age-adjusted death rate (per 100,000)",
    colour = NULL,
    fill   = NULL
  ) +
  theme_classic(base_family = "Avenir") +
  theme(
    axis.text.x        = element_text(angle = 45, hjust = 1),
    axis.line          = element_line(linewidth = 0.25 / .pt),
    axis.ticks         = element_line(linewidth = 0.25 / .pt),
    plot.title         = element_text(family = "Avenir Heavy", hjust = 0),
    strip.background   = element_blank(),
    strip.text         = element_text(family = "Avenir Heavy", hjust = 0, size = rel(1)),
    legend.position    = "bottom",
    legend.key.height  = unit(10, "pt")
  )

ggsave(file.path(figures.folder, "asmr_line_by_race.png"),
       width = 4, height = 6, dpi = 300)
```

* **Map: county age-standardized mortality rate — 2024** 

<img width="964" height="392.33334" alt="image" src="https://github.com/user-attachments/assets/9986105e-0384-444a-a0f4-01cd4ca7faa9" />

```
# load in modelled posterior summaries
out_F <- readRDS(x)
out_M <- readRDS(y)

# load in county shapefile
shp <- st_read(file.path(data.folder, "shapefiles/usa_merged_shp.gpkg"), quiet = TRUE)

county_asmr <- bind_rows(
  out_F$county_overall %>% mutate(sex_label = "Females"),
  out_M$county_overall %>% mutate(sex_label = "Males")
) %>%
  filter(year == 2024) %>%
  mutate(sex_label = factor(sex_label, levels = c("Females", "Males")))

map_dat <- shp %>%
  filter(substr(fips, 1, 2) != "72") %>%
  left_join(county_asmr, by = "fips")

state_boundaries <- shp %>%
  mutate(state_fips = substr(fips, 1, 2)) %>%
  filter(state_fips != "72") %>%
  group_by(state_fips) %>%
  summarise(geometry = st_union(geom), .groups = "drop")

# Adjust map values until the colors look nice
map_colors <- c("#F2EBCF", "#C4AEDB", "#6B4A9A", "#32135C")
map_values  <- scales::rescale(c(0, 0.2, 0.5, 1))

ggplot(map_dat) +
  geom_sf(aes(fill = asmr_med), colour = NA) +
  geom_sf(data = state_boundaries, fill = NA, colour = "black", linewidth = 0.15) +
  scale_fill_gradientn(
    name     = "Age-adjusted ADRD death rate (per 100,000)",
    colours  = map_colors,
    values   = map_values,
    na.value = "grey80",
    guide    = guide_colourbar(
      title.position = "top",
      title.hjust    = 0,
      barwidth       = unit(6, "cm"),
      barheight      = unit(0.3, "cm"),
      ticks          = FALSE,
      frame.colour   = NA
    )
  ) +
  facet_wrap(~sex_label, nrow = 1) +
  theme_void(base_family = "Avenir") +
  theme(
    plot.title           = element_text(family = "Avenir Heavy", hjust = 0, size = 12,
                                        margin = margin(b = 8)),
    plot.margin          = margin(t = 12, r = 5, b = 5, l = 5),
    strip.text           = element_text(family = "Avenir Heavy", hjust = 0, size = 11),
    legend.position      = "bottom",
    legend.justification = "centre",
    legend.margin        = margin(l = 8),
    legend.title         = element_text(family = "Avenir", size = 7),
    legend.text          = element_text(family = "Avenir", size = 7)
  )

ggsave(file.path(figures.folder, "asmr_map_by_race.png"),
       width = 12, height = 4, dpi = 300)
```

* **Map: county standardized mortality ratio — 2024 (county age-standardized mortality rate / national age-standardized mortality rate)** 

<img width="954.66667" height="396" alt="image" src="https://github.com/user-attachments/assets/588e90ea-9e51-4a19-9f52-4e549008d48b" />

```
# load in modelled posterior summaries
out_F <- readRDS(x)
out_M <- readRDS(y)

# load in county shapefile
shp <- st_read(file.path(data.folder, "shapefiles/usa_merged_shp.gpkg"), quiet = TRUE)

national_2024 <- bind_rows(
  out_F$national_overall %>% filter(year == 2024) %>% mutate(sex_label = "Females"),
  out_M$national_overall %>% filter(year == 2024) %>% mutate(sex_label = "Males")
) %>%
  select(sex_label, national_asmr = asmr_med)

county_smr <- bind_rows(
  out_F$county_overall %>% filter(year == 2024) %>% mutate(sex_label = "Females"),
  out_M$county_overall %>% filter(year == 2024) %>% mutate(sex_label = "Males")
) %>%
  left_join(national_2024, by = "sex_label") %>%
  mutate(
    smr       = asmr_med / national_asmr,
    sex_label = factor(sex_label, levels = c("Females", "Males"))
  )

smr_dat <- shp %>%
  filter(substr(fips, 1, 2) != "72") %>%
  left_join(county_smr, by = "fips")

smr_limit <- 2  # cap at 2 so the color scale looks nice

ggplot(smr_dat) +
  geom_sf(aes(fill = smr), colour = NA) +
  geom_sf(data = state_boundaries, fill = NA, colour = "black", linewidth = 0.15) +
  scale_fill_gradient2(
    low      = "#2D6FA3",
    mid      = "#F2EBCF",
    high     = "#C9405A",
    midpoint = 1,
    limits   = c(2 - smr_limit, smr_limit),
    oob      = scales::squish,
    breaks   = c(0, 0.5, 1.0, 1.5, 2.0),
    labels   = c("0", "0.5", "1.0", "1.5", "2+"),
    na.value = "grey80",
    name     = "ADRD Standardized Mortality Ratio",
    guide    = guide_colourbar(
      title.position = "top",
      title.hjust    = 0,
      barwidth       = unit(6, "cm"),
      barheight      = unit(0.3, "cm"),
      ticks          = FALSE,
      frame.colour   = NA
    )
  ) +
  facet_wrap(~sex_label, nrow = 1) +
  theme_void(base_family = "Avenir") +
  theme(
    plot.title           = element_text(family = "Avenir Heavy", hjust = 0, size = 12,
                                        margin = margin(b = 8)),
    plot.margin          = margin(t = 12, r = 5, b = 5, l = 5),
    strip.text           = element_text(family = "Avenir Heavy", hjust = 0, size = 11),
    legend.position      = "bottom",
    legend.justification = "centre",
    legend.margin        = margin(l = 8),
    legend.title         = element_text(family = "Avenir", size = 7),
    legend.text          = element_text(family = "Avenir", size = 7)
  )

ggsave(file.path(figures.folder, "smr_map_2024.png"),
       width = 12, height = 4, dpi = 300)
```
[back to top of page](https://github.com/sparklabnyc/resources/wiki/Figures-style-guide#spark-lab-nycs-r-visualization-style-guide-for-mortalitynatality-data)