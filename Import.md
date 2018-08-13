# Cellar import

A Fabric command is available to import an existing cellar from a csv file in the database. By default, the csv file must be placed in `<projectDir>/import_data` and named `data.csv`. It is possible to change this path in the command options.

## Mapping

In order to import a cellar, you need to specify which headers relates to which entity field. This is done in a mapping file, in yaml format. One exemple of mapping file is provided in `import_data/mapping.yml`. This also means that your csv file must include headers on the first row.

## Usage

The command is used like this `fab import_csv:<purge>,<path>,<mapping>` where `<purge>`, `<path>` and `<mapping>` are arguments values. All arguments are optional.

- `purge` (default: true) If true, truncate the `wine` and `bottle` tables before importing.
- `path` (default: false) Path to use for the import file (relative to project root dir). If false or unspecified, the importer will use `import_data/data.csv`.
- `mapping` (default: false) Path to use for the mapping file (relative to project root dir). If false or unspecified, the importer will use `import_data/mapping.yml`.
