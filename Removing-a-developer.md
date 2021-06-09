# Removing a Developer


## GitHub access
* remove from [application](https://github.com/CDCgov/prime-simplereport/settings/access)
* remove from [static site](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
* remove from [internal docs](https://github.com/usds/prime-simplereport-docs/settings/access)
* remove from [Coverity](https://scan.coverity.com/projects/cdcgov-prime-simplereport?tab=members)

## Okta
* Deactivate user on Okta via https://hhs-prime-admin.okta.com/admin/users
* Remove the user from the Okta site admin groups (`SR-${ENV}-ADMINS`).  Though not technically required, this will keep the group lists short and easier to scan who has these privileges.

## Azure
* Remove the developer from the "SimpleReport Maintainers" group and the "SimpleReport Azure Admins" group (if that second group still exists)
* These may be obsolete but may not: please check.
  * Go to every Resource group -> Access control (IAM). Select the developer. Select "X Remove"
  * Go to key vault `simple-report-global` and remove users Access policies

## Pagerduty
* delete user https://prime-cdc.pagerduty.com/users