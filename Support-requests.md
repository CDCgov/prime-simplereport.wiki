**How to move users**

Moving users between organizations is a very frequent request. This usually happens when a user signs up for SimpleReport rather than being added by their administrator. When the admin tries to add them to SimpleReport, they get an error to the effect that the user is already in the system.

To move a user, you'll need the user's name/email address, and either the correct organization name + state or the organization's administrator.

1. Look up the user to be moved in Okta. 
2. Check that their "bad" organization doesn't have any tests recorded in Metabase. If it does, you'll likely want to check in with the user before moving forward, or they'll log into SimpleReport and see that they've lost all their data.
3. If there are no tests recorded, you can proceed. If you have the administrator information, look them up in Okta and check their groups. If you only have the organization name and state, look up the group in Okta Groups (following the pattern "SR-PROD-TENANT:ST-Organization-Name")
4. Once you have the appropriate groups determined, add the original user to the following groups: USER, NO-ACCESS, and whatever seems like the most appropriate facility. (They usually name the bad/duplicate org with the facility name, so you can generally use that as a guide. If you don't have a good guess on the facility, don't add them to any and we'll tell their admin to set their permissions.)
5. Remove the user from their original groups. These orgs will be left hanging in our db, but that's fine.
6. If the user isn't already active, activate them or resend activation email (please mark in sheet if they've been activated or not)

**How to add/adjust devices**

Requests to add new/adjust existing device types happens whenever facilities have a misalignment between their testing implements and the options within SimpleReport. In order to ensure we're sending correctly labeled/validated data downstream to health departments, we need to ensure the relevant change complies with the CDC-maintained device registry.
1. Have the user provide the manufacturer, model type, swab (SNOMED) code, and testing (LOINC) code for the device they wish to add.
1. [Reference the LIVD Publication spreadsheet from the CDC](https://www.cdc.gov/csels/dls/sars-cov-2-livd-codes.html) to make sure we can support the device they’re requesting. Support devices are recorded in the 'LOINC Mapping' tab.
1. Ensure the provided information matches with the recorded information in the LOINC Mapping tab. If the provided information doesn't match, we can't support that device/swab at this time. If it does, proceed to the next step.
1. [Check Metabase](hhttps://prime-simple-report-prod-metabase.azurewebsites.net/question#eyJuYW1lIjpudWxsLCJkYXRhc2V0X3F1ZXJ5Ijp7ImRhdGFiYXNlIjoyLCJ0eXBlIjoicXVlcnkiLCJxdWVyeSI6eyJzb3VyY2UtdGFibGUiOjV9fSwiZGlzcGxheSI6InRhYmxlIiwidmlzdWFsaXphdGlvbl9zZXR0aW5ncyI6e319) to ensure we haven't already entered the requested device under a different name. If the device exists already under a different name, relay this to the user and make a note to potentially update the device name to aid discoverability. If the device doesn't exist, proceed to the next step. 
1. The LIVD data is the singular source of truth across the PRIME pipeline, so **ensure the data entered in subsequent steps matches exactly, character for character, with the spreadsheet data** for new devices/swabs. Specifically, check that the Manufacturer, Model, LOINC Code, and SNOMED code all match with what's on the spreadsheet.
1. Navigate to the super-admin management screen within SimpleReport and to the Manage/Create new device type pages as relevant. Fill out the relevant forms.
    1. For new devices, fill in the "Device name" field in the COMMON_NAME-(TESTING-TYPE) format. Use your best judgement on how to potentially shorten the LIVD Model name into a human-readable device name, but be sure to include the device testing type in parentheses (eg the Abbot BinaxNOW COVID-19 Ag Card antigen device, line 28, is Abbott BinaxNOW (Antigen) in our system).
1. Hit save and verify that the new device/edit has been submitted by checking the device/swab list. Relay the final change to the user.

