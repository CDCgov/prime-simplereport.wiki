# Running the LIVD device sync
## Intro
This page provides a walkthrough and tips on how to run a LIVD device sync in production.

## Tips
- Go through the steps below in a lower environment to confirm it works before trying on prod
- (Highly recommended) Pair with other developers to ensure things look good before performing the sync in prod
- (Highly recommended) Start a Slack thread in the engineering Slack when running a device sync for record keeping
  - other helpful information to post in a thread: # of devices added, # of devices changed/updated

## Steps
1. Hit the following API endpoint `.../api/devices/sync?dryRun=true`
   - As a `curl` command for prod, it would look like:
     ```
      curl --location 'https://www.simplereport.gov/api/devices/sync?dryRun=true' \
      --header 'Authorization: Bearer yourToken'
     ```
   - Or use an API testing tool of your choice
2. Go to Azure with your su account and go to [Application Insights](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/microsoft.insights%2Fcomponents) for the environment you ran the dry run on
   - Go to "Logs"

     <img width="544" alt="Screenshot 2023-10-05 at 16 01 08" src="https://github.com/CDCgov/prime-simplereport/assets/20211771/aaf0f2a3-735c-4d0d-aa59-3ceb18a3c056">

   - Run a new query
     ```
      traces
      | where message contains "device created" or message contains "updating device"
     ```
     
     <img width="949" alt="Screenshot 2023-10-06 at 11 02 59" src="https://github.com/CDCgov/prime-simplereport/assets/20211771/85144f00-068a-42bf-8bfb-c1b6f4acf739">


3. Check some of the devices being updated and created to make sure they look correct. Things to check:
   - cross-reference the [LIVD API](https://prime.cdc.gov/api/metadata/livd)
   - check [metabase](https://www.simplereport.gov/metabase/) for the environment you ran the sync in to ensure devices being created don't already exist
   - check the [blocklist](https://github.com/CDCgov/prime-simplereport/blob/295bb12754a8f740634cd16d7a3442d18f5d0216/backend/src/main/java/gov/cdc/usds/simplereport/service/DeviceTypeSyncService.java#L43) to ensure no devices here are being created
   - a device that is created can be updated in the same sync if they have multiple entries in the LIVD table (i.e. for multiplex devices, or if it has different equipment uids)

4. If the above looks, good hit the following API endpoint `.../api/devices/sync?dryRun=false`
   - As a `curl` command for prod, it would look like:
     ```
      curl --location 'https://www.simplereport.gov/api/devices/sync?dryRun=false' \
      --header 'Authorization: Bearer yourToken'
     ```
   - Or use an API testing tool of your choice
