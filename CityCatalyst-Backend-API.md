# General
* No UUIDs in URL, but domain identifiers (e.g. UN locode)
* Enforce uniqueness on URL fields in DB
* Use API versioning but start with v0 during the initial development phase (while gathering all requirements)
* API will start to use SemVer with v1 (after PoC)
  * so removing routes or removing/ changing parameters or fields in return values requires incrementing the API version

# City
## POST /api/v0/city
Add a new city

## GET /api/v0/city/:city
Returns the known info about the city and the list of inventories (for different years)

## PATCH /api/v0/city/:city
Update city information

## DELETE /api/v0/city/:city
Delete a city and all of its referenced information (including inventories)

# Inventory
## POST /api/v0/city/:city/inventory
Create a new inventory entry
City is specified as UN locode

## GET /api/v0/city/:city/inventory/:year
Returns the inventory for the specified city and year
City is specified as UN locode
Year is YYYY, e.g. 2023

## PATCH /api/v0/city/:city/inventory/:year

## DELETE /api/v0/city/:city/inventory/:year

# Sector

## POST /api/v0/city/:city/inventory/:year/sector
## GET /api/v0/city/:city/inventory/:year/sector/:sector
## PATCH /api/v0/city/:city/inventory/:year/sector/:sector
## DELETE /api/v0/city/:city/inventory/:year/sector/:sector

# SubSector

## POST /api/v0/city/:city/inventory/:year/sector/:sector
## GET /api/v0/city/:city/inventory/:year/sector/:sector/:subsector
## PATCH /api/v0/city/:city/inventory/:year/sector/:sector/:subsector
## DELETE /api/v0/city/:city/inventory/:year/sector/:sector/:subsector

# SubCategory

## POST /api/v0/city/:city/inventory/:year/subcategory
## GET /api/v0/city/:city/inventory/:year/subcategory/:subcategory
## PATCH /api/v0/city/:city/inventory/:year/subcategory/:subcategory
## DELETE /api/v0/city/:city/inventory/:year/subcategory/:subcategory
