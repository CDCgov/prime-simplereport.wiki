Our deployments operate in a staged rollout. Each environment has a _staging_ slot and an _active_ slot. When a deployment action takes place, the following steps occur:

* The CI/CD pipeline runs initial code and structure tests.
* Terraform changes are applied to the environment.
* The new version of the app service is deployed to the `staging` slot.
* The `staging` slot is checked for health and stability.
* When it is stable, the `staging` slot is swapped with the `active` slot. This means that the `staging` slot, with the new code, becomes the `active` slot, and receives all traffic.

As a beneficial side effect of this procedure, the known-good production configuration remains active in the `staging` slot until another deployment is made. In the event of a malfunctioning feature or some other code problem that prevents proper application startup, the change can be quickly reverted by executing a manual slot swap.

To perform this procedure, consult [Microsoft's official documentation](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots#swap-two-slots).