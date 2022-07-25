# What is ReportStream?
ReportStream is our sister project on PRIME. They are responsible for taking test data from senders, aggregating and cleaning it, and passing the data along to public health departments. You can read more about the project on their [GitHub repo](https://github.com/CDCgov/prime-reportstream#overview).

SimpleReport is a sender to ReportStream. We pass them testing data recorded in our application and can rely on ReportStream to report it to the appropriate public health departments.

# How does our integration work?
At a high level, when test results are recorded in SimpleReport we send them to an Azure processing queue. We then have a separate Azure Function App that reads from this queue, batches test results, and sends them to the ReportStream API endpoint. At the time of writing, we send results to ReportStream every two minutes and have a maximum send size of 500 messages (tests). 

There's also the new CSV uploader option for reporting results. That operates differently from the queue-based way of reporting, such that on submission of a new uploaded file we hit the ReportStream API endpoint directly (bypassing the Azure function and storage queue).

## Test Event Creation
Test events are created using the [`addTestResultMultiplex`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/backend/src/main/java/gov/cdc/usds/simplereport/api/queue/QueueMutationResolver.java#L53-L53) graphQL mutation. This mutation:
* Updates the TestOrder to include the final result and saves the TestOrder
* Creates a new TestEvent entity and saves it in our database
* Sends the patient notification, if email or SMS results are enabled
* Uses the [`TestEventReportingService`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/backend/src/main/java/gov/cdc/usds/simplereport/service/TestEventReportingService.java#L9-L9) to export the new TestEvent to the storage queue as a JSON. 

In environments with a ReportStream integration enabled (production and dev/test, for now) the `TestEventReportingService` is implemented by [`AzureStorageQueueTestEventReportingService`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/backend/src/main/java/gov/cdc/usds/simplereport/service/AzureStorageQueueTestEventReportingService.java#L23-L23). It tries to add a TestEvent to the queue using Azure's `QueueAsyncClient`. 

In non-ReportStream enabled environments, we use a [`NoOpReportingService`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/backend/src/main/java/gov/cdc/usds/simplereport/config/AzureTestEventReportingQueueConfiguration.java#L52-L52) that serializes a TestEvent to JSON but doesn't do any further processing.

## TestEventExport
To serialize the TestEvent as a JSON, we utilize [`TestEventExport`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/backend/src/main/java/gov/cdc/usds/simplereport/api/model/TestEventExport.java#L49-L49). This takes all aspects of a TestEvent (including related data, like a facility's ordering provider information) and serializes it. There's also some special logic here that converts data from our database representation to something ReportStream can ingest, like transforming the patient's ethnicity information from "Hispanic/Non-Hispanic" to "H/N". 

When we send our messages to ReportStream through the function app (more on that in a minute), we do so as a CSV of these serialized JSONs. ReportStream takes our tests and processes them as [HL7](https://en.wikipedia.org/wiki/Health_Level_7) messages, meaning our serialized JSON needs to map to that format. This is why our data needs some manipulation and reformatting before it can be sent. ([See more examples of HL7 messages.](https://blog.interfaceware.com/hl7-message-components/))

## Reading out of the storage queue
This is where things get interesting!

The Azure Function Application we use to process queued messages and send them to ReportStream is the one major SimpleReport component that is **NOT** part of our SpringBoot backend. Instead, it's a separate function, hosted on a separate server in a separate resource, that doesn't interact directly with our application at all. This is because in the early days of SimpleReport, any time the app was down we had to manually collect all the messages that hadn't been sent and re-submit them for processing. This was time-consuming and error-prone, and made cleanup from outages much more difficult. By having the ReportStream submissions go through a separate Function Application, we don't need to worry about tests not being sent for processing if the main app goes down. 

As such, you won't find our Function App code in the usual `/backend` folder - instead, it's hiding in the `/ops` folder underneath [`QueueBatchedReportStreamUploader`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/ops/services/app_functions/report_stream_batched_publisher/functions/QueueBatchedReportStreamUploader#L1-L12). (We technically have two function apps, but this is the one that actually handles processing - the other is for parsing the error messages that ReportStream sends us, and it's disabled at the moment.) 

This folder has three main pieces:
- [`function.json`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/ops/services/app_functions/report_stream_batched_publisher/functions/QueueBatchedReportStreamUploader/function.json#L1-L12), which is just a cron job that runs a script every two minutes
- [`index.ts`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/ops/services/app_functions/report_stream_batched_publisher/functions/QueueBatchedReportStreamUploader/index.ts#L24-L24), which is the script that's run 
- [`lib.ts`](https://github.com/CDCgov/prime-simplereport/blob/72587ba4efdd04a4e7b02e4a19062a64ccd4a4e7/ops/services/app_functions/report_stream_batched_publisher/functions/QueueBatchedReportStreamUploader/lib.ts#L28-L28), which is a helper file that holds some of the logic for dealing with the storage queue

There are also some associated tests for these files.

The function:
- Looks at a set number of messages from the Azure storage queue (this is done as a peek operation, not a pop - so the events are still on the storage queue, they've just been looked at for processing)
- Converts the messages to CSV
- Hits an HTTPS endpoint to initiate the ReportStream upload
- Waits for a response from the endpoint
- After a successful response, dequeues the original messages from the queue so we don't continue to process them (an actual queue pop).

If we get a failure response from ReportStream, we don't take the messages off the queue and they stick around for further processing. (This can be dangerous, as when we received [false 504 responses from the Akamai layer in front of ReportStream in January 2021](https://github.com/usds/prime-simplereport-docs/blob/main/incident_postmortem/02-01-2022-reportstream-upload.md), but it's better than the alternative of users entering tests into SimpleReport and the data never making it to public health departments!)

### Additional information
There are two "batch sizes" used in the function app. One is the `DEQUEUE_BATCH_SIZE` found in `lib.ts`, which is the number of messages we attempt to read off the queue and convert to CSV at once (currently set to 32). The second is the `REPORT_STREAM_BATCH_MAXIMUM`, which is the number of messages we attempt to send to ReportStream at once (currently set to 500). 

We currently send to the ReportStream asynchronous processing endpoint, meaning we get a response quickly but it's not a full picture of what happened to the data (i.e., we don't know upon sending the data if there was a failure to process any of the individual messages, just if ReportStream successfully received our messages). 

# Debugging
For debugging information and Azure links, please see the wiki page [[Debugging the ReportStream Uploader]].

# CI/CD
The function app is updated as part of our normal CI/CD pipeline. The folder is compressed into a zip file and uploaded to Azure in the [rs-batched-publisher-function-releases](https://portal.azure.com/#view/Microsoft_Azure_Storage/ContainerMenuBlade/~/overview/storageAccountId/%2Fsubscriptions%2F7d1e3999-6577-4cd5-b296-f518e5c8e677%2FresourceGroups%2Fprime-simple-report-prod%2Fproviders%2FMicrosoft.Storage%2FstorageAccounts%2Fsimplereportprodapp/path/rs-batched-publisher-function-releases/etag/%220x8D98FF9F5719A7D%22/defaultEncryptionScope/%24account-encryption-key/denyEncryptionScopeOverride~/false/defaultId//publicAccessVal/None) container, inside the `simplereportprodapp` storage account.

This does mean that uploads are occasionally interrupted by a new release. Usually when this happens the upload just stops and the messages will be re-processed on the next attempt.