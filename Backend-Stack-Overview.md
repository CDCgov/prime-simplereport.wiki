# Backend Stack Overview

## Layers

* The [Graqphql schema](https://github.com/CDCgov/prime-data-input-client/blob/main/backend/src/main/resources/schema.graphqls) - defines types, queries and mutations for the graphql API, and is our coordination point with the client.  
* The [API](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/api) package tells the graphql package how to resolve requests, through a combination of wrapper models and specialized Spring components that implement a graphql resolver interface. This layer should contain the minimum possible logic to bridge between the GraphQL view of reality and the rest of the application. Good: choosing which form of patient data to display. Bad: fetching multiple different entities and stitching them together. (That’s hypothetical, haven’t seen anything actually bad yet.) Components in this layer should not interact with Repository objects, but should understand database models. Models in this layer should only be used by resolver components. 
* [Services](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/service)
* [Repository](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/db/repository) - handles Database queries
* [db changelog](https://github.com/CDCgov/prime-data-input-client/blob/main/backend/src/main/resources/db/changelog/db.changelog-master.yaml) - database migrations