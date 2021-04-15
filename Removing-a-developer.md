# Removing a Developer


## GitHub access
* remove from [application](https://github.com/CDCgov/prime-simplereport/settings/access)
* remove from [static site](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
* remove from [internal docs](https://github.com/usds/prime-simplereport-docs/settings/access)
* remove from [Coverity](https://scan.coverity.com/projects/cdcgov-prime-simplereport?tab=members)

## Okta
* Deactivate user on Okta via https://hhs-prime-admin.okta.com/admin/users

## Azure
* Remove the developer from the "SimpleReport Maintainers" group and the "SimpleReport Azure Admins" group (if that second group still exists)
* These may be obsolete but may not: please check.
  * Go to every Resource group -> Access control (IAM). Select the developer. Select "X Remove"
  * Go to key vault `simple-report-global` and remove users Access policies

## Site admin
* remove developers email from `simple-report.site-admin-emails` list in `application-azure-${ENV}.yaml`
