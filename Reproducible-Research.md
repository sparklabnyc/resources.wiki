## Intro to Reproducible Research

### Overview
Scientific findings and evidence are strengthened if they can be replicated and confirmed by other researchers. Transparency in research, through documentation and Open Access, allows others to reproduce and add to your results. New researchers can reuse data or code from prior projects to verify old findings or develop new analyses.

### Definitions

**Reproducible**: A study is reproducible when independent researchers can use the same data and code provided by the original authors to obtain the same results.

**Replicable**: A study is replicable when independent researchers collect new data and follow the same experimental or analytical procedures as the original study and still arrive at the same findings.

### Why does Reproducibility Matter 

Reproducibility isn't just about being able to rerun code. It's about being able to build on the foundation that the study establishes. Reproducibility promotes scientific integrity, collaboration, and equity. 

### Benefits and Risks

There are many benefits to having your study be reproducible:
  - Verification: Others can independently check results and methods
  - Reuse: Code and Data can be used to support new studies
  - Peer Access: Leads to faster peer reviews and more citations
  - Educational Utility: Trains students and emerging researchers

But it also comes with some drawbacks:
  - Time and Effort: Writing reproducibly will take more time and planning. Documentation will take longer and needs more guidance
  - Data Sensitivity: Not all data can be shared due to restrictions and guidelines.
  - Fear of Error Exposure: Some researchers may hesitate to share code that might reveal errors or mistakes

## Open Research
Open research aims to transform research by making it more reproducible, transparent, and collaborative. Open research is the practice of making research data and code publicly accessible.

To achieve this, each element of the research process should:

* _Be publicly available_: It is difficult to use and benefit from knowledge hidden behind barriers, so make the code and data accessible.
* _Be reusable_: Research methods need to be licensed appropriately, so that prospective users know any limitations on reuse.
* _Be transparent_: Provide clear statements of how the research findings were produced and what they contain.

Open Research aims to encourage collaboration and continuation. It is also a nice habit to document your work.

* _Open Data_: Documenting and sharing research data openly.
* _Open Source Software_: Documenting research code and methods.
* _Open Hardware_: Documenting designs, materials, and other relevant information related to hardware.
* _Open Access_: Making all published outputs accessible for use and impact.
* _Open Notebooks_: An emerging practice where emerging researchers make their entire research process publicly available.

## Version Control
The work of many contributors in the group needs to be managed into a single set of shared working documents. The management of changes or additions made in a file or project is called versioning. Reproducibility requires providing the code and data used to create a figure. In practice, the data and code are changed regularly, but you must record when these changes are made and why. Version control is a method to record changes made in a file so you and your collaborators can track its history and review any modifications. GitHub is a powerful tool for version control and is recommended because it allows contributors to see the versions and changes, as well as make additions.

Version control is essential for collaborative projects where many people work on the same data or code at the same time and build on each other’s work. With a version control system, the changes made by different people can be tracked and often merged automatically, saving a significant amount of manual effort. Your findings will be easier to reproduce and build upon. Additionally, version control hosting services like GitHub, GitLab, and others offer structured ways to communicate and collaborate, such as through pull requests, code reviews, and issues.

## Code Reproducibility 

### Introduction

