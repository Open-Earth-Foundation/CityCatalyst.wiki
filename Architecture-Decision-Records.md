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