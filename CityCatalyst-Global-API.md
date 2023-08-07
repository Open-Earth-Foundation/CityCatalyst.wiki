# ClimateTRACE

This document covers the ClimateTRACE v0 API. 
The API responds with emission data in JSON format with the following top-level information:

- success: a Boolean value. False if there was an error. Typically, true if HTTP status code is 2xx or 3xx.
- message: a string; when success is false, will give an explanation of the error.
- data: if success is true, this is the data.

The subsector and subcategory identifiers ONLY work for v7 of the GPC inventory. If we need other versions, we'll need to expand this API.

## City LOCODE endpoints

### GET /api/v0/climatetrace/city/:locode/:year/subsector/:subsector

**Path Parameters**

`:locode` is the city UNLOCODE (example: US_NYC) (country and code separated by underscore)

`:year` is the 4-digit inventory year (example: 2022)

`:subsector`  is the dotted-number identifier for the subsector, like `1.1`.

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object, with the following properties:

- `totals`:
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
- `details`: an array of objects, with the following properties, if the sources are available. May be empty.
  - `emissions`
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `ownership`: entity producing emissions.
    - `asset_name`: name of the entity or asset that produced the emissions; good for showing to humans.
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
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `emissions_factor`: 
    - `value`: emissions factor value of the emission factor.
    - `units`: corresponds to the units of the emission factor. Climate TRACE used [SI base units](https://www.nist.gov/pml/owm/metric-si/si-units) and standard abbreviations when is possible.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.

### GET /api/v0/climatetrace/city/:locode/:year/subcategory/:subcategory

**Path Parameters**

`:locode` is the city UNLOCODE (example: US-NYC)

`:year` is the inventory year (example: 2022)

`:subcategory` is the dotted-number identifier for the subcategory, like `1.1.1`.

Returns the total annual emissions for a city, in a specific year for the whole subsector or subcategory to be reported in the GPC format.

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object, with the following properties:

- `totals`:
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
- `details`: an array of objects, with the following properties, if the sources are available. May be empty.
  - `emissions`
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `ownership`: entity producing emissions.
    - `asset_name`: name of the entity or asset that produced the emissions; good for showing to humans.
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
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `emissions_factor`: 
    - `value`: emissions factor value of the emission factor.
    - `units`: corresponds to the units of the emission factor. Climate TRACE used [SI base units](https://www.nist.gov/pml/owm/metric-si/si-units) and standard abbreviations when is possible.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.

***

## City Polygon endpoints

### POST /api/v0/climatetrace/polygon/:year/subsector/:subsector

**Request Body**
```json
{
  "type": "Feature",
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
        [
          -73.983304,
          40.764365
        ],
        [
          -73.983304,
          40.80074
        ],
        [
          -73.958954,
          40.80074
        ],
        [
          -73.958954,
          40.764365
        ],
        [
          -73.983304,
          40.764365
        ]
      ]
    ]
  }
}
```

**Path Parameters**

`:polygon` is the city boundary representation (example: )

`:year` is the inventory year (example: 2022)

`:subsector` is the dotted-number identifier for the subsector, like `1.1`.

**Response**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object, with the following properties:

- `totals`:
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
- `details`: an array of objects, with the following properties, if the sources are available. May be empty.
  - `emissions`
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `ownership`: entity producing emissions.
    - `asset_name`: name of the entity or asset that produced the emissions; good for showing to humans.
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
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `emissions_factor`: 
    - `value`: emissions factor value of the emission factor.
    - `units`: corresponds to the units of the emission factor. Climate TRACE used [SI base units](https://www.nist.gov/pml/owm/metric-si/si-units) and standard abbreviations when is possible.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.

### POST /api/v0/climatetrace/polygon/:year/subcategory/:subcategory

**Request Body**
```json
{
  "type": "Feature",
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
        [
          -73.983304,
          40.764365
        ],
        [
          -73.983304,
          40.80074
        ],
        [
          -73.958954,
          40.80074
        ],
        [
          -73.958954,
          40.764365
        ],
        [
          -73.983304,
          40.764365
        ]
      ]
    ]
  }
}
```

**Inputs**

`:polygon` is the city boundary representation (example: )

`:year` is the inventory year (example: 2022)

`:subcategory` is the dotted-number identifier for the subcategory, like `1.1.1`.

Returns for a city, year and specific subsector or subcategory information relevant to the GHG emissions inventory for the city in the format required by the GPC protocol.

**Output**

Standard output. Results are either an HTTP 404 error when the data is not available for that city for that year and subsector or subcategory OR a HTTP 200 with body is a JSON object, with the following properties:

- `totals`:
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
- `details`: an array of objects, with the following properties, if the sources are available. May be empty.
  - `emissions`
    - `co2_mass`: CO2 mass reported in kg.
    - `co2_co2eq`: CO2 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `ch4_mass`: CH4 mass reported in kg.
    - `ch4_co2eq`: CH4 emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `n2o_mass`: N2O mass reported in kg.
    - `n2o_co2eq`: N2O emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_100y`: total emissions of the corresponding activity in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `co2eq_20y`: total emissions of the corresponding activity emissions in CO2-equivalents frame using IPCC Sixth Assessment Report (AR6) Global Warming Potentials.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `ownership`: entity producing emissions.
    - `asset_name`: name of the entity or asset that produced the emissions; good for showing to humans.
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
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
  - `emissions_factor`: 
    - `value`: emissions factor value of the emission factor.
    - `units`: corresponds to the units of the emission factor. Climate TRACE used [SI base units](https://www.nist.gov/pml/owm/metric-si/si-units) and standard abbreviations when is possible.
    - `gpc_quality`: GPC quality classification for activity data; 'low', 'medium' or 'high'.