**[Code Reproducibility Exemplars](https://github.com/sparklabnyc)**

This guide provides an in-depth look at how to use code reproducibility in research projects using GitHub. We will provide a real-world exemplar drawn from the [USA Floods Mortality GitHub repository](https://github.com/sparklabnyc/usa_floods_mortality_2024). This repository exemplifies best practices in reproducible research from environment setup and code organization to documentation.

### Reproducible Environments
Ensuring that others can run your code in your same environment is key to reproducibility.

A reproducible environment ensures that your code runs the same way on different machines by keeping the versions of packages and system dependencies consistent. This prevents errors from version changes. 

```md 
#1.Load packages on CRAN

#1a.Add new packages here, as necessary 
list.of.packages = c('acs','BiocManager','dlnm','dplyr','ecm','Epi','fiftystater','foreign', 'fst','ggpubr','ggplot2', 'graph','graticule',
                     'haven','here', 'janitor','lubridate', 'mapproj','maptools','mapview','MetBrewer','pipeR','raster',
                     'RColorBrewer','readxl', 'rgdal', 'rgeos','rnaturalearth','rnaturalearthdata','scales', 'sf','sp','sqldf', 'survival','splines',
                     'table1', 'tidycensus', 'tidyverse', 'totalcensus', 'usmap','zipcodeR','zoo', 'INLA', 'Rgraphviz','fmesher')

#1b.Check if list of packages is installed. If not, it will install ones not yet installed
new.packages <- list.of.packages[!(list.of.packages %in% installed.packages()[,"Package"])]
if(length(new.packages)) invisible(install.packages(new.packages,repos = "https://cloud.r-project.org"))

#1c.load packages
invisible(lapply(list.of.packages, require, character.only = TRUE, quietly=TRUE))

#devtools::install_github("wmurphyrd/fiftystater")
```
This is a decent example of a reproducible environment, which automatically checks for and installs the required R packages used for the program. This allows anyone running the code to have the same execution environment

### Code
TBC

### Data
TBC

### Documentation and Notes
TBC

### README
A clear README file is essential to code reproducibility. It allows others to understand and explains its purpose within the context of the project. In a README, it should include a brief description of the project and an overview of the program file's function. Additionally, it can provide further information such as data availability and links to related files. It should also offer clear instructions or tips on environment setup and how to reproduce the analysis.

```md 
# Large floods drive changes in cause-specific mortality in the United States
Victoria D Lynch, Johnathan Sullivan, Aaron Flores, Sarika Aggarwal, Rachel C Nethery, Marianthi-Anna Kioumourtzoglou, Anne E Nigra, Robbie M Parks. Nature Medicine. 2025

## Project description

This dataset and code is used for the paper

https://www.nature.com/articles/s41591-024-03358-z
``` 

This section provides the basic information about the project and its related publications.

```md

## 2.Code 

### 2a.Data prep code
a_00_get_county_pop: code to read-in county- and month-specific population estimates from Robbie Parks' CDC Monthly Population Inference project; also includes alternative approach for annual population estimates from US Census Bureau and SEER data. Output saved in 1c. supportive datasets folder; no need to run 

a_00_process_nchs_mortality: do not run locally; code to process mortality data 

a_01_prep_exposure_data: add flood type to Global Flood Database data; identify floods missing from GFD

a_02_create_exposure_variables: create flood exposure variables by population thresholds 

a_03_add_lags_to_floods: create lagged flood exposure variables 

### 2b.Data exploration code
b_00_compare_flood_datasets: identify flood events in DFO and NCEI that are not currently in GFD; no need to run unless specifically comparing flood datasets

b_01_flood_event_eda: barplots and histograms to assess the number and duration of flood events by flood cause 

b_02_flood_eda_maps: maps of flood count by county and by flood cause (cyclonic storms, heavy rain, rain and snow, ice jams and dam breaks)

b_03_mortality_eda: code for mortality plots

b_04_exposure_histogram: code to make exposure threshold histogram

b_05_manuscript_values: code to show how specific values in manuscript are calculated
```

This part of the README shows the descriptions of files and their purpose, and how they fit into the project workflow. 

```md

## 5. Figures
All figures for manuscript and supplement 

note: please run create_folder_structure.R first to create folders which may not be there when first loaded.
```

The README should also include notes on how to set up the environment and run specific scripts to ensure that the code executes properly 

```md

## Data Availability 
Flood data used in this analysis are available via https://github.com/vdl2103/usa_floods_mortality/tree/main/01_data/1a_exposure_data

Mortality data is available from https://www.cdc.gov/nchs/nvss/bridged_race.htm
```

It can even be used to inform users where the data was sourced from, which further enhances the project’s reproducibility and transparency.

### Directory
Organizing files is a clear cornerstone of reproducible research. A well-structured directory makes it easier for collaborators to understand, navigate, and run the code.

```md
.
├── 01_data
│   ├── 1a_exposure_data
│   │   ├── FloodArchive.csv
│   │   ├── dfo_usa_county_panel_20220629.csv
│   │   ├── floods_not_in_gfd.csv
│   │   ├── gfd_county_panel.csv
│   │   ├── gfd_usa_county_panel_20230224.csv
│   │   ├── gfd_with_flood_type.csv
│   │   └── ncei_usa_county_panel_20230222.csv
│   ├── 1b_outcome_data
│   │   └── mortality_cs_fips_sex_age_2001_2018.csv
│   ├── 1c_supportive_datasets
│   │   └── fips_to_state.csv
│   ├── map_objects.R
│   └── objects.R
├── 02_code
│   ├── 20_functions
│   │   ├── 01_data_processing_functions.R
│   │   ├── 02_eda_functions.R
│   │   ├── 03_model_development_functions.R
│   │   ├── 04_model_functions.R
│   │   ├── 05_model_plotting_functions.R
│   │   └── script_initiate.R
│   ├── 2a_data_prep
│   │   ├── a_00_get_county_pop.R
│   │   ├── a_00_process_nchs_mortality.R
│   │   ├── a_01_prep_exposure_data.R
│   │   ├── a_02_create_exposure_variables.R
│   │   ├── a_03_add_lags_to_floods.R
│   │   └── load_data.R
│   ├── 2b_data_exploration
│   │   ├── b_00_compare_flood_datasets.R
│   │   ├── b_01_floods_eda.R
│   │   ├── b_02_flood_eda_maps.R
│   │   ├── b_03_mortality_eda.R
│   │   ├── b_04_exposure_histogram.R
│   │   └── b_05_manuscript_values.R
│   ├── 2c_models
│   │   ├── c_00_create_subcause_group_datasets.R
│   │   ├── c_01_model_comparison.R
│   │   └── c_02_run_model.R
│   ├── 2d_model_plotting
│   │   └── d_01_plot_model_output.R
│   └── packages_to_load.R
├── 03_output
│   ├── 3a_eda_output
│   │   ├── maps_flood_exposure_area.jpeg
│   │   ├── maps_flood_exposure_pop.jpeg
│   │   ├── maps_flood_type_any_pop_expo.jpeg
│   │   ├── seasonal_mortality.jpeg
│   │   └── ts_data.jpeg
│   ├── 3b_model_output
│   └── model_comparison_table.csv
├── 04_tables
├── 05_figures
├── 06_literature
├── 07_drafts
```
Here is an example of a well-organized project directory. It includes a clearly labeled folder and file names to give users an understanding of what each component contains and its purpose with just a glance. For instance, all files listed under data contain data used, and figures likewise contain the figures. Each file is also labeled with an appropriate extension, such as .csv, .r, or .csv, which makes it easier to identify the file type. Descriptive filenames such as mortality_cs_fips_sex_age_2001_2018.csv and b_00_compare_flood_datasets.R help users understand the context and realize the usage of the file without needing to open the files. This type of directory layout improves transparency and accessibility, allowing collaborators to quickly locate files. In summary, a reproducible research directory should be logically structured and labeled clearly, making it easier for anyone to navigate an unfamiliar project.

## Licensing 
Licensing is a critical component of reproducible and open research. It determines how others may use, adapt, and share your work. A good licensing choice protects your rights while enabling collaborative reuse. Without a license, others cannot legally use your work.

### What is Licensing

Licensing governs the legal use of intellectual property, including:

- **Copyright**: Granted to authors of original works (code, papers, images, datasets).
- **Patents**: Protect inventions or processes, often not applicable to most open research outputs.
- **Trademarks**: Protect logos and names used for branding a tool, software, or service.

### Types of Licenses

| Type           | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| **Proprietary**   | Grants users the right to use software while the developer retains ownership and control over the software's intellectual property (default if no license is provided)  |
| **Permissive**    | Allows users to freely use, modify, and distribute the software with minimal restrictions (e.g., MIT, BSD, Apache 2.0). |
| **Copyleft**      | Allows users to freely use, modify, and distribute the software, as well as any derivative works, but with the condition that these freedoms are preserved in any redistributed versions |
| **Restrictive**   | Limits reuse for specific purposes only (e.g., non-commercial, research only). |

For Stored Data and Code, you can place a LICENSE file in your GitHub repo.

## Citations and Attribution
Citations and attribution are crucial in academic and research settings for acknowledging the intellectual contributions of others. 

In reproducible research, citations and attribution are very critical. Providing proper attribution allows all contributors to receive appropriate credit and allows for greater transparency. It allows others to build on your work and verify the findings. 

To do so, use licenses that require attribution and acknowledge the work of contributors, use automatic citation managers such as Zotero to cite, and provide all research objects.