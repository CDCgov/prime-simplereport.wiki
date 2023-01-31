You can get to the patient experience section of the app in local dev by 
1. Have a database viewing utility like [Postico](https://github.com/CDCgov/prime-simplereport/wiki/Running-outside-of-docker#local-database-manipulation) set up.
1. Create a result locally by starting/ending a test within the relevant screens in the app.
1. Get the internal result id of the result you just created through the database
1. Visit the URL http://localhost:3000/pxp/test-result?plid=INTERNAL-ID-HERE on your local machine and input the date of birth attached to the local user you created.

