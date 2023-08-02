# Climate TRACE API
This document covers the Climate TRACE v0 API.

# Overview

## Version

## Status codes

## Default result structure

# Glosary

# Endpoints

## City Emissions endpoints

## City code 

### GET /api/climatetrace/v0/city/:locode/year/:year/subsector/:subsector

**Inputs**

`:locode` is the city UNLOCODE (example: US-NYC)

`:year` is the inventory year (example: 2022)

`:subsectorid` is the GPC reference number (example: 1.4 would be for Energy industries)

### GET /api/climatetrace/v0/city/:locode/year/:year/subcategory/:subcategoryid

**Inputs**

`:locode` is the city UNLOCODE (example: US-NYC)

`:year` is the inventory year (example: 2022)

`:subcategoryid` is the GPC reference number (example: 1.4.1 would be for Emissions from energy used in power plant auxiliary operations within the city boundary in the Energy industries subsector)


Returns ...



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
- `capacity`: capacity of the entity producing emissions.
    - `value`: value of the capacity
    - `units`: corresponds to the units of the capacity value
    - `factor`: corresponds to the ratio of the actual asset output (activity) by the asset capacity.
- `activity`: 
    - `value`: 
    - `units`:
    - `gpc_quality`: GPC quality classification for activity data; 'Low', 'Medium' or 'High'.
- `emissions_factor`:
    - `value`:
    - `units`:
    - `source`
    - `gpc_quality`: GPC quality classification for activity data; 'Low', 'Medium' or 'High'.
- `Emissions:`
    - `co2_mass`
    - `co2_co2eq`
    - `ch4_mass`
    - `ch4_co2eq`
    - `no2_mass`
    - `no2_co2eq`
    - `co2eq_100y`
    - `co2eq_20y`

## City polygon 

### POST /api/climatetrace/v0/polygon/{year}/subsector/{subsectorid}


Returns ...

**Output**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object that  includes geoJSON shape, with the following properties:

