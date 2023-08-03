# Climate TRACE API
This document covers the Climate TRACE v0 API.

# Overview

## Version

## Status codes

HTTP status codes are used to represent the results of the API call for common value like 400, 404, 500, 304, etc.

## Default result structure

Data in the Climate TRACE API is represented as JSON.

All API endpoints return a JSON object with the following top-level information:

- success: a Boolean value. False if there was an error. Typically, tru if HTTP status code is 2xx or 3xx.
- message: a string; when success is false, will give an explanation of the error.
- data: if success is true, this is the data.

# Glossary

- GPC: Global Protocol for Community-Scale Greenhouse Gas Emission Inventories; robust framework for accounting and reporting city-wide greenhouse gas emissions.

# Endpoints

***

## City endpoints

***

## Total emissions - City code 

### GET /api/climatetrace/v0/city/:locode/:year/subsector/:subsector

**Inputs**

`:locode` is the city UNLOCODE (example: US-NYC)

`:year` is the inventory year (example: 2022)

`:subsector`  is specified as an UUID (example: Industrial Processes and Product uses)

### GET /api/climatetrace/v0/city/:locode/:year/subcategory/:subcategory

**Inputs**

`:locode` is the city UNLOCODE (example: US-NYC)

`:year` is the inventory year (example: 2022)

`:subcategory` is specified as an UUID (example: Cement Production)

Returns the total annual emissions for a city, in a specific year for the whole subsector or subcategory to be reported in the GPC format.

**Output**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object, with the following properties:

- `Emissions:`
    - `co2_mass`: CO2 mass reported in metric tonnes.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in metric tonnes.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `no2_mass`: NO2 mass reported in metric tonnes.
    - `no2_co2eq`: NO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the correspond activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the correspond activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
- `emissions_factor`: 
    - `value`: emissions factor value of the emission factor.
    - `units`: corresponds to the units of the emission factor. Climate TRACE used [SI base units](https://www.nist.gov/pml/owm/metric-si/si-units) and standard abbreviations when is possible.
    - `source`: (????)
    - `gpc_quality`: GPC quality classification for activity data; 'Low', 'Medium' or 'High'.

## Asset's emissions - City code 

### GET /api/climatetrace/v0/city/:locode/:year/subsector/:subsector/asset

**Inputs**

`:locode` is the city UNLOCODE (example: US-NYC)

`:year` is the inventory year (example: 2022)

`:subsector`  is specified as an UUID (example: Industrial Processes and Product uses)

### GET /api/climatetrace/v0/city/:locode/:year/subcategory/:subcategory/asset

**Inputs**

`:locode` is the city UNLOCODE (example: US-NYC)

`:year` is the inventory year (example: 2022)

`:subcategory` is specified as an UUID (example: Cement Production)

Returns the annual emissions by point of emission within a city, for a specific year and subsector or subcategory to be used by the city.

**Output**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object, with the following properties:

- `asset`:
    - `id`: internal Climate TRACE identifier for each individual source of emissions; good for feeding to this or other API endpoints.
    - `name`: name of the entity or asset that produced the emissions; good for showing to humans.
- `ownership`: entity producing emissions.
    - `name`: name that would be on the deed of the property, lowest level shell company that is the holding company.
    - `data_source`: name for the data source with the ownership information.
    - `URL`: URL to retrieve the data source or learn more about it.
    - `location`: Location of the asset in well-known text representation (WKT).
- `capacity`: 
    - `value`: capacity value of the entity producing emissions.
    - `units`: corresponds to the units of the capacity value.
    - `factor`: corresponds to the ratio of the actual asset output (activity) by the asset capacity.
- `activity`: 
    - `value`: activity value of the entity producing the emissions.
    - `units`: corresponds to the units of the activity value.
    - `gpc_quality`: GPC quality classification for activity data; 'Low', 'Medium' or 'High'.

TBD!
## City polygon 

### POST /api/climatetrace/v0/polygon/:year/subsector/:subsector

**Inputs**

`:polygon` is the city boundary representation (example: )

`:year` is the inventory year (example: 2022)

`:subsectorid` is specified as an UUID

### POST /api/climatetrace/v0/polygon/:year/subcategory/:subcategory

**Inputs**

`:polygon` is the city boundary representation (example: )

`:year` is the inventory year (example: 2022)

`:subcategory` is specified as an UUID

Returns for a city, year and specific subsector or subcategory information relevant to the GHG emissions inventory for the city in the format required by the GPC protocol.

**Output**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object that includes geoJSON shape, with the following properties:

Results are same as above
