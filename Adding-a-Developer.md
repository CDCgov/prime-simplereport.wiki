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

### Okta
You need to make sure they've been invited to both Prod and Preview Okta.

#### Okta Preview:
* Login to [test.simplereport.gov](https://test.simplereport.gov) and invite the new developer to your org as an admin of all facilities
* Find their account in the [Okta admin portal](https://hhs-prime-admin.oktapreview.com/admin/users)
* Add to the following groups:
  * Prime Team Members
  * SimpleReport Engineering
  * SR-PENTEST-ADMINS
  * SR-TEST-ADMINS
  * SR-DEV-ADMINS
* Add to all the SimpleReport applications (especially `SimpleReport (local dev)`)
* Make sure they're a member of at least one organization in each environment (it's usually sufficient to add to ADMINS and NO_ACCESS for a given org - admins lets them see the full app view, and no_access ensures they're linked to the SimpleReport database)

#### For Okta Prod:
* Directly add the user on the [Okta admin portal](https://hhs-prime-admin.okta.com/admin/users)
* Add to the Prime Team Members group

### Metabase
* Invite to [production Metabase](https://prime-simple-report-prod-metabase.azurewebsites.net/browse/2-simple-report)
* Invite to [test Metabase](https://prime-simple-report-test-metabase.azurewebsites.net/admin/people)

## After getting a CDC account
* Add user to the `Prime Okta Admins` group in Okta
* If the user is helping with support tasks, add to admin group for prod (`SR-PROD-ADMINS`)

### Azure
* set up the dev with a -su account [process doc](https://cdc.sharepoint.com/:w:/r/teams/USDSatCDC/_layouts/15/Doc.aspx?sourcedoc=%7BE83CD4B0-6B36-40A8-B822-DA9222A801A9%7D&file=Azure%20Onboarding.docx&action=default&mobileredirect=true)
* Ask dev to sign in to portal.azure.com
* Reach out to [CDC Active Directory](adhelpdsk@cdc.gov) team 
  * Request access for the standard user to all appropriate `reader` groups (`CT-PRIMESIMPLEREPORT{$ENV}-DMZ-AZ-Reader`)
  * Request access for the SU user to all appropriate `contributor` groups (`CT-PRIMESIMPLEREPORT{$ENV}-DMZ-AZ-Contributor`)

### Github Access
* add developer to security alerts (https://github.com/CDCgov/prime-simplereport/settings/security_analysis)

### PagerDuty
* Add the dev to [PagerDuty](https://prime-cdc.pagerduty.com/users)
* Prompt the dev to install the PagerDuty app and setup their notifications
* Add the user to the [SimpleReport Escalation](https://prime-cdc.pagerduty.com/escalation_policies#PVF6645)

## Other Services
* DAP: Ask dev to follow the [instructions](https://github.com/usds/prime-simplereport-docs/wiki/DAP-access) 
* search.gov: add the user to https://search.usa.gov/sites/8523/users
* [Twilio](https://www.twilio.com/console/project/users) 
* [Sendgrid](https://app.sendgrid.com/settings/teammates?)

🎉 🎉 🎉 🎉 🎉 

