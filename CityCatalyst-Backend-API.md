# General
* If possible no UUIDs in URL, but domain identifiers (e.g. UN locode)
* Enforce uniqueness on URL fields in DB
* Use API versioning but start with v0 during the initial development phase (while gathering all requirements)
* API will start to use SemVer with v1 (after PoC)
  * so removing routes or removing/ changing parameters or fields in return values requires incrementing the API version

# City
## POST /api/v0/city
Add a new city

```json
{
	"name": "Berlin",
	"locode": "DE BER"
}
```

## GET /api/v0/city/:city
Returns the known info about the city and the list of inventories (for different years)

## PATCH /api/v0/city/:city
Update city information

```json
{
	"name": "Berlin",
	"locode": "DE BER"
}
```

## DELETE /api/v0/city/:city
Delete a city and all of its referenced information (including inventories)

# Inventory
`:city` is specified as UN locode, spaces are replaced with underscores (e.g. `DE_BER`)
`:year` is YYYY (e.g. 2023)

## POST /api/v0/city/:city/inventory
Create a new inventory entry

## GET /api/v0/city/:city/inventory/:year
Returns the inventory for the specified city and year
Example route: `/api/v0/city/DE_BER/inventory/2023`

## PATCH /api/v0/city/:city/inventory/:year
Update the inventory for the specified city and year

## DELETE /api/v0/city/:city/inventory/:year
Delete the inventory for the specified city and year

# Sector

## POST /api/v0/sector
Create a sector in the inventory for the specified city and year

Body:
```json
{
	"sector_name": "Cement Production",
	"city": "DE_BER",
	"year": 2023
}
```

## GET /api/v0/sector/:sector
Returns the given sector's data.
`:sector` is specified as an UUID

## PATCH /api/v0/sector/:sector
Update a given sector.
`:sector` is specified as an UUID

```json
{
	"sector_name": "Cement Production"
}
```

`city` and `year` cannot be changed after creating a sector. Delete the previous one and create a new one instead. This is because all of the related data would be moved to a different inventory.

## DELETE /api/v0/sector/:sector
Deletes a given sector.
`:sector` is specified as an UUID

# SubSector

## POST /api/v0/sector/:sector
Create a new subsector inside of a given sector
`:sector` is specified as an UUID

```json
{
	"name": "Municipal Cleaning"
}
```

## GET /api/v0/subsector/:subsector
`:subsector` is specified as an UUID

## PATCH /api/v0/subsector/:subsector
`:subsector` is specified as an UUID

```json
{
	"name": "Local Cleaning"
}
```

## DELETE /api/v0/subsector/:subsector
`:subsector` is specified as an UUID

# SubCategory

## POST /api/v0/city/subsector/:subsector
Create a new subcategory inside of a subsector
`:subsector` is specified as an UUID

```json
{
	"name": "Category"
}
```

## GET /api/v0/subcategory/:subcategory
Returns the specified subcategory
`:subcategory` is specified as an UUID

## PATCH /api/v0/subcategory/:subcategory
Updates the given subcategory
`:subcategory` is specified as an UUID

```json
{
	"name": "Different Category"
}
```

## DELETE /api/v0/subcategory/:subcategory
Deletes the given subcategory
`:subcategory` is specified as an UUID
