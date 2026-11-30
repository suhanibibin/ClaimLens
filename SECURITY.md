# Security Policy

ClaimLens processes health and insurance documents, so security and privacy issues are taken seriously.

## Reporting a vulnerability

**Please do not open a public issue.** Report it privately through GitHub instead:

1. Go to the repository's **Security** tab.
2. Click **Report a vulnerability**.
3. Describe the issue, how to reproduce it, and its possible impact.

Only the maintainer can see private reports. You should get a response within 7 days.

## What to report

- Ways that uploaded documents, extracted data or reports could be exposed, kept longer than intended, or leaked into logs
- Ways to get the API key or reach the Anthropic API through the app
- Upload validation bypasses (unsafe file types, size or page limit bypasses)
- Any real personal or claim data accidentally committed to this repository

## Supported versions

ClaimLens is in early development. Only the latest code on `main` is supported.
