# Engineering support tasks

In addition to the support tasks done by the CDC service desk, support requests sometimes also need to be handled by SimpleReport engineers. These support requests come in through SimpleReport inbox and are tracked within the internal support spreadsheet. Contact a SimpleReport engineer for access to the later. 

## Moving users

Moving users between organizations is a very frequent request. This usually happens when a user signs up for SimpleReport rather than being added by their administrator. When the admin tries to add them to SimpleReport, they get an error to the effect that the user is already in the system.

To move a user, you'll need the user's name/email address, and either the correct organization name + state or the organization's administrator.

1. Look up the user to be moved in Okta. 
2. Check that their "bad" organization doesn't have any tests recorded in Metabase. If it does, you'll likely want to check in with the user before moving forward, or they'll log into SimpleReport and see that they've lost all their data.
3. If there are no tests recorded, you can proceed. If you have the administrator information, look them up in Okta and check their groups. If you only have the organization name and state, look up the group in Okta Groups (following the pattern "SR-PROD-TENANT:ST-Organization-Name")
4. Once you have the appropriate groups determined, add the original user to the following groups: USER, NO-ACCESS, and whatever seems like the most appropriate facility. (They usually name the bad/duplicate org with the facility name, so you can generally use that as a guide. If you don't have a good guess on the facility, don't add them to any and we'll tell their admin to set their permissions.)
5. Remove the user from their original groups. These orgs will be left hanging in our db, but that's fine.
6. If the user isn't already active, activate them or resend activation email (please mark in sheet if they've been activated or not)

## Changing organization names

Organization names sometimes need to be edited post verification. This process can be done through UI by ghosting into the relevant organization and changing the name in the manage user tab. 

After changing the name, please notify ReportStream in the #prime-reportstream channel of any name changes so they can make the relevant changes on their end.

## Adding/adjusting devices

Requests to add new/adjust existing device types happens whenever facilities have a misalignment between their testing implements and the options within SimpleReport. In order to ensure we're sending correctly labeled/validated data downstream to health departments, we need to ensure the relevant change complies with the CDC-maintained device registry.
1. [Reference the LIVD Publication spreadsheet from the CDC](https://www.cdc.gov/csels/dls/sars-cov-2-livd-codes.html) to make sure we can support the device they’re requesting. Supportted devices are recorded in the 'LOINC Mapping' tab.
1. Ensure the requested device matches exists in the LOINC Mapping tab. If it doesn't, we can't support that device/swab at this time. If it does, proceed to the next step.
1. [Check Metabase](hhttps://prime-simple-report-prod-metabase.azurewebsites.net/question#eyJuYW1lIjpudWxsLCJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJ0eXBlIjoicXVlcnkiLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjV9fSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319) to ensure we haven't already entered the requested device under a different name. If the device exists already under a different name, relay this to the user and make a note to potentially update the device name to aid discoverability. If the device doesn't exist, proceed to the next step. 
1. The LIVD data is the singular source of truth across the PRIME pipeline, so **ensure the data entered in subsequent steps matches exactly, character for character, with the spreadsheet data** for new devices/swabs. Specifically, check that the Manufacturer, Model, LOINC Code*, and SNOMED code all match with what's on the spreadsheet. 
1. Navigate to the super-admin management screen within SimpleReport and to the Manage/Create new device type pages as relevant. Fill out the relevant forms.
    1. For new devices, fill in the "Device name" field in the COMMON_NAME-(TESTING-TYPE) format. Use your best judgement on how to potentially shorten the LIVD Model name into a human-readable device name, but be sure to include the device testing type in parentheses (eg the Abbot BinaxNOW COVID-19 Ag Card antigen device, line 28, is Abbott BinaxNOW (Antigen) in our system).
1. Hit save and verify that the new device/edit has been submitted by checking the device/swab list. Relay the final change to the user.

*There are two LOINC codes in the LIVD spreadsheet. We want the "Test Performed" column for our purposes.

## Running support-related mutations

Updates to certain application details sometimes need to be done manually by running a GraphQL mutation against the production API endpoint. The common ones are documented below. In the case where we get enough requests, we may expose some of them as user functionality. 

### Setup

Before running any of these mutations, you'll need to [download Insomnia](https://insomnia.rest/download) or a similar API testing tool and do some setup to run them against the production application's API endpoints. The setup below is for Insomnia, but similar functionality can be replicated in other tools.
1. On download, create a new request collection to house support-related calls.
1. Within that collection, create and name a new POST request with a GraphQL Query body to run the GraphQL mutations against.
1. Add the application's GraphQL endpoint URL to the field next to the `Send` button. As of 12/31/21, this URL is `https://www.simplereport.gov/api/graphql` 
1.  You'll need to provide a new Bearer token whenever you send new mutations, as SimpleReport re-generates access tokens regularly for security purposes. 
    1. To find an access token, log into an super-admin permissioned account and open up the browser dev tools by right clicking on the page and selecting `Inspect`
    1. Within the dev console, navigate to `Application` and then `Local Storage > https://simplereport.gov` on the left nav bar within the console. Clicking on that entry should populate several tokens the app uses for authentication.
    1. Copy the value from the `access_token` field.
    1. In Insomnia, navigate to the Header tab within the created request environment.
    1. Create a new header line with the `Authorization` field and a value of `Bearer [YOUR-COPIED-API-KEY]` with a space in between. This value is regenerated regularly by SimpleReport, so you'll likely have to repeat this last step each time you send in support mutations.

### Undeleting patients

Patients in facility settings may be deleted accidentally, preventing admins from accessing their test results at a later date when needed. In these cases, we can interact with the patient table to recover those patient entries, allowing their corresponding test events to population in the appropriate places. ** Understand that this information is PII, so proceed with caution. **

1. Ghost into the relevant org and get the accessToken generated **after** ghosting (ie repeat the setup steps from above.) The following steps won't work unless the generated access token matches with the organization the patient needs to be undeleted from.
1. Run the `patients` query with `showDeleted=true`, filtering by the necessary patient identifiers.
1. Recover the patient ID that needs to be undeleted and store it for the next step.
1. Run the `setPatientIsDeleted` with the recovered ID. Verify that the patient's information is populating in the right places.

### Running queries against the production database

In certain edge cases, the need to run direct queries against the production database may arise. Documentation for this process is available in the private docs repo. Have another engineer pair with you on those tasks to prevent any unwanted changes to prod data.

### Useful support mutations/queries

Below is a running list of useful support-related mutations and query. For all of these, you'll need to wrap them in the appropriate tag in the schema field:

```
mutation {
   # your mutation code here
}

query {
   # your query code here
}
```
All relevant ID strings can be found in the corresponding Metabase table or the corresponding query results in the case of PII information.

patients - query to list patient data at the requisite facility. Required inputs are the facility ID we want to filter by, with the return values specified in the corresponding patient object.

```
patients(
	facilityId: "[FACILITY-ID]"
	pageNumber: 0 # note that results will be zero indexed
	pageSize: 20 # or whatever size you want it to be
	showDeleted: true
	){
	id
	facility {
		id
		name
	}
	firstName
	lastName
}
```
setPatientIsDeleted - used to delete/undelete patients. 
```
setPatientIsDeleted(
	id: "[PATIENT-ID]"
        deleted: false) {
		id
		facility {
			id
			name
		}
		firstName
		lastName
		isDeleted
}
```

setUserIsDeleted - used to delete/undelete users. 
```
setUserIsDeleted(
    id: "[USER-ID]"
    deleted: false){
	id
	name {
		firstName
		lastName
	}
	email
    isAdmin
}

```
markFacilityAsDeleted - similar to the above, but for facilities.

```
markFacilityAsDeleted(
    facilityId: "[FACILITY-ID]"
    deleted: true
)
```

updateUser - used to update display details for users (ie their last name). This can't be used to update login information.

```
updateUser(
	id: "[USER-ID]"
	name: {
	firstName: "[FIRST-NAME-TO-SET]"
	middleName: "[MIDDLE-NAME-TO-SET]"
	lastName: "[LAST-NAME-TO-SET]"
	suffix: "[SUFFIX-NAME-TO-SET]"
		}
){
	id
	name {
		firstName
		lastName
	}
	email
    isAdmin
}
```