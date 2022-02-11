SimpleReport is actively monitored by Azure's Application Insights. In the event that abnormal application behavior is detected, an alert will automatically be sent to on-call engineering personnel for resolution.

Are you on-call? Lucky you! Here are some common alerts, and how to respond to them.

## QueueBatchedReportStreamUploader failed to successfully complete
**Affected Component:** `reportstream-batched-publisher-prod` [function app](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-prod/providers/Microsoft.Web/sites/reportstream-batched-publisher-prod/appServices)

**What Went Wrong?**
The ReportStream Batched Publisher has a built-in timer function, `QueueBatchedReportStreamUploader`. The function was successfully triggered, but failed to either pull messages from the queue, or properly perform an upload.

**What Should You Do?**
* Check the [function history](https://portal.azure.com/#blade/WebsitesExtension/FunctionMenuBlade/monitor/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Web%2Fsites%2Freportstream-batched-publisher-prod%2Ffunctions%2FQueueBatchedReportStreamUploader). You can see at a glance what the most recent set of runs looks like.
* For the failed run, take note of the **Operation Id**. You can cross-reference this value in **Application Insights** to get a better picture of what caused the failure.
* If necessary, reach out to the ReportStream team. We will need to confirm whether the issue is on the SimpleReport side, or whether it originates from ReportStream.


## QueueBatchedReportStreamUploader is not triggering on schedule
**Affected Component:** `reportstream-batched-publisher-prod` [function app](https://portal.azure.com/#@cdc.onmicrosoft.com/resource/subscriptions/7d1e3999-6577-4cd5-b296-f518e5c8e677/resourceGroups/prime-simple-report-prod/providers/Microsoft.Web/sites/reportstream-batched-publisher-prod/appServices)

**What Went Wrong?**
The ReportStream Batched Publisher has a built-in timer function, `QueueBatchedReportStreamUploader`. If this alert fires, chances are high that the code for the function is missing or corrupt.

**What Should You Do?**
* Check the [function history](https://portal.azure.com/#blade/WebsitesExtension/FunctionMenuBlade/monitor/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Web%2Fsites%2Freportstream-batched-publisher-prod%2Ffunctions%2FQueueBatchedReportStreamUploader). You can see at a glance what the most recent set of runs looks like. Runs should take place every two minutes; a gap of longer than this confirms that the fired alert is valid.
* Take a look at the [Code + Test](https://portal.azure.com/#blade/WebsitesExtension/FunctionMenuBlade/code/resourceId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Web%2Fsites%2Freportstream-batched-publisher-prod%2Ffunctions%2FQueueBatchedReportStreamUploader) pane. Ensure that the files present here match what currently exists in the codebase.
* If there are discrepancies between what files _should be_ present, and what files _are_ present, re-deploy the functions using the corresponding GitHub Action.
