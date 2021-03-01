# Removing a Developer


## GitHub access
* remove from [application](https://github.com/CDCgov/prime-simplereport/settings/access)
* remove from [static site](https://github.com/CDCgov/SimpleReport_Public_Site/settings/access)
* remove from [internal docs](https://github.com/usds/prime-simplereport-docs/settings/access)


## Okta
* Deactivate user on Okta via https://hhs-prime-admin.okta.com/admin/users

## Azure
* Go to every Resource group -> Access control (IAM). Select the reveloper. Select "X Remove"

## Site admin
* remove developers email from `simple-report.site-admin-emails` list in `application-azure-${ENV}.yaml`
