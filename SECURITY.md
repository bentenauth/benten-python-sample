# Security policy

## Reporting a vulnerability

Please don't open a public issue for a security problem.

Email **support@bententechnologies.com** with "Security" in the subject line, and include:

- what you found and where (file, function, request type or endpoint)
- steps to reproduce it
- what an attacker could do with it

Never include real API keys, tokens or other people's phone numbers in a report. Use placeholders instead.

We'll confirm that we've received your report and keep you updated while we work on a fix. Please give us a chance to fix the problem before you disclose it publicly.

This address also covers problems with the hosted Benten service and the Benten App, not only this client.

## Supported versions

Fixes go to the default branch. If you copied the client file into your project, please compare it with the latest version here before reporting, and update your copy when we publish a fix.

## Using the client safely

- Keep your API key (`bnt_sk_...`) on your server, in an environment variable or a secrets manager. Never commit it or put it in front-end code.
- If a key may have leaked, revoke it and create a new one. A revoked key stops working within an hour.
- Proceed only when `result.approved` is true. Treat a denial, a timeout or a raised error as "not approved".

See the [developer guide](https://www.bententechnologies.com/dev-guide.html) for details.

The Benten team
