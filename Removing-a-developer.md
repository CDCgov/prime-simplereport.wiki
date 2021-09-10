# Removing a Developer

## Remove the developer from:
* [application](https://github.com/CDCgov/prime-simplereport/settings/access)
* [static site](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
* [internal docs](https://github.com/usds/prime-simplereport-docs/settings/access)
* [Coverity](https://scan.coverity.com/projects/cdcgov-prime-simplereport?tab=members)
* [Snyk](https://app.snyk.io/org/prime-simplereport/manage/members)
* [search.gov](https://search.usa.gov/sites/8523/users)
* [Pagerduty](https://prime-cdc.pagerduty.com/users)
* [twilio](https://www.twilio.com/console/project/users) 
* [sendgrid](https://app.sendgrid.com/settings/teammates?)

## Okta
* Deactivate user on Okta via https://hhs-prime-admin.okta.com/admin/users
* Remove the user from the Okta site admin groups (`SR-${ENV}-ADMINS`).  Though not technically required, this will keep the group lists short and easier to scan who has these privileges.
* Deactiate user in the [okta preview account](https://hhs-prime-admin.oktapreview.com/admin/group/00g1aokpewXYfEORc1d7)

## Azure
* Remove the developer from the "[SimpleReport Maintainers](https://portal.azure.com/#blade/Microsoft_AAD_IAM/GroupDetailsMenuBlade/Members/groupId/6e6c47eb-5b10-45a9-bd94-2795a0391f51)" group and the "[SimpleReport Azure Admins](https://portal.azure.com/#blade/Microsoft_AAD_IAM/GroupDetailsMenuBlade/Members/groupId/46af84f6-c7cc-4009-ac24-87378ebd4e4d)" group (if that second group still exists)

