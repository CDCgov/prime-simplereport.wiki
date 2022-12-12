## What is this?

Our service credentials are used in our automated pipelines; without these credentials, our Azure logins and our Terraform initializations will fail.

## Where to get them

To get new service principal credentials, ask our team leads for help getting into contact with an admin that can generate these credentials, and reach out to the `proj-cdc-prime-devops` slack channel for support.

## Where do I put these?

To update the service principle credentials, update the `AZURE_CREDENTIALS` secret in our Github actions.