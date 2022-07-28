The convention for branch naming on this project is `{firstName}/{ticketNumber}-{short-description}`. This makes it easier for other developers to find your changes.

If you're merging large or complex changes, it is strongly recommended that you smoke test them in a dev environment (e.g. `sr-dev1`), `test`, or `pentest`. This wiki page ([[Deploy]]) provides more information about how to deploy your changes.

These three environments are roughly the same, with small configuration changes between each. This wiki page ([[Cloud Environments]]) provides more information about the different environments,

For all changes, please ensure the PR checklist is completed before sending out for review. If you're making UI changes, make sure to screenshot and get approval from a designer or product manager, in addition to engineers.

We require two reviewers per changeset, and you cannot merge until all commits have been reviewed.