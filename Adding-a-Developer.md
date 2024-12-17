# Adding a Developer

This set of instructions is for tech leads or others on the project who need to add a new developer to the team.

## Before CDC access

### GitHub access
* Invite to the [main repository](https://github.com/CDCgov/prime-simplereport/settings/access) (this one!)
  * After the dev accepts the invitation, ask them to verify access to:
    * [sonarcloud](https://sonarcloud.io/dashboard?id=CDCgov_prime-data-input-client) 
    * [chromatic](https://www.chromatic.com/builds?appId=60a556a7c807cc0039ec6786)
* Invite to the [static site repo](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
* Invite to [internal docs repo](https://github.com/cdcent/simplereport_docs/settings)
  * You'll need to invite them as an "outside collaborator" at first - more details are in the [docs wiki](https://github.com/cdcent/simplereport_docs/wiki/Adding-users-to-this-repo).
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
  * SR-DEV2-ADMINS (and any other development environments they'll need)
* Add to all the [SimpleReport applications](https://hhs-prime-admin.oktapreview.com/admin/apps/active) (especially [`SimpleReport (local dev)`](https://hhs-prime-admin.oktapreview.com/admin/app/oidc_client/instance/0oa1k0163nAwfVxNW1d7/#tab-general))
* Make sure they're a member of at least one organization in each environment (it's usually sufficient to add to ADMINS and NO_ACCESS for a given org - admins lets them see the full app view, and no_access ensures they're linked to the SimpleReport database)

#### For Okta Prod:
* Directly add the user through the [Okta admin portal](https://hhs-prime-admin.okta.com/admin/users). 
* Add to the following groups:
  * `SR-PROD-ADMINS`
  * `Prime Team Members`
  * `Prime Okta Admins` (only add if the developer will be in the on-call rotation)
  * `SR-STG-ADMINS`
  * `SR-STG-TENANT:6eaeeb05-e3ab-48e0-a793-b19d71e2302a:NO_ACCESS`
  * `SR-STG-TENANT:6eaeeb05-e3ab-48e0-a793-b19d71e2302a:ADMIN`

### Metabase
* Invite to [production Metabase](https://www.simplereport.gov/metabase/admin/settings/setup)
* Invite to [test Metabase](https://test.simplereport.gov/metabase/admin/people) (you may need to ask the DevOps team for assistance, depending on the environment)

## After CDC access is granted

### Azure
Follow the email instructions in the [docs wiki](https://github.com/cdcent/simplereport_docs/wiki/CDC-Access#requesting-access-through-active-directory) to give Azure access.

### Github
* Request that the user be added to the CDCgov Github organization (this is required to put them on review teams.) You can request access with [this board](https://github.com/orgs/CDCgov/projects/8/views/1). 
  * Once the user's been added to CDCgov, add them to the appropriate [review teams](https://github.com/orgs/CDCgov/teams?query=simplereport).
* For CDCent, the user no longer needs to be an outside collaborator and can be a full member. Follow the instructions linked in the [docs wiki](https://github.com/cdcent/simplereport_docs/wiki/Adding-users-to-this-repo).
* Add developer to [security alerts](https://github.com/CDCgov/prime-simplereport/settings/security_analysis), if appropriate

### PagerDuty
* Add the dev to [PagerDuty](https://prime-cdc.pagerduty.com/users)
* Prompt the dev to install the PagerDuty app and setup their notifications
* Once the developer is familiar with Azure and has completed a shadow rotation, add them to the [SimpleReport rotation](https://prime-cdc.pagerduty.com/schedules#P2AZE5W)

## Other Services
* DAP: Ask dev to follow the [instructions](https://github.com/cdcent/simplereport_docs/wiki/DAP-access) 
* search.gov: add the user to https://search.usa.gov/sites/8523/users
* [Twilio](https://www.twilio.com/console/project/users) 
* [Sendgrid](https://app.sendgrid.com/settings/teammates?)
* [Touchpoints](https://touchpoints.app.cloud.gov/admin/forms/5b1efe87/permissions)

Welcome to the team! 🎉 🎉 🎉 🎉 🎉 

