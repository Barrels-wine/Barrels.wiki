# Barrels API

## Getting started

### Requirements

pip

### Installation

This project uses docker to run.

If running the project for the first time you will need to modify your `/etc/hosts` file to include the following line :

```
127.0.0.1 api.barrels.test
```

You can now install python requirements: `pip install -r --upgraded requirements.txt`.

Then just run `fab start`.

The project is available at `http://api.barrels.test`. You can use an api client (eg. Postman) to play with it.

## API

Below is the list of resources exposed by the api. All resources use JSON for both request and response.

All the API routes apart from `login` are secured and will return 401 error codes unless provided with a valid token. The token must be put in the Authorization header, like this `Authorization: Bearer <token>` where <token> is the JWT token provided by the API.

### Security

#### `login` - POST

Allow user to send their credentials and get an authentication token.
Returns 200 if everything went well, 401 otherwise.

Expected body format:

```
{
    "username": "username",
    "password": "password",
}
```

Response format:

```
{
    "email": "user@email.com",
    "username": "username",
    "token": "token",
}
```

The token is a JWT token and can be decoded and contains the following claims:

- iat: issue timestamp (in seconds)
- exp: expiration timestamp (in seconds)
- email: user email
- username: username
- id: user id

It is signed using SHA256.

### References

#### `references` - GET

Returns a list of references used through the entire project (both client and API).
Returns 200 if everything went well, 401 if no valid token is provided.

Response format:

```
{
    "frenchRegions": ["Alsace", "Beaujolais"…], // List of french regions
    "designations": { // List of wine designations, grouped by countries and regions
        "FR": {
            "Bourgogne": ["Bourgogne aligoté"…],
            "Alsace": ["Gewurtraminer"…],
        }
    },
    "varietals": ["Abondant", "Abouriou", "Albarino"…] // List of all varietals
}
```

### Wines

#### Wine format

Wines are exposed by the API withe the following format:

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

#### Bottle format

Bottles are exposed by the API withe the following format:

```
{
    "id": "807777be-946c-11e8-9b31-0242ac120005", // string, bottle uuid
    "created_at": "2018-08-03T16:43:48+02:00", // string, creation date in ISO-8601 compatible format
    "wine": wine, // See "Wine format"
    "acquisitionPrice": 1400, // integer or null, price in cents
    "estimationPrice": 1200, // integer or null, price in cents
    "volume": "75 cl", // string or null
    "storageLocation": null, // storage location (see "Storage location format") or null
}
```

#### `wines` - GET

Returns a list of wines.
Returns 200 if everything went well, 401 if no valid token is provided.

Response format:

```
{
    "results": [wine1, wine2…] // see "Wine Format" for wine1 and wine2 format
}
```

#### `wines/{id}` - GET

{id}: id of the wine
Returns the wine specified by id.
Returns 200 if everything went well, 401 if no valid token is provided.

Response format: see "Wine format"

#### `wines` - POST

Create a new wine from provided data, returns the newly created wine.
Returns 201 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred.

Expected body format: see "Wine format"
Response format: see "Wine format"

#### `bottles/count` - GET

Returns the total number of bottles.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format:

```
{
    "count": 1537
}
```

#### `bottles` - POST

Create a new bottle from provided data, returns the bottle's wine.
Returns 201 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred.

Expected body format: see "Bottle format"
Query parameters: nb: number of bottles to create
Response format: see "Wine format"

### Cellar

#### Storage location format

Storage locations are exposed by the API in the following format:

```
{
    "id": "807777be-946c-11e8-9b31-0242ac120005", // string, location uuid
    "name": "first shelf", // string, required, unique
    "description": null, // string or null
    "capacity": 12, // integer or null
    "bottles": [bottle1, bottle2…] // See "Bottle format" for format of bottle1 and bottle2
}
```

#### `storage_locations` - GET

Returns a list of storage locations.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format:

```
{
    "results": [location1, location2…] // see "Storage location Format" for location1 and location2 format
}
```

#### `storage_locations/{id}` - GET

{id}: id of the location
Returns the storage location specified by id.
Returns 200 if everything went well, 401 if no valid token was provided.

Response format: see "Storage location format"

#### `storage_locations` - POST

Create a new storage location from provided data, returns the newly created location.
Returns 201 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred.

Expected body format: see "Storage location format"
Response format: see "Storage location format"

#### `storage_locations/{id}` - PUT

Update the storage location specified by id with provided data, returns the updated location.
Returns 200 if everything went well, 401 if no valid token was provided, 400 if a validation error occurred, 404 if the location was not found.

Expected body format: see "Storage location format"
Response format: see "Storage location format"

#### `storage_locations/{id}` - DELETE

Delete the storage location specified by id.
Returns 204 if everything went well, 401 if no valid token was provided, 404 if the location was not found.

Expected body format: see "Storage location format"

## Cellar import

A Fabric command is available to import an existing cellar from a csv file in the database. By default, the csv file must be placed in `<projectDir>/import_data` and named `data.csv`. It is possible to change this path in the command options.

### Mapping

In order to import a cellar, you need to specify which headers relates to which entity field. This is done in a mapping file, in yaml format. One exemple of mapping file is provided in `import_data/mapping.yml`. This also means that your csv file must include headers on the first row.

### Usage

The command is used like this `fab import_csv:<purge>,<path>,<mapping>` where `<purge>`, `<path>` and `<mapping>` are arguments values. All arguments are optional.

- `purge` (default: true) If true, truncate the `wine` and `bottle` tables before importing.
- `path` (default: false) Path to use for the import file (relative to project root dir). If false or unspecified, the importer will use `import_data/data.csv`.
- `mapping` (default: false) Path to use for the mapping file (relative to project root dir). If false or unspecified, the importer will use `import_data/mapping.yml`.

## Database migrations

The project uses doctrine migrations along with a few useful Fabric commands to keep the database schema up-to-date:

- `fab diff_migration` to generate a new migration file based on your changes
- `fab migrate` to apply each new migration

After modifying an entity, you will need to run `fab diff_migration`, then edit the generated file to give it a meaningful name. The convention used in the projet is VersionxxxxWhatItDoes where xxxx is the migration number, to increment depending on previous migration files.

## Commands

Several fabric commands are available :

  - `fab cache_clear`:     Clear cache of the application
  - `fab clean`:           Clean the infrastructure, remove all data
  - `fab clean_start`:     Start everything from fresh
  - `fab create_db`:       (Re)Create an empty database
  - `fab cs_fix`:          Fix coding standards in code
  - `fab diff_migration`:  Generate a migration by comparing the current database to the mapping information
  - `fab import_csv`:      Import data from csv file, use option purge to truncate the wine and bottle tables before. You can specify the csv file path (in csv format) and the mapping file path (in yaml format)
  - `fab init_db`:         Drop and recreate database with updated schema then load fixtures if specified so
  - `fab install`:         Install application (composer, assets)
  - `fab logs`:            Show logs for all container
  - `fab migrate`:         Apply available database migrations
  - `fab populate_db`:     Import fixtures into database
  - `fab reboot`:          Reboot the infrastructure
  - `fab restart_service`: Restart a single service
  - `fab ssh`:             Ssh into the application container
  - `fab start`:           Ensure everything is started and installed
  - `fab stop`:            Stop the infrastructure
  - `fab up`:              Ensure infrastructure is synced and running
  - `fab update_db`:       Update database to match schema
