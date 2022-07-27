## Intro
This page helps guide through maintaining your local database.

### Restart & Clean

When there are DB schema changes the backend may throw an error and fail to start.

Restarting the docker way:

1. run `cd backend`
1. Bring down the service by running `docker-compose down`
1. Wipe the db by running `docker system prune && docker images prune && docker volume prune`
1. Restart the service `docker-compose up --build`

Restarting the SQL way:

1. run `db-setup/nuke-db.sh`
2. restart the spring app `gradle bootRun --args='--spring.profiles.active=dev'`

## Rollbacks

The application uses the Liquibase plugin for Gradle to perform certain database management tasks.

To roll the database back to its state at a prior date:

```
docker compose run --rm backend gradle liquibaseRollbackToDate -PliquibaseCommandValue=${date}
```
or
```
$ ./gradlew liquibaseRollbackToDate -PliquibaseCommandValue=${date}
```

To roll back a certain _number_ of migrations:
```
docker compose run --rm backend gradle liquibaseRollbackCount -PliquibaseCommandValue=${n}
```
or
```
$ ./gradlew liquibaseRollbackCount -PliquibaseCommandValue=${n}
```

To roll back to a certain tag:

```
docker compose run --rm backend gradle liquibaseRollback -PliquibaseCommandValue=${TAG}
```
or
```
$ ./gradlew liquibaseUpdateToTag -PliquibaseCommandValue=${TAG}
```

If you are required to roll back a non-local database, you may generate the required SQL to execute elsewhere. Use `liquibaseRollbackToDateSQL` or `liquibaseRollbackCountSQL` in the manner described above to write the rollback SQL to stdout.

## Local database manipulation
To view tables/entries in your local database, team members currently use [Postico](https://eggerapps.at/postico/) and [DataGrip](https://www.jetbrains.com/datagrip/). We recommend you use something similar to view/work with your local data.

To connect to the Postgres server, use the following credentials

* username: simple_report_app
* password: api123
* port: 5432
* database: simple_report
