# Backend Stack Overview

## Layers

* The [Graqphql schema](https://github.com/CDCgov/prime-data-input-client/blob/main/backend/src/main/resources/schema.graphqls) - defines types, queries and mutations for the graphql API, and is our coordination point with the client.  
* The [API](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/api) package tells the graphql package how to resolve requests, through a combination of wrapper models and specialized Spring components that implement a graphql resolver interface. This layer should contain the minimum possible logic to bridge between the GraphQL view of reality and the rest of the application. Good: choosing which form of patient data to display. Bad: fetching multiple different entities and stitching them together. (That’s hypothetical, haven’t seen anything actually bad yet.) Components in this layer should not interact with Repository objects, but should understand database models. Models in this layer should only be used by resolver components.
* The [service](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/service) package is where all the actual logic in the application should live. All of the classes on in this package should ideally be labeled as `@Transactional(readOnly=true)`, but at least `@Transactional` is required. Most query and mutation resolutions should require a single service call. Internal models for the application that are neither part of the API nor the persistence layer live here.
* The DB layer contains the [model](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/db/package) and the [repository](https://github.com/CDCgov/prime-data-input-client/tree/main/backend/src/main/java/gov/cdc/usds/simplereport/db/repository) package. 
  * The JPA/Hibernate persistence schema is defined in the model package, with each object that has an `@Entity` annotation corresponding to one primary data table. Best practices and/or local conventions for how to map your database tables in JPA are worthy of an entire page, which they may even get some day.
  * The repository package defines how we fetch data from the database: it should contain only interfaces, which are wired up into implementation classes by Spring Data JPA under the hood. (It is possible we will add some weird abstract class partial implementations at some point, but we have not yet needed to.)
* The liquibase [database changelog](https://github.com/CDCgov/prime-data-input-client/blob/main/backend/src/main/resources/db/changelog/db.changelog-master.yaml) defines the underlying structure of our postgresql database. Once a changeset in this file is merged to master, it basically cannot be modified (other than adding comments and tweaking settings about when a given migration runs), so please take extreme care when adding things to this. (Also, the wrong change here could wipe our database instantly. Just FYI.)

## Configuration

* config package
* profiles
* YAML files