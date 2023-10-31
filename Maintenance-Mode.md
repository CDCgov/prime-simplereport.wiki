In the course of oncall work, you may need to enable the maintenance banner to announce an outage or issue to end users. 

[Document on maintenance banner copy guidelines/suggestions.](https://docs.google.com/spreadsheets/d/12ZgrNl7Cdnxd-T1nO7XDuiSVVLKH7sOkfGYJ_wYtjro/edit#gid=389599023).

**To enable the banner:**

1. Find the Maintenance Mode [Github action](https://github.com/CDCgov/prime-simplereport/actions/workflows/maintenance.yml)
2. Add the custom message you want to display and set "active outage" to `true` . Make sure the environment is `prod` (this should be the default)

![Screen Shot 2022-10-26 at 1 38 40 PM](https://user-images.githubusercontent.com/80282552/198132727-4a9215e9-3239-4bd0-8ac7-c45e3eb3de59.png)

3. Run workflow, the banner should appear on SimpleReport within 30 seconds (it will be on both the static site and app)

**To turn off the banner:**
1. Run the workflow with "active outage" set to `false`