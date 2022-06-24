# TL;DR
* TestOrders are mutable and TestEvents are immutable.
* TestEvents are reported to ReportStream and TestOrders are not.
* They are cyclically referenced, such that TestOrder has a referenced TestEvent and TestEvent has a referenced TestOrder.
* They contain a good deal of duplicate information, including patient, organization, facility, device, results, and correction status. See [`BaseTestInfo`](https://github.com/CDCgov/prime-simplereport/blob/3ac33b5d1c47d5f0d3ba814ddf21e5d9a677c1d9/backend/src/main/java/gov/cdc/usds/simplereport/db/model/BaseTestInfo.java) for a full list.
* For corrections and mutations, the original TestOrder is altered but a new TestEvent is created.
* Test results used to be stored as a column on both TestOrder and TestEvent. Nowadays, there's a separate Result table that includes references to both the TestEvent and TestOrder, as well as the actual result and disease information.
* A TestOrder gets created as soon as a patient is added to the queue. The TestEvent is only created once the queue item is submitted.

# Coming soon - the "R" in TL;DR