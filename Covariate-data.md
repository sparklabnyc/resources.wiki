## US covariates

[US covariates](https://github.com/rmp15/covariates_annual_infer)

## Global Relative Deprivation Index

[Global Gridded Relative Deprivation Index (GRDI)](https://github.com/sparklabnyc/grdi-data)

## Social Vulnerability Index

TBC
## IPUMS app

Browse the full NHGIS catalog : datasets, time series tables, and shapefiles
Search,filter and download data by topic, geography (state, county, tract, etc.), and year

### Getting started 
```
# Pull the app repo
git clone git@github.com:sparklabnyc/ipums-wrapper.git
cd ipums-wrapper

#Insert your api key
export IPUMS_API_KEY="your-key-here"

# Make sure docker is downloaded
docker compose -f code/ipums_proxy/docker-compose.yml up --build
```
Open your browser at http://localhost:5173 to start exploring.
