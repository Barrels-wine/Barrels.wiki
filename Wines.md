# Wines

## Wine format

Wines are exposed by the API using the following format:

```
{
    "id: "807777be-946c-11e8-9b31-0242ac120005", // string, wine uuid
    "created_at": "2018-08-03T16:43:48+02:00", // string, creation date in ISO-8601 compatible format
    "name": "Vin jaune", // string
    "designation": "Côtes du jura", // string
    "varietals": ["Chardonnay"], // array of strings
    "color": "white", // string, one of red, rose or white
    "vintage": 2000, // integer,
    "country": "FR", // string,  ISO 3166-2 country code
    "region": "Jura", // string or null
    "winemaker": "Domaine Boilley", // string or null
    "rating": 3, // integer or null, between 1 and 5
    "comment": null, // string or null
    "foodPairing": null, // string or null
    "reference": null, // string or null
    "classificationLevel": "Grand cru", // string or null
    "drinkFrom": 2009, // integer or null
    "drinkTo": 2014, // integer or null
    "climaxFrom": 2013, // integer or null
    "climaxTo": 2014, // integer or null
    "alcoholDegree": 13.2, // float or null
    "temperature": 11, // integer or null
    "batch": "Chardonnay", // string or null,
    "category": wine, // one of wine, champagne, sweet, spirit
    "bottles": [bottle1, bottle2…] // See "Bottle format" for format of bottle1 and bottle2
}
```

## Bottle format

Bottles are exposed by the API using the following format:

```
{
    "id": "807777be-946c-11e8-9b31-0242ac120005", // string, bottle uuid
    "created_at": "2018-08-03T16:43:48+02:00", // string, creation date in ISO-8601 compatible format
    "wine": wine, // See "Wine format"
    "acquisitionPrice": 1400, // integer or null, price in cents
    "estimationPrice": 1200, // integer or null, price in cents
    "volume": "75 cl", // string or null
    "storageLocation": null, // storage location format or null
}
```

For storage location format, see [Storage Location Format](Cellar#storage-location-format)

## `wines` - GET

Returns a list of wines.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format (see [Wine Format](#wine-format) for wine1 and wine2 format):

```
{
    "results": [wine1, wine2…]
}
```

## `wines/{id}` - GET

{id}: id of the wine
Returns the wine specified by id.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format: see [Wine Format](#wine-format)

## `wines` - POST

Create a new wine from provided data, returns the newly created wine.
Returns 201 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred.

Expected body format: see [Wine Format](#wine-format)
Response format: see [Wine Format](#wine-format)

## `wines/{id}` - PUT

Update the wine specified by {id} with provided data, returns the updated wine.
Returns 200 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred, 404 if the wine was not found.

Expected body format: see [Wine Format](#wine-format)
Response format: see [Wine Format](#wine-format)

## `wines/{id}` - DELETE

Delete the wine specified by {id}.
Returns 204 if everything went well, 401 if no valid token was provided, 404 if the wine was not found.

## `bottles/count` - GET

Returns the total number of bottles.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format:

```
{
    "count": 1537
}
```

## `bottles` - POST

Create a new bottle from provided data, returns the bottle's wine.
Returns 201 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred.

Expected body format: see [Bottle Format](#bottle-format)
Response format: see [Wine Format](#wine-format)

## `bottles/{id}` - PUT

Update the bottle specified by {id} with provided data, returns the updated bottle's wine.
Returns 200 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred, 404 if the bottle was not found.

Expected body format: see [Bottle Format](#bottle-format)
Response format: see [Wine Format](#wine-format)

## `bottles/{id}` - DELETE

Delete the bottle specified by {id}, returns the updated bottle's wine.
Returns 204 if everything went well, 401 if no valid token was provided, 404 if the bottle was not found.

Response format: see [Wine Format](#wine-format)
