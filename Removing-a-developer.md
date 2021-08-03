# Removing a Developer


## GitHub access
* remove from [application](https://github.com/CDCgov/prime-simplereport/settings/access)
* remove from [static site](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
* remove from [internal docs](https://github.com/usds/prime-simplereport-docs/settings/access)
* remove from [Coverity](https://scan.coverity.com/projects/cdcgov-prime-simplereport?tab=members)
* remove from [Snyk](https://app.snyk.io/org/prime-simplereport/manage/members)

## Okta
* Deactivate user on Okta via https://hhs-prime-admin.okta.com/admin/users
* Remove the user from the Okta site admin groups (`SR-${ENV}-ADMINS`).  Though not technically required, this will keep the group lists short and easier to scan who has these privileges.

## Azure
* Remove the developer from the "[SimpleReport Maintainers](https://portal.azure.com/#blade/Microsoft_AAD_IAM/GroupDetailsMenuBlade/Members/groupId/6e6c47eb-5b10-45a9-bd94-2795a0391f51)" group and the "[SimpleReport Azure Admins](https://portal.azure.com/#blade/Microsoft_AAD_IAM/GroupDetailsMenuBlade/Members/groupId/46af84f6-c7cc-4009-ac24-87378ebd4e4d)" group (if that second group still exists)
* These may be obsolete but may not: please check.
  * Go to every Resource group -> Access control (IAM). Select the developer. Select "X Remove"
  * Go to key vault `simple-report-global` and remove users [Access policies](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-management/providers/Microsoft.KeyVault/vaults/simple-report-global/access_policies)

## Other Services
* DAP: Ask dev to follow the [instructions](https://github.com/usds/prime-simplereport-docs/wiki/DAP-access) 
* search.gov: add the user to https://search.usa.gov/sites/8523/users
* Pagerduty: delete user https://prime-cdc.pagerduty.com/users
* [twilio](https://www.twilio.com/console/project/users) 
