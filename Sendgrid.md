# SendGrid
## About
SendGrid is a cloud-based SMTP provider that allows us to send emails in our app.

We use SendGrid to send emails for test results or when a patient bulk upload has successfully completed.

## Enabling SendGrid in Envs
By default, many of the lower environments have SendGrid turned off. To turn on SendGrid in the lower environments for testing purposes, do the following:

1. In [`backend/src/main/resources/`](https://github.com/CDCgov/prime-simplereport/tree/main/backend/src/main/resources) edit the `yaml` file for the environment you are hoping to enable SendGrid. (For example, if you wanted to enable SendGrid on `dev5` you would edit the `application-azure-dev5.yaml` file.

1. In the file, set `sendgrid` `enabled` value to `true`.

1. Deploy the change, to the lower environment of your choice.

1. Be sure to turn off SendGrid once you are done testing. [Example here](https://github.com/CDCgov/prime-simplereport/pull/4852/commits/1a7848af967c1846cce67d354163d040aa049a8f) of how that is done.

## Looking for something else?
- If you were looking for how to setup sending emails locally, see [MailHog](https://github.com/CDCgov/prime-simplereport/wiki/MailHog).

- If you were looking for how our app sends SMS messages, see [Twilio](https://github.com/CDCgov/prime-simplereport/wiki/Twilio).