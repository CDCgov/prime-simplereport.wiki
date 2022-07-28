## Intro
This page guides through running the various tests locally.

## Unit tests
Run frontend unit tests:

```
yarn test:frontend
```

Run backend unit tests:

```
yarn test:backend
```

## E2E tests
To learn how to run E2E tests locally, see this wiki page: [[E2E tests]].

## Load Tests
SimpleReport leverages Locust for running its load tests. Currently, Locust starts as part of the local development build, and spawns three separate worker containers for inundating the system.

To compose Locust with the rest of the development stack, run `yarn locust` instead of `yarn start`. *(NOTE: All other prerequisites listed in [[Running outside of Docker]] or [[Docker and docker compose development]] are still required for tests to function.)* (EDITOR'S NOTE: check which one should be the prereq)

To access the Locust user interface, navigate to `http://localhost:8089/`. Load tests will not kick off automatically; they must be manually invoked.

Tests can be configured by modifying `backend/locust/locustfile.py`.
