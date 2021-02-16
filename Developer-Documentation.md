### Create a new database migration

If the schema changes (i.e., add attributes or relationships to typeorm entities in `server/src/entity`) we need to create and apply typeorm data migrations.

In the server container:

1. `% yarn typeorm migration:generate -n NameOfTheChange`
2. `% yarn typeorm migration:run`

Commit the entity changes and generated migration together.
