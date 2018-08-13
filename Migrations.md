# Database migrations

The project uses doctrine migrations along with a few useful Fabric commands to keep the database schema up-to-date:

- `fab diff_migration` to generate a new migration file based on your changes
- `fab migrate` to apply each new migration

After modifying an entity, you will need to run `fab diff_migration`, then edit the generated file to give it a meaningful name. The convention used in the projet is VersionxxxxWhatItDoes where xxxx is the migration number, to increment depending on previous migration files.
