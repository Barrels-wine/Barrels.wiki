## Cellar API

### Storage location format

Storage locations are exposed by the API using the following format:

```
{
    "id": "807777be-946c-11e8-9b31-0242ac120005", // string, location uuid
    "name": "first shelf", // string, required, unique
    "description": null, // string or null
    "capacity": 12, // integer or null
    "bottles": [bottle1, bottle2…] // See "Bottle format" for format of bottle1 and bottle2
}
```

### `storage_locations` - GET

Returns a list of storage locations.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format (see [Storage location Format](#storage-location-format) for location1 and location2 format):

```
{
    "results": [location1, location2…]
}
```

### `storage_locations/{id}` - GET

{id}: id of the location
Returns the storage location specified by id.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format: see [Storage location Format](#storage-location-format)

### `storage_locations` - POST

Create a new storage location from provided data, returns the newly created location.
Returns 201 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred.

Expected body format: see [Storage location Format](#storage-location-format)
Response format: see [Storage location Format](#storage-location-format)

### `storage_locations/{id}` - PUT

Update the storage location specified by {id} with provided data, returns the updated location.
Returns 200 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred, 404 if the location was not found.

Expected body format: see [Storage location Format](#storage-location-format)
Response format: see [Storage location Format](#storage-location-format)

#### `storage_locations/{id}` - DELETE

Delete the storage location specified by id.
Returns 204 if everything went well, 401 if no valid token was provided, 404 if the location was not found.

Expected body format: see [Storage location Format](#storage-location-format)
