## Setup

1. Install Docker and docker-compose
   - You can install docker hub directly: https://hub.docker.com/. This is the preferred solution and should come with docker-compose
   - Alternatively, you can install docker and run it as a daemon: `brew install docker docker-compose`.
1. Install IntelliJ IDEA

## Install Dependencies

There are three major components to the application:
- a Java SpringBoot backend
- a PostgreSQL database
- a React frontend

To run locally, you need a JDK and some way of running PostgreSQL (most of us use Docker, but you can also run it as a service separately.) 

To install Java on a Mac:
```sh
brew tap adoptopenjdk/openjdk
brew install --cask adoptopenjdk11
brew install gradle
```

To install Java on Linux, install with [jabba](https://github.com/shyiko/jabba), the Java version manager:

```sh
curl -sL https://github.com/shyiko/jabba/raw/master/install.sh | bash && . ~/.jabba/jabba.sh
jabba install adopt@1.11-0
jabba use adopt@1.11
```

## Run on IntelliJ
Most of the team runs directly using IntelliJ. Instructions for other setups specific to the frontend and backend are below. 

We include IntelliJ configurations in our project, so once you're up and running on IntelliJ they should appear automatically.

To start the application:
1. Run the `db up` configuration
1. Run the `SimpleReport Application` configuration
1. Run the `Frontend` configuration

To start the application using Okta (required if you're testing any authentication or user management changes)
1. Run the `db up` configuration
1. Run the `SimpleReport Application - Okta Local` config
1. Run the `Frontend with Okta` config
You'll also need to update the `OKTA_API_KEY on the backend configuration with a real key. Reach out to one of the other developers for the secret. 

## Run outside IntelliJ

You can also run the app outside IntelliJ and Docker (for Docker instructions, see the [README](https://github.com/CDCgov/prime-simplereport#developing-locally).) Options for running independently are below.

### Running the backend 

Running with docker:

1. `cd backend`
1. Run `docker-compose up --build`
1. view site at http://localhost:8080

Running spring app locally and db in docker

1. `cd backend`
1. Run `docker-compose up -d db`
1. Run `./gradlew bootRun --args='--spring.profiles.active=dev'`
1. view site at http://localhost:8080

Running spring app locally and db in docker on port 5433

1. `cd backend`
1. Run `docker-compose --env-file .env.development up db`
1. Run `SR_DB_PORT=5433 ./gradlew bootRun --args='--spring.profiles.active=dev'`
1. view site at http://localhost:8080

The GraphQL playground should load after replacing the default request url with
`http://localhost:8080/graphql`

### Running the app with Make or start.sh

For development, it may be more convenient to start the front and backends simultaneously. This can be done by running the following command in the root directory of the project:

```bash
make # "make start" if you prefer
```

This will start up both servers in "watch" mode, so that changes to the source
code result in an immediate rebuild.

If you'd like to use a local installation of PostgreSQL, run the following to create a local database:

```bash
# Run this to create or reset the local db. Assumes your $USER has superuser privileges.
# If not, use POSTGRES_USER=postgres
POSTGRES_USER=$USER LIB_DIR="$(pwd)/backend/db-setup" POSTGRES_DB=postgres ./backend/db-setup/create-db.sh
```

Then run this to start the app:

```bash
./start.sh
```

This will also start up both servers in "watch" mode. When using `start.sh`, any environment variables put
in `.env` in the root directory will be available to the app. Press CTRL-C to exit and cleanup the servers cleanly.

### Running locally with Okta

You can run the app against the "Okta Preview" instance by running the backend with the `okta-local` Spring profile. Be sure to set the `OKTA_API_KEY` environment variable. You can generate an API token for yourself by logging into the Okta Preview [admin panel](https://hhs-prime-admin.oktapreview.com) and going into Security > API > Tokens.

You also need to set the following in `frontend/.env.local`:

```
REACT_APP_BACKEND_URL=http://localhost:8080
REACT_APP_BASE_URL=http://localhost:3000
REACT_APP_OKTA_ENABLED=true
```

If using IntelliJ, you can run the [Frontend with Okta](https://github.com/CDCgov/prime-simplereport/blob/db1c6e5bf3115f5e52ec4bd606ac59ce5486fc60/.run/Frontend%20with%20Okta.run.xml) run configuration to start the frontend with the necessary environment variables set.

### Updating user role

By default the local test user is an organization admin role. If you need to change this value to test out other permissions.
It can be set in `application-local.yaml`. If you have not created one run:

bash

```
touch backend/src/main/resources/application-local.yaml
```

#### Organization roles

Organization roles can be set by adding the following to `application-local.yaml`:

```
simple-report:
  demo-users:
    default-user:
      authorization:
        granted-roles: ADMIN
```

current role types are `ADMIN`, `USER`, `ENTRY_ONLY`, `ALL_FACILITIES`, and `NO_ACCESS`. You can check `backend/src/main/java/gov/cdc/usds/simplereport/config/authorization/OrganizationRole.java` for a list of available roles

`ADMIN` - an organization admin with full access to their organization
`USER` - a site user the has access to everything in their organization but the gear icon
`ENTRY_ONLY` - a site user that only has access to the Conduct Test tab
`ALL_FACILITIES` - a site user that can access all facilities in their organization
`NO_ACCESS` - a member of an organization who has no permissions without possessing other roles

#### Site roles

You can make the default user a site admin by adding the following to `application-local.yaml`:

```
simple-report:
  demo-users:
    site-admin-emails:
      - bob@example.com
```

Site admins can access the `/admin` paths and site admin APIs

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

### Rollbacks

The application uses the Liquibase plugin for Gradle to perform certain database management tasks.

To roll the database back to its state at a prior date:

```
$ ./gradlew liquibaseRollbackToDate -PliquibaseCommandValue=${date}
```

To roll back a certain _number_ of migrations:

```
$ ./gradlew liquibaseRollbackCount -PliquibaseCommandValue=${n}
```

To roll back to a certain tag:

```
$ ./gradlew liquibaseUpdateToTag -PliquibaseCommandValue=${TAG}
```

If you are required to roll back a non-local database, you may generate the required SQL to execute elsewhere. Use `liquibaseRollbackToDateSQL` or `liquibaseRollbackCountSQL` in the manner described above to write the rollback SQL to stdout.

### API Testing

Go to `localhost:8080` to see interact with the graphql api. You would need to point the api endpoint to the backend at: `http://localhost:8080/graphql` This gives you a preview to query/mutate the local database.

### Local database manipulation
To view tables/entries in your local database, team members currently use [Postico](https://eggerapps.at/postico/) and [DataGrip](https://www.jetbrains.com/datagrip/). We recommend you use something similar to view/work with your local data.

To connect to the Postgres server, use the following credentials

* username: simple_report_app
* password: api123
* port: 5432
* database: simple_report

### Tests

All the tests can be run with `./gradlew test`. Make sure that you do not have `SPRING_PROFILES_ACTIVE` set in your shell environment.

Running a single test with a full stacktrace can be accomplished by supping the path to `./gradlew test`. Example

```bash
./gradlew test --tests gov.cdc.usds.simplereport.api.QueueManagementTest.updateItemInQueue --stacktrace
```

### Local Settings

To edit Spring Boot settings for your local set up you must first create a `application-local.yaml`
(note this file is git ignored):

bash

```
touch backend/src/main/resources/application-local.yaml
```

Useful local settings

- make the default user an admin

```
simple-report:
  demo-users:
    site-admin-emails:
      - bob@example.com
```

- make SQL pretty

```
spring:
  jpa:
    properties:
      hibernate:
        format_sql: true
```

- set CORS allowed-origins (this can be useful for testing the Okta integration)

```
simple-report:
  cors:
    allowed-origins:
      - http://localhost:3000
```

To edit React settings, create `frontend/.env.local` (also git ignored).