# Adding a Developer

## Information needed
* CDC email
* github username

## GitHub access
* Invite to [application](https://github.com/CDCgov/prime-simplereport/settings/access)
  * send new developer link: https://github.com/CDCgov/prime-simplereport/invitations
  * ask developer to verify access to [sonarcloud](https://sonarcloud.io/dashboard?id=CDCgov_prime-data-input-client) after accepting invite
* Invite to [static site](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
  * send new developer link: https://github.com/CDCgov/SimpleReport_Public_Site/invitations
* Invite to [internal docs](https://github.com/usds/prime-simplereport-docs/settings/access)
  * send new developer link: https://github.com/usds/prime-simplereport-docs/invitations
* Invite to [Coverity](https://scan.coverity.com/projects/cdcgov-prime-simplereport?tab=invite)

## Okta
* Add user to Okta via https://hhs-prime-admin.okta.com/admin/users
* go to the newly created user profile and assign apps for all environments
* add to groups for test and dev, as well as Prime Team Members and Prime Okta Admins

## Azure
* ask dev to sign in to portal.azure.com
* Go to every Resource group -> Access control (IAM). Select "+ Add". Select "Add role assignment". Select "Owner" for the role, make sure "User, group, or service principal" is selected for "Assign Access To" (it should be by default), and then enter the email address(es) of the user being added - you can add multiple addresses at once if needed. Then save.
* Follow instructions at https://github.com/usds/prime-simplereport-docs/tree/main/azure#notes-on-key-vaults
* Add Access policy for new user to key vault simple-report-global

## Site admin
* ask developer to add themselves to the `simple-report.site-admin-emails` list in `application-azure-${ENV}.yaml`
    * the email used has to match their okta username
