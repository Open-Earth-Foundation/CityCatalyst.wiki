# General
* All endpoints return their response data in the `data` key of the JSON object if the query was successful. Otherwise there will be an `error` key.
* If possible no UUIDs in URL, but domain identifiers (e.g. UN locode)
* Enforce uniqueness on URL fields in DB
* Use API versioning but start with v0 during the initial development phase (while gathering all requirements)
* API will start to use SemVer with v1 (after PoC)
  * so removing routes or removing/ changing parameters or fields in return values requires incrementing the API version
* Errors are reported with HTTP codes 4xx or 5xx. The details of the error will be returned as a JSON object with the property `type`, which is a mnemonic string like `input_error` or `account_already_exists`. The UI is responsible for translating these messages for the user's language.
* Authentication uses OAuth 2.0 with JWT tokens.

# Swagger

Swagger docs for [dev](https://citycatalyst.openearth.dev/docs/) and [prod](https://citycatalyst.io/docs/) servers.

# OAuth 2.0

You can read more about how OAuth works here: https://oauth.com/

OAuth requires the following parameters to work correctly.

- Client ID: Clients are configured in the OAuth 2.0 Clients Admin Panel.
- Authorization URL: https://citycatalyst.openearth.dev/authorize/
- Access token URL: https://citycatalyst.openearth.dev/api/v0/token/
- PKCE: Required!

Good OAuth 2.0 libraries for browser apps:

- [oauth4webapi](https://github.com/panva/oauth4webapi)
- [oidc-client-ts](https://github.com/authts/oidc-client-ts)

# City
## POST /api/v0/city
Add a new city

```json
{
	"name": "Berlin",
	"locode": "DE_BER"
}
```

## GET /api/v0/city/:city
Returns the known info about the city and the list of inventories (for different years)

## GET /api/v0/city/:city/boundary
Returns the city boundary polygon as a GeoJSON shape

## PATCH /api/v0/city/:city
Update city information

```json
{
	"name": "Berlin",
	"locode": "DE_BER"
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

## GET /api/v0/city/:city/inventory/:year?format=xls
Returns the inventory for the specified city and year in CIRIS XLS format, with Content-Disposition = download  
Example route: `/api/v0/city/DE BER/inventory/2023?format=xls`

## GET /api/v0/city/:city/inventory/:year?format=csv
Returns the inventory for the specified city and year in csv format
Example route: `/api/v0/city/DE BER/inventory/2023?format=csv`

## GET /api/v0/city/:city/inventory/:year?format=json
Returns the inventory for the specified city and year in json format (also the default if no format is specified)
Example route: `/api/v0/city/DE BER/inventory/2023`

## PATCH /api/v0/city/:city/inventory/:year
Update the inventory for the specified city and year

## DELETE /api/v0/city/:city/inventory/:year
Delete the inventory for the specified city and year

## GET /api/v0/city/:city/inventory/:year/progress
Returns the completion progress of the inventory for the specified city and year  
Response:  
```json
{
	"totalProgress": {"total": 9, "thirdParty": 2, "uploaded": 1},
	"sectorProgress": [{
		"sector": {"sectorName": "Sector 1", ...},
		"total": 3,
		"thirdParty": 1,
		"uploaded": 1,
		"subSectors": [{"subsectorName": "Subsector 1", "completed": true, ...}, ...]
	}, ...]
}
```

## POST /api/v0/inventory/:id/submit/cdp

Submit the inventory to the CDP API.

Response:

```json
{
  "success": true
}
```

Body:
```json
{
	"sector_name": "Cement Production",
	"city": "DE_BER",
	"year": 2023
}
```

# Sector


## GET /api/v0/city/:city/inventory/:year/sector/:sector
Returns the given sector's data.
`:sector` is specified as an UUID

## PATCH /api/v0/city/:city/inventory/:year/sector/:sector
Update a given sector.
`:sector` is specified as an UUID

```json
{
	"sector_name": "Cement Production"
}
```

`city` and `year` cannot be changed after creating a sector. Delete the previous one and create a new one instead. This is because all of the related data would be moved to a different inventory.

## DELETE /api/v0/city/:city/inventory/:year/sector/:sector
Deletes a given sector.
`:sector` is specified as an UUID

# SubSector

## POST /api/v0/city/:city/inventory/:year/sector/:sector/subsector
Create a new subsector inside of a given sector
`:sector` is specified as an UUID

```json
{
	"name": "Municipal Cleaning"
}
```

## GET /api/v0/city/:city/inventory/:year/sector/:sector/subsector/:subsector
`:subsector` is specified as an UUID

## PATCH /api/v0/city/:city/inventory/:year/sector/:sector/subsector/:subsector
`:subsector` is specified as an UUID

```json
{
	"name": "Local Cleaning"
}
```

## DELETE /api/v0/city/:city/inventory/:year/sector/:sector/subsector/:subsector
`:subsector` is specified as an UUID

# SubCategory

## POST /api/v0/city/:city/inventory/:year/sector/:sector/subsector/:subsector/subcategory
Create a new subcategory inside of a subsector
`:subsector` is specified as an UUID

```json
{
	"name": "Category"
}
```

## GET /api/v0/city/:city/inventory/:year/sector/:sector/subsector/:subsector/subcategory/:subcategory
Returns the specified subcategory
`:subcategory` is specified as an UUID

## PATCH /api/v0/city/:city/inventory/:year/sector/:sector/subsector/:subsector/subcategory/:subcategory
Updates the given subcategory
`:subcategory` is specified as an UUID

```json
{
	"name": "Different Category"
}
```

## DELETE /api/v0/city/:city/inventory/:year/sector/:sector/subsector/:subsector/subcategory/:subcategory
Deletes the given subcategory
`:subcategory` is specified as an UUID

# Inventory Value
Stores information about the methodology used and activity values that exist within a subsector
## GET /api/v0/inventory/:inventory/value/subsector/[subsector]

List all inventory values in a given subsector.

Returns: 
```ts
{
  data: InventoryValue[]
}

```



# ActivityValue
Records emissions activities for a specific inventory (city and year) with different GasValue entries

## GET /api/v0/inventory/:inventory/activity-value?subCategoryIds=SUB_CATEGORY_ID1,SUB_CATEGORY_ID2&methodologyId=METHODOLOGY_ID

List all activity values in the given inventory, sub categories and optionally filtered for only a given methodology.

Params:
- subCategoryIds: comma-separated list of UUIDv4s of the `SubCategory`s we should look in
- methodologyId: optional UUIDv4 to filter the ActivityValues by

Returns:
```ts
{
  data: ActivityValueWith {
    inventoryValue, dataSource, gasValues (with emissionsFactor and it's dataSources)
  }
}
```

## POST /api/v0/inventory/:inventory/activity-value

Create a new activity value entry

Request body:
```ts
{
  activityData?: object;
  inventoryValueId?: string;
  datasourceId?: string;
  metadata?: object;
  created?: Date;
  lastUpdated?: Date;

  // other entities from the form that need to be created
  gasValues: GasValue[],
  dataSource: DataSource,
  emissionsFactor: EmissionsFactor
}
```

Response:
`{ success: bool, data: ActivityValue }`

## PATCH /api/v0/inventory/:inventory/activity-value/:activity-value

Create a new activity value entry

Required path params:
- inventory: inventoryId
- activity-value: activityValueId

Request body:
```ts
{
  id: string;
  activityData?: object;
  inventoryValueId?: string;
  datasourceId?: string;
  metadata?: object;
  created?: Date;
  lastUpdated?: Date;

  // other entities from the form that need to be updated or created
  gasValues: GasValue[],
  dataSource: DataSource,
  emissionsFactor: EmissionsFactor
}
```

Response:  
`{ success: bool }`

## GET /api/v0/inventory/:inventory/activity-value/:activity-value

Returns all available data for a given activity value.

Required path params:
- inventory: inventoryId
- activity-value: activityValueId

Response:
```ts
{
  data: ActivityValue & {
    inventoryValue: InventoryValue,
    dataSource: DataSource,
    gasValues: Array<GasValue & { emissionsFactor: EmissionsFactor & {dataSources: DataSource[]}}>,
  }
}
```

## DELETE /api/v0/inventory/:inventory/activity-value/:activity-value
Deletes a specific activity value from the given inventory (destructive).

Required path params:
- inventory: inventoryId
- activity-value: activityValueId

Response:
`{ success: bool, data: result }`

# User

Basic tools for managing user accounts.

Login and logout are provided by [NextAuth](https://next-auth.js.org/getting-started/rest-api).

## POST /api/v0/auth/register

For registering a user for the service. We require email confirmation, so this endpoint doesn't return a token; see `verify` below.  Unauthenticated.

### Input

A JSON object with the following properties.

Note that there's not a `confirmation` duplicate password property; that should be handled in the UI.

* `email`: the email address for the user account
* `password`: the password for the user account

### Output

An empty JSON object. Note that registration is not complete until the verification endpoint is hit; see below.

### Errors

Some important error codes:

* `account_exists`: there's already an account with this email address
* `insufficient_password`: the password doesn't meet criteria for passwords (TBD)

### Errors

Some important error codes:

* `invalid_code`: the code is expired or never existed

## POST /api/v0/auth/forgot

Re-send verification email for a forgotten password.  
The email contains a link with a JWT token (passed as a GET query parameter `?token=`).  
The UI needs to use the `password` endpoint to reset the password to verify the token (below).

### Input

JSON object with these properties:

* `email`: email address for password reset

### Output

Empty JSON object

### Errors

None in particular.

## POST /api/v0/auth/password

Unauthenticated. Change the password for a user using a reset token (obtained from link in reset email).

### Input

* `newPassword`: the new password to use
* `resetToken`: the JWT token from the URL in the email (passed as a GET query parameter `?token=`)

### Output

An empty JSON object.

### Errors

* `insufficient_password`: the password doesn't meet criteria for passwords (TBD)

## GET /api/v0/auth/me

Get the information about the authenticated user. Must be authenticated.

### Output

A JSON object with these properties:

* `id`: internal ID of the user. This can't change.
* `email`: email address of the user

## PATCH /api/v0/user

Update the information for the current user account.  
Request body:  
```json
{
  "defaultCityLocode": "DE_BER",
  "defaultInventoryYear": 2023
}
```

## GET /api/v0/user

Get the information attached to the current user account.  
Response:  
```json
{
  "userId": "6ce14f74-8e8a-46fe-a740-f080d7fb1d79",
  "name": "Test User",
  "defaultCityLocode": "DE_BER",
  "defaultInventoryYear": 2023
}
```

## PATCH /api/v0/auth/me

Update information about a user. Note that email address changes will require verification.

### Input

A JSON object with one or more of these properties:

* `email`: new email address

### Output

A JSON object with the full representation of the updated user.

* `id`: internal ID of the user. This can't change.
* `email`: email address of the user

## GET /api/v0/user/me/settings

Get the user's current settings

## PATCH /api/v0/user/me/settings

Update the settings

## GET /api/v0/user/me/settings/{name}

Get a specific setting.

## PUT /api/v0/user/me/settings/{name}

Put a specific setting.

# DataSource
## GET /api/v0/datasource/:inventoryId/:sectorId
Returns a list of the data sources that apply for the given inventory and sector (both specified by UUID).  
Return type: `DataSource[]`

## GET /api/v0/datasource/:inventoryId
Returns a list of all data sources for all sectors of the given inventory (specified by UUID).  
Return type: `DataSource[]`

## POST /api/v0/datasource/:inventoryId
Apply a list of data sources (represented by their UUIDs) to the given inventory (UUID).  
Body: `UUID[]` representing the data sources that should be applied  
Return type: `{ successful: UUID[], failed: UUID[] }`

# Emissions Factors

## POST /api/v0/emissions-factors

Query the list of available emissions factors (doesn't return any inventory-specific factors).

### Input

Request body:  
```json
{
  "inventoryId"?: string,
  "referenceNumber"?: string,
  "regionLocode"?: string,
  "metadata"?: Record<string, any>
}
```


### Output

Array of EmissionsFactor objects.  
Example:
```json
[
  {
    "id": "52b1d5d9-ce74-49d8-8c7c-699b8bef6b33",
    "gpcReferenceNumber": "I.1.1",
    "emissionsPerActivity": 14.92,
    "gas": "CO2",
    "units": "g/MJ Natural Gas",
    "region": "US",
    "reference": "Data provided by Japan Natural Gas Association and The Federation of Electric Power Companies"
  },
  ...
]
```

# Admin
## POST /api/v0/auth/role
Only callable by accounts with the `admin` role.  

### Input
```json
{
  "email": "user@example.com",
  "role": "admin"
}
```
You can pass `"user"` as the role if you want to remove admin privileges from an account.

### Output
Error 403 Forbidden if currently logged in user is not an admin.  
Error 404 Not Found if requested user doesn't exist.  
Error 400 Bad Request if requested user already has the requested role.

Returns `{ "success": true }` when successful.