U.S. counties are not perfectly stable over time. Although changes are relatively rare, counties can be created, dissolved, merged, split, or renamed. As a result, county identifiers (i.e. FIPS codes) that appear in earlier years of a dataset may no longer exist in later years, or may represent different geographic areas.

This creates a problem for longitudinal analysis: if county boundaries change, then the unit of analysis is no longer consistent over time. 

To address this, counties that undergo structural changes must be harmonized to a common geography. The most common and defensible approach is to merge counties to the highest stable geographic level that exists across all years of the dataset.

In practice, this means:

* If counties merge: all historical observations are aggregated to the post-merge county.
* If a county splits: its data are reassigned or aggregated to the parent geography that remains consistent over time.
* If a county is dissolved or reclassified: it is combined with its successor unit(s) so that no “orphan” geographies remain.

For both `nchs_raw_natality_process` and `nchs_raw_mortality_process`, we maintain a reference spreadsheet that documents how county FIPS codes should be harmonized. The file is located at: `data/fips_lookup/county_groups.xlsx`

The spreadsheet contains:
* **affected_fips** – FIPS codes that require reassignment
* **new_fips_code** – the FIPS code representing the merged or harmonized geography
* **notes** – documentation of the source and rationale for the change

Most of the county boundary information is drawn from the supplemental materials of this paper: https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2626194

While is possible to hardcode these FIPS changes into the code, it is actually much easier to directly read directly from the spreadsheet. The example code below demonstrates how to do this:

```
# Read in county group reference
county_groups <- read_excel(paste0(fips.lookup.folder, "county_groups.xlsx"))

# Make sure that fips are padded with 0s
county_groups$affected_fips <- str_pad(as.character(county_groups$affected_fips), 5, pad = "0")
county_groups$new_fips_code <- str_pad(as.character(county_groups$new_fips_code), 5, pad = "0")

# Replace fips codes
dat.us <- dat.us %>%
  left_join(
    county_groups %>%
      select(affected_fips, new_fips_code),
    by = c("fips" = "affected_fips")
  ) %>%
  mutate(
    fips = if_else(
      is.na(new_fips_code),
      fips,
      new_fips_code
    )
  ) %>%
  select(-new_fips_code)
```

Because county geographies are merged to create stable analytical units, the same logic must be applied to US county shapefiles. There are two types of shapefiles you might use: a “nice” shapefile for maps and figures (available from the R package `usmap`), and a geographically accurate shapefile required for spatial joins and environmental data linkage (available from the R package `tigris`).

Below is an example showing how to merge county geometries using the reference file and the `usmap` package:

```
# Read in county groups reference
fips_groups <- read_excel(paste0(fips.lookup.folder, "county_groups.xlsx"))[,3:4] %>%
  mutate(affected_fips = str_pad(as.character(affected_fips), 5, pad = "0"),
         new_fips_code = str_pad(as.character(new_fips_code), 5, pad = "0"))

# Get US county shape file for 2024
counties_sf <- us_map(regions = "counties",
                      data_year = 2024) %>%
  usmap_transform() %>%
  st_as_sf() %>%
  mutate(fips = str_pad(as.character(fips), 5, pad = "0")) %>%
  left_join(fips_groups, by = join_by("fips" == "affected_fips")) %>%
  mutate(new_fips_code = coalesce(new_fips_code, fips))

# Merge county groups
merged_sf <- counties_sf %>%
  group_by(new_fips_code) %>%
  summarise(
    geom = st_union(geom),
    .groups = "drop"
  ) %>%
  rename(fips = new_fips_code)
```

A similar approach can be used with county shapefiles from the `tigris` package.

To avoid having to repeat this process, the resulting harmonized shapefiles are saved in the repository:
`data/usa_merged_shp.gpkg` is the “nice” shapefile, and
`data/usa_merged_shp_census_500k.gpkg` is the geographically accurate Census shapefile (zipped due to its size).
