# General Description

This document covers the global API v0 for CityCatalyst. 
The API responds with emission data in JSON format with the following top-level information:

- success: a Boolean value. False if there was an error. Typically, true if HTTP status code is 2xx or 3xx.
- message: a string; when success is false, will give an explanation of the error.
- data: if success is true, this is the data.

The subsector identifiers ONLY work for v7 of the GPC inventory. If we need other versions, we'll need to expand this API.

# City LOCODE source endpoints

## GET /api/v0/source/:source_name/city/:locode/:year/:gpcReferenceNumber

**Path Parameters**

`:source_name` is the name of the data provider or the data source name (example: deie_mendoza)

`:locode` is the city UNLOCODE (example: US NYC) (country and code separated by space)

`:year` is the 4-digit inventory year (example: 2022)

`:gpgReferenceNumber`: dotted number representing the part of the GPC we need data for; e.g. `I.1.1` for residential stationary energy 

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object. The output properties might change between sources with the same format. 

- `totals`:
  - `emissions`:
    - `co2`: CO2 mass reported in kg
    - `ch4`: CH4 mass reported in kg (if the value is available)
    - `n2o`: N2O mass reported in kg (if the value is available)

- `city_info`:
  - `activity`: 
    - `name`: the name of the activity that was used to calculate the emissions
    - `value`: the value of the activity 
    - `units`: the unit of the activity
    - `temporal_granularity`: original temporal resolution of the data 
  - `emission_factors`: 
    - `gas_name`: the name of the gas considered 
    - `value`: the emission factor used to convert the activity data into emissions data
    - `unit`: the unit of the emission factor

# Point source endpoints

## GET /api/v0/source/:source_name/city/:locode/:year/:gpcReferenceNumber

**Path Parameters**

`:source_name` is the name of the data provider or the data source name (example: CLIMATE_trace)

`:locode` is the city UNLOCODE (example: US NYC) (country and code separated by space)

`:year` is the 4-digit inventory year (example: 2022)

`:gpgReferenceNumber`: dotted number representing the part of the GPC we need data for; e.g. `1.1` for residential stationary energy, `2.3.1` 

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object. The output properties might change between sources with the same format. 

- `totals`:
  - `emissions`:
    - `co2`: CO2 mass reported in kg
    - `ch4`: CH4 mass reported in kg (if the value is available)
    - `n2o`: N2O mass reported in kg (if the value is available)

- `points`: an array of objects, with the following properties, if the sources are available. May be empty.
  - `point_info`: entity producing emissions.
    - `point_id`: internal identification assigned to the point in the database
    - `lat`: corresponding latitude coordinate in degrees
    - `lon`: corresponding longitude coordinate in degrees
  - `emissions`: 
    - `co2_mass`: CO2 mass reported in kg
    - `ch4_mass`: CH4 mass reported in kg
    - `n2o_mass`: N2O mass reported in kg
  - `activity`: 
    - `value`: activity value of the entity producing the emissions.
    - `units`: corresponds to the units of the activity value.
  - `emission_factor`: 
    - `gas_name`: the name of the gas considered 
    - `value`: emissions factor value of the emission factor.
    - `units`: corresponds to the units of the emission factor.

# Grid source endpoints

## GET /api/v0/source/:source_name/city/:locode/:year/:gpcReferenceNumber

**Path Parameters**

`:source_name` is the name of the data provider or the data source name (example: EDGAR)

`:locode` is the city UNLOCODE (example: US NYC) (country and code separated by space)

`:year` is the 4-digit inventory year (example: 2022)

`:gpgReferenceNumber`: dotted number representing the part of the GPC we need data for; e.g. `I.1.1` for residential stationary energy 

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object. The output properties might change between sources with the same format. 

- `totals`:
  - `emissions`:
    - `co2`: CO2 mass reported in kg
    - `ch4`: CH4 mass reported in kg (if the value is available)
    - `n2o`: N2O mass reported in kg (if the value is available)

- `grid`: an array of objects, with the following properties, if the sources are available. May be empty.
  - `grid_info`: location identified as the emissions producer.
    - `grid_id`: internal identification assigned to the grid in the database
    - `lat`: corresponding latitude coordinate in degrees
    - `lon`: corresponding longitude coordinate in degrees
  - `emissions`: 
    - `co2_mass`: CO2 mass reported in kg
    - `ch4_mass`: CH4 mass reported in kg
    - `n2o_mass`: N2O mass reported in kg

***

# City Boundaries

This section covers the CityBoundaries v0 API. 

The API responds with the city polygon in GeoJSON format with the following top-level information:

- success: a Boolean value. False if there was an error. Typically, true if HTTP status code is 2xx or 3xx.
- message: a string; when success is false, will give an explanation of the error.
- data: if success is true, this is the data.

## City Boundary endpoint

### GET /api/v0/cityboundary/city/:locode

**Path Parameters**

`:locode` is the city UNLOCODE (example: US NYC) (country and code separated by space)

**Response**

Standard output. Results are either an HTTP 404 error when the polygon is not available for that city OR a HTTP 200 with body is a JSON object, with the following properties:

- `city_geometry`: a POLYGON corresponding to the city borders
- `bbox_north`: northernmost latitude in the polygon
- `bbox_south`: southernmost latitude in the polygon
- `bbox_east`: easternmost longitude in the polygon
- `bbox_west`: westernmost longitude in the polygon
- `area`: big integer, area of the polygon in meters squared (m^2) -- small unit to prevent using floating point
    

### GET /api/v0/cityboundary/city/:locode/area

**Path Parameters**

`:locode` is the city UNLOCODE (example: US NYC) (country and code separated by space)

**Response**

Standard output. Results are either an HTTP 404 error when the polygon is not available for that city OR a HTTP 200 with body is a JSON object, with the following properties:

- `area`: big integer, area of the polygon in meters squared (m^2) -- small unit to prevent using floating point

### GET /api/v0/catalogue

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available

- `datasources`: 
    - `datasource_id`: unique UUID for the datasource
    - `name`: name of the datasource
    - `source_type`: ?
    - `url`: link to raw data
    - `description`: description of the datasource
    - `access_type`: "globalapi" or other
    - `geographical_location`: which regions datasource covers
    - `start_year`: start year datasource covers 
    - `end_year`: end year it covers
    - `latest_accounting_year`: last accounting year
    - `frequency_of_update`: how often datasource updated
    - `spatial_resolution`: spatial resolution of the data 
    - `language`: language
    - `accessibility`: ?
    - `data_quality`: "low "medium" or "high" (GPC quality)
    - `notes`: 
    - `units`: units used in the datasource 
    - `methodology_url`: link to methodology
    - `publisher_id`: name of the publisher
    - `retrieval_method`: "global_api" or other
    - `api_endpoint`: global API endpoint
    - `gpc_reference_number`: GPC reference number
    - `created_date`: when created
    - `modified_date`: last modified
    
### GET /api/v0/catalogue/last-update

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available

- `last_update`: last update of catalogue in unix time

***