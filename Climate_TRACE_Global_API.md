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
    - `id`: ID for the asset object; good for feeding to this or other API endpoints.
    - `name`: name of the asset object; good for showing to humans.
- `ownership`:
    - `name`: 
    - `data_source`: name for the data source from where Climate TRACE compiled the ownership information.
    - `URL`: URL to retrieve the data source or learn more about it.
    - `location`: 
- `capacity`
    - `value`:
    - `units`:
    - `factor`:
- `activity`
    - `value`:
    - `units`:
    - `source`:
    - `gpc_quality`:
- `emissions_factor`:
    - `value`:
    - `units`:
    - `source`
    - `gpc_quality`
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

