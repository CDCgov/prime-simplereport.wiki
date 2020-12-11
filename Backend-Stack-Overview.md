# Backend Stack Overview

## Layers

* [Graqphql schema](https://github.com/CDCgov/prime-data-input-client/blob/main/backend/src/main/resources/schema.graphqls) - defines queris and mutations
* [API](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/api)
* [Services](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/service)
* [Repository](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/db/repository) - handles Database queries
* [db changelog](https://github.com/CDCgov/prime-data-input-client/blob/main/backend/src/main/resources/db/changelog/db.changelog-master.yaml) - database migrations