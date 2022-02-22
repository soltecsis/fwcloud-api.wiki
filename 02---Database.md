In the early days, we connect and send queries to the database using directly the `mysql` driver and send queries using raw queries.
Later on, we changed to use `TypeORM` as we missed some of features that a ORM can provide us:

- Build more maintenable and readable queries throught a `query builder` pattern.
- Get metadata and schema information at runtime (used for `snapshots`).
- In order to improve our update workflow and provide backup features we required a database `migration` solution.

Because all of that, we decided to use `TypeORM`.

Instead to keep two different flows to comunicate with our database (the legacy way and the ORM-way), we decided to create an additional component which exposes the same interface like the `mysql` driver but internally uses the ORM to send the queries to the database. This way, we could keep legacy raw queries temporarily and write new queries using `TypeORM` features at the same time.

This document try to explain the database service design which implement the previous component and how we bootstrap TypeORM within the application lifecycle.


## Database Manager and Database Service
Database Manager is the component used by legacy code in order to connect with the database. It is located at `src/database/database-manager.ts`. It is instanced as singleton and exposes some methods (`get()` and `.getQuery()`) which provides some interface as `mysql` driver does so legacy code keeps the same. If you check these methods out, you will see that internally they use `TypeORM`.

Database manager uses `Database Service` under the hood. Actually, database service performs the `TypeORM` bootstrap (instance `TypeORM`, set settings, starts the connection etc...)


For the new codebase, we use TypeORM directly instead of database manager methods. Ideally, once we migrate all legacy code to `TypeORM`, database manager wouldn't longer necessary anymore and we can use directly database service directly.

## Migrations
One of the most used TypeORM features is migrations. Migrations allow us to versioning schema changes in our database. This is used during update workflow (as it allow us to apply new schema changes) and backup workflow (as it allow us to rollback schema changes).

A migration contains an `up()` and `down()` methods which describes the changes to be performed for run the migration and rollback it. Notice migration filenames contains a timestamp. This is used by TypeORM to know in which order must to run the migration.

If you need to create a new migration, you can use the `fwcli`: `node fwcli migration:create` command.