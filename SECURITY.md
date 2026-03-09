# Security Policy

## Scope

Greek Modes Piano Laboratory is a client-side HTML application with no server, no database, no authentication, and no user data collection.

It loads three external libraries from `cdnjs.cloudflare.com`:
- React 18.2.0
- ReactDOM 18.2.0
- Babel Standalone 7.23.2

No other external connections are made. No data leaves the browser.

## What we commit to

- **No tracking.** No analytics, no cookies, no telemetry. Ever.
- **No data collection.** This tool runs entirely in your browser. We don't know who you are and we don't want to.
- **No secrets in the repo.** This project has no API keys, tokens, credentials, or environment variables. If one ever appears in a commit, treat it as a security incident.

## Reporting a vulnerability

If you find a security issue — even in a project this simple — we want to hear about it.

Email: **security@bitagoralabs.com**

Or open a GitHub issue if the vulnerability is not sensitive.

We'll acknowledge receipt within 48 hours and provide a timeline for resolution.

## CDN integrity

Future versions will add Subresource Integrity (SRI) hashes to the CDN script tags to prevent tampering. Until then, the CDN URLs point to versioned, immutable files on Cloudflare's public CDN.

---

**bitagoralabs** — we ship tools that respect the people who use them.
