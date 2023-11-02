For general information about our ReportStream connection, see [[ReportStream Integration]]. This page is specifically for debugging the uploads in Azure.

## Quick links for an emergency:

* [Function App](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-prod/providers/Microsoft.Web/sites/rs-batch-publisher-prod/appServices)
* [Monitoring page for COVID uploader](https://portal.azure.com/#view/WebsitesExtension/FunctionMenuBlade/~/monitor/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Web%2Fsites%2Frs-batch-publisher-prod%2Ffunctions%2FQueueBatchedReportStreamUploader)
* [Monitoring page for FHIR uploader](https://portal.azure.com/#view/WebsitesExtension/FunctionMenuBlade/~/monitor/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Web%2Fsites%2Frs-batch-publisher-prod%2Ffunctions%2FFHIRTestEventReporter)
* [Last 20 runs](https://portal.azure.com#@9ce70869-60db-44fd-abe8-d2767077fc8f/blade/Microsoft_OperationsManagementSuite_Workspace/Logs.ReactView/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2Fmicrosoft.insights%2Fcomponents%2Fprime-simple-report-prod-insights/source/LogsBlade.AnalyticsShareLinkToQuery/q/H4sIAAAAAAAAA11QsU4DMQzd%252BxXZAhInVTCXAVhuQaKICaEqF1s0kJyD7YCQEN%252BOuatoaRbH7z3bz2Z8aygqiy9XmV4w6sLZ01QMDaWeTWmCOVJFDppo3NyGgjMmLUYUmRNGaVmvCXYktFl%252FXN7vGsZMDTZryrhvmMZ3ipOsh1VsolRuzM4ohsij7w9o%252F2S%252BP7bIuHfsLl14ppOLJZz%252Bkf%252FHuNW38yzdEDRuu9qGnMRknR0AvAsjHO056e8aNrz6rUBYYyXWe2UM5aFmCoDsbRixfdzweWAGUKIxGl7RnS9%252FAGwQ4q1uAQAA)
* [Base query for specific run](https://portal.azure.com/#view/Microsoft_Azure_Monitoring_Logs/LogsBlade/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2Fmicrosoft.insights%2Fcomponents%2Fprime-simple-report-prod-insights/source/Microsoft.Web-FunctionApp/query/union%20traces%7C%20union%20exceptions%7C%20where%20timestamp%20%3E%20ago(30d)%7C%20where%20operation_Id%20%3D%3D%20'e35ee938d0d5344f8d2e68a7d4d9288e'%7C%20where%20customDimensions%5B'InvocationId'%5D%20%3D%3D%20'9b82859b-9028-4dee-b641-4d3c7f3f5207'%7C%20order%20by%20timestamp%20asc%7C%20project%20timestamp%2C%20message%20%3D%20iff(message%20!%3D%20''%2C%20message%2C%20iff(innermostMessage%20!%3D%20''%2C%20innermostMessage%2C%20customDimensions.%5B'prop__%7BOriginalFormat%7D'%5D))%2C%20logLevel%20%3D%20customDimensions.%5B'LogLevel'%5D) (you'll want to grab an `operation_id` and `invocation_id` off one of the runs from the last query and add them as parameters)
* [Function app configuration](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-prod/providers/Microsoft.Web/sites/reportstream-batched-publisher-prod/configuration)

# Detailed Investigation Guide
First, log into your CDC superuser account.

Navigate to the function app [reportstream-batched-publisher-prod](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-prod/providers/Microsoft.Web/sites/reportstream-batched-publisher-prod/appServices). 

Then, navigate to "functions" on the left-hand side:
<img width="1505" alt="Screen Shot 2022-07-25 at 3 10 37 PM" src="https://user-images.githubusercontent.com/80282552/180882436-7dbcd66c-b17f-4a80-ae14-96b24039be2b.png">

Click on ["QueueBatchedReportStreamUploader"](https://portal.azure.com/#view/WebsitesExtension/FunctionMenuBlade/~/functionOverview/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Web%2Fsites%2Freportstream-batched-publisher-prod%2Ffunctions%2FQueueBatchedReportStreamUploader):
<img width="1175" alt="Screen Shot 2022-07-25 at 3 13 20 PM" src="https://user-images.githubusercontent.com/80282552/180882869-7e934cfc-9e68-4ded-bf40-72c417b8625c.png">

This will bring you to a page with basic monitoring information.
<img width="1293" alt="Screen Shot 2022-07-25 at 3 14 00 PM" src="https://user-images.githubusercontent.com/80282552/180882915-5a185ee7-3eb3-47eb-bf31-d5bd848081da.png">

To see recent runs, click ["monitor"](https://portal.azure.com/#view/WebsitesExtension/FunctionMenuBlade/~/monitor/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Web%2Fsites%2Freportstream-batched-publisher-prod%2Ffunctions%2FQueueBatchedReportStreamUploader) on the navigation bar:
<img width="1056" alt="Screen Shot 2022-07-25 at 3 14 58 PM" src="https://user-images.githubusercontent.com/80282552/180883088-b12f7b9b-d24c-40b6-8698-cb446bad0c49.png">

This will bring you to a screen with a list of the 20 most recent runs, and you can see at a glance if these were successes or failures.

Click on any one of these messages for a further deep-dive. You may need to select "Run query in application insights" if the page takes a long time to load. This will take you to a separate logs screen:
<img width="1769" alt="Screen Shot 2022-07-25 at 3 17 21 PM" src="https://user-images.githubusercontent.com/80282552/180883301-c976a8b2-d62d-4d4a-a806-dad0e1bf6c83.png">

Once there, you can see how many messages were uploaded to ReportStream, if the operation was successful or not, and which messages were processed. (To cross-reference with our database, it's easiest to grab the TestEvent id from the log and use production Metabase to look up the TestEvent).

## Looking at the storage queue
Truthfully, you probably won't ever need to look at the queue. Azure doesn't offer a good view of it, and you can't look back at historical messages (or even paginate if there are a lot of messages.) However, it's still good to know where it lives!

Navigate to the [`simplereportstorageapp`](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-prod/providers/Microsoft.Storage/storageAccounts/simplereportprodapp) storage account.

On the left-hand side, look for "Queues" and then select "test-event-publishing":
<img width="1781" alt="Screen Shot 2022-07-25 at 3 33 22 PM" src="https://user-images.githubusercontent.com/80282552/180885522-a6031a4e-ea59-4648-92e3-d7ec0b0bee4a.png">

Tada! That's our storage queue. Clicking on a message's ID will pull up a more detailed view that enables you to see the actual message text.

## Viewing the configuration
The secrets and configuration settings for the function application are in the ["Configuration"](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-prod/providers/Microsoft.Web/sites/reportstream-batched-publisher-prod/configuration) section of the main function application:
<img width="1750" alt="Screen Shot 2022-07-25 at 3 50 50 PM" src="https://user-images.githubusercontent.com/80282552/180887919-018f110b-c511-4861-a388-a565fb695347.png">

Please do not edit these values directly in Azure! If you do, your changes will be overwritten on the next deployment as we also encapsulate these values in [Terraform](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/ops/services/app_functions/report_stream_batched_publisher/infra/main.tf#L73-L73).

# Resending Messages
Sometimes, we'll be asked to resend test events to ReportStream for reprocessing (either by a public health department or by ReportStream themselves, if there was a pipeline issue). Follow this [guide on the docs repo](https://github.com/usds/prime-simplereport-docs/blob/main/runbooks/Resend%20test%20event%20to%20ReportStream.md) to complete these requests.