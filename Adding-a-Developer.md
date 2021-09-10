# Adding a Developer

## Before getting a CDC account

### GitHub access
* Invite to [application](https://github.com/CDCgov/prime-simplereport/settings/access)
  * send new developer link: https://github.com/CDCgov/prime-simplereport/invitations
  * after the developer accepts the invite. ask the developer to verify access to:
    * [sonarcloud](https://sonarcloud.io/dashboard?id=CDCgov_prime-data-input-client) 
    * [chromatic](https://www.chromatic.com/builds?appId=60a556a7c807cc0039ec6786)
* Invite to [static site](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
  * send new developer link: https://github.com/CDCgov/SimpleReport_Public_Site/invitations
* Invite to [internal docs](https://github.com/usds/prime-simplereport-docs/settings/access)
  * send new developer link: https://github.com/usds/prime-simplereport-docs/invitations
* Invite to [Coverity](https://scan.coverity.com/projects/cdcgov-prime-simplereport?tab=invite)
* Invite to [Snyk](https://app.snyk.io/org/prime-simplereport/manage/members)

## Okta
* Login to [test.simplereport.gov](https://test.simplereport.gov) and invite the new developer to your org as and admin of all facilities
* After they sign up find their account in the [Okta admin portal](https://hhs-prime-admin.okta.com/admin/users)
* Add them to the [Prime Team Members](https://hhs-prime-admin.okta.com/admin/group/00g59yr2iGP8XShT24h6) group

* add user to [SimpleReport Engineering](https://hhs-prime-admin.oktapreview.com/admin/group/00g1aokpewXYfEORc1d7) in the Okta preview account

## After getting a CDC account
* Add user to the `Prime Okta Admins` group in Okta
* To make the user a site admin, add to admin group for each appropriate environment (`SR-${ENV}-ADMINS`)

## Azure
* set up the dev with a -su account [process doc](https://cdc.sharepoint.com/:w:/r/teams/USDSatCDC/_layouts/15/Doc.aspx?sourcedoc=%7BE83CD4B0-6B36-40A8-B822-DA9222A801A9%7D&file=Azure%20Onboarding.docx&action=default&mobileredirect=true)
* Ask dev to sign in to portal.azure.com
* Add the dev to the "[SimpleReport Maintainers](https://portal.azure.com/#blade/Microsoft_AAD_IAM/GroupDetailsMenuBlade/Members/groupId/6e6c47eb-5b10-45a9-bd94-2795a0391f51)" group

### Github Access
* add developer to security alerts (https://github.com/CDCgov/prime-simplereport/settings/security_analysis)

## PagerDuty
* Add the dev to [PagerDuty](https://prime-cdc.pagerduty.com/users)
* Prompt the dev to install the PagerDuty app and setup their notifications
* Add the user to the [SimpleReport Escalation](https://prime-cdc.pagerduty.com/escalation_policies#PVF6645)

## Other Services
* DAP: Ask dev to follow the [instructions](https://github.com/usds/prime-simplereport-docs/wiki/DAP-access) 
* search.gov: add the user to https://search.usa.gov/sites/8523/users
* [twilio](https://www.twilio.com/console/project/users) 
* [sendgrid](https://app.sendgrid.com/settings/teammates?)

🎉 🎉 🎉 🎉 🎉 

