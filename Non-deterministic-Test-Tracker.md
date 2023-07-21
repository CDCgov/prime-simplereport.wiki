## Background

SimpleReport engineers recently identified a pain point pertaining to CI/CD: non-deterministic or "flaky" tests.

Non-deterministic tests cannot be guaranteed to behave predictably, and may cause CI/CD failures even if the underlying code is healthy.

Below, please document any such automated tests. Unit tests, integration tests, and end-to-end tests are all relevant to this effort and may all be tracked on this page.

## Tests

### Backend

| File      | Test label | Description
| ----------- | ----------- | ----------- |
| QueueManagementTest.java  |queueOperations_standardUser_successDependsOnFacilityAccess() |`org.springframework.web.client.ResourceAccessException at QueueManagementTest.java:263 > Caused by: org.apache.http.ConnectionClosedException at QueueManagementTest.java:263 > {"time": "2022-06-24 18:33:13.403", "level": "INFO", "source": "o.s.s.c.ThreadPoolTaskScheduler:218", "message": "Shutting down ExecutorService 'taskScheduler'"}`  |
|TestEventExportIntegrationTest | testEventSerialization() | `java.lang.AssertionError at TestEventExportIntegrationTest.java:65` |
|TestResultTest | testResultOperations_standardUser_successDependsOnFacilityAccess() |  `org.springframework.web.client.ResourceAccessException at TestResultTest.java:375 > Caused by: org.apache.http.ConnectionClosedException at TestResultTest.java:375 > {"time": "2022-07-13 15:59:37.890", "level": "INFO", "source": "o.s.s.concurrent.ThreadPoolTaskExecutor:218", "message": "Shutting down ExecutorService 'applicationTaskExecutor'"} > {"time": "2022-07-13 15:59:37.890", "level": "INFO", "source": "o.s.o.j.LocalContainerEntityManagerFactoryBean:651", "message": "Closing JPA EntityManagerFactory for persistence unit 'default'"}`


### Frontend

| File      | Test label | Description
| ----------- | ----------- | ----------- |
| PendingOrganizationsContainer.test.tsx  | organizations loaded › confirm/edit modal acts correctly › submitting an edit › saves information on change      |     TestingLibraryElementError: Unable to find an element with the text: DC Space Camp. This could be because the text is broken up by multiple elements. In this case, you can provide a function for your text matcher to make your matcher more flexible. |
| testQueue/TestTimer.test.tsx | TestTimerWidget › telemetry › tracks a custom event when the timer reaches zero | Timed out in waitForElementToBeRemoved. - await waitForElementToBeRemoved(() => screen.queryByText("0:00")); |
| testQueue/QueueItem.test.tsx | Invalid test date toast appears | Didn't find text elements "Invalid test date" in `expect(await screen.findByText("Invalid test date")).toBeInTheDocument();` |
| Uploads.test.tsx | Uploads > on file upload > server upload failure displays error message | `Expected element with focus: <div class="usa-alert usa-alert--error" role="alert" tabindex="-1"><div class="usa-alert__body"><h3 class="usa-alert__heading">Error: File not accepted</h3><p class="usa-alert__text">There was a server error. Your file has not been accepted.</p></div></div> Received element with focus: <button class="usa-button" data-testid="button" disabled="" type="submit"><span>Upload your CSV</span></button>` This likely requires using `await waitFor` on the `expect(element).toHaveFocus()` |
