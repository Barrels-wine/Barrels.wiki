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

## API reference

Below is the list of resources exposed by the api. All resources use JSON for both request and response.

All the API routes apart from `login` are secured and will return 401 error codes unless provided with a valid token. The token must be put in the Authorization header, like this `Authorization: Bearer <token>` where <token> is the JWT token provided by the API.

  - [Security](https://github.com/Barrels-wine/Barrels/wiki/Security)
  - [References](https://github.com/Barrels-wine/Barrels/wiki/References)
  - [Wines](https://github.com/Barrels-wine/Barrels/wiki/Wines)
  - [Cellar](https://github.com/Barrels-wine/Barrels/wiki/Cellar)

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
