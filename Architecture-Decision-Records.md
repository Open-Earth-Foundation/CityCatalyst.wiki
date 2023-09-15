# Make `locode` the primary key of `City`

## Status
Accepted

## Context
Inventories were hard to query for since you need to first search for a city with this locode and then find an inventory entry with the respective city UUID.

## Decision
Since `locode` is already set as unique, the change would be to use it as a primary key and remove the `cityId` UUID field.

## Consequences
Some smaller cities don't have a UN locode assigned. For these we will define a separate namespace and use textual IDs inside of that to represent them. The same will be done for smaller areas inside of a city (e.g. districts) that need to have their own inventory.

# Make (city, year) a unique identifier for an inventory

## Status
Accepted

## Context
Currently there can be multiple inventories for the same year and city. While this can happen in edge cases, it makes the API URLs harder to work with since an inventory can not be uniquely identified using its assigned city and year (necessitating the use of the inventory UUID in the URL).

## Decision
Add the unique constraint for (cityId, year) - or rather (cityLocode, year) - to identify inventories.

## Consequences
It will not be possible to add multiple inventories for a given city and year. Should this be necessary in the future, the database scheme and API URLs need to be adjusted, which requires a new API version to maintain compatibility.

# Use Nominatim and OpenClimate to convert lat/lon pair to UN/LOCODE

## Status

accepted

## Context

ClimateTRACE data for point sources, like manufacturing sites, has lat/lon values for the data.

We need to connect this data to a city with an UN/LOCODE, which is the default identifier we use.

Nominatim can connect a lat/lon to a city name and ISO 3166-2 region code, but doesn't provide LOCODE values.

Wikidata can look up a name and ISO 3166-2 code, but only has about 8000 LOCODEs.

The UN/LOCODE database provides lat/lons for the centres of the urban areas. However, testing with a few values found that connecting to the nearest centre didn't work for the polygon the point actually was in. It might be far from the centre of its proper polygon, especially in big urban areas.

## Decision

We'll use Nominatim's REST API to get the city name in English and ISO 3166-2 code.

We'll use OpenClimate search to get matches for the city name in English, and then get the result that is in the ISO 3166-2 region.

In the future, we'll get polygons for all locodes, and do an exact lookup of the enclosing polygon for a point.

## Consequences

We get poor hit rate for the (lat,lon) -> locode lookup, so many of the point sources don't have a matching city.

We get reasonable correctness on the lookup; the lookup is usually correct.

# Associate DataSource with SubSectorValue and SubCategoryValue

## Status

Accepted

## Context

We need a way to differentiate which data source was used to calculate the values for a specific SubSectorValue or SubCategoryValue (both for the UI and for the generated report).

## Decision

We will add a foreign key for DataSource to SubSectorValue and SubCategoryValue. If the user manually entered the data or uploaded it, this will also be denoted by an association to a DataSource (which can include more information about where the data came from). Third party and user data sources can be distinguished by the `retrieval_method` field in DataSource.

## Consequences

This allows us to show the progress of third party and user uploaded data on the dashboard and to generate accurate sources for the report.

-------------

# Template

## Status

What is the status, such as proposed, accepted, rejected, deprecated, superseded, etc.?

## Context

What is the issue that we're seeing that is motivating this decision or change?

## Decision

What is the change that we're proposing and/or doing?

## Consequences

What becomes easier or more difficult to do because of this change?