# Security review, 2026-10-10

Snyk, connected to the `billybuilds-tech` organization, reported 41 code findings: 20 high, 7 medium
and 14 low. All of them were fixed, with no issue ignored and no application source excluded from the
scan. Local credentials, scan outputs and test artifacts stay out of version control.

| Finding group | Count | Changes |
| --- | ---: | --- |
| Server and DOM XSS | 18 | Validate numeric notification IDs; serialize stream data safely; escape exported HTML; use protected downloads and validated telephone links. |
| Fixed passwords and secrets, including fixtures and labels | 19 | Generate private demo and test credentials; remove password fallbacks; use HttpOnly browser sessions; make language labels and preference names clearly non-sensitive. |
| Input types | 3 | Check that values are strings before trimming or splitting them; reject malformed search and month values. |
| Timer code injection | 1 | Pass explicit functions to the polling timers. |

## Other account protections

- Accept only HS256 tokens with well-formed claims that expire, and reload each user's role and
  status from the database.
- Use session versions so that logout, a password change or a reset also revokes tokens issued in
  the same second.
- Close notification streams when the token expires, the account status changes or the session is
  revoked.
- Require signed-cookie CSRF tokens and JSON writes, and reject browser origins that aren't trusted.
- Limit login attempts and tell the client when it can try again.
- Reject passwords longer than bcrypt's byte limit, and require stronger manager credentials.
- Turn off file and URL access in the mailer, require SMTP TLS in production, and stop logging
  confidential mail.
- Send security and no-store headers, and have the API listen on localhost only by default.
- Upgrade jsPDF to 4.2.1, Nodemailer to 10.0.16 and express-rate-limit to 8.7.1.
- Keep test setup and cleanup inside throwaway `obbs_test*` databases.

## Checks

- Snyk Code, ignored issues included: zero findings and zero ignores.
- Snyk dependency scans, development packages included: both npm projects clean.
- npm audit in the root and in `server`: zero vulnerabilities.
- 38 unit and security checks and 72 API and security checks passed.
- 10 browser checks passed: cookie login and reload, CSRF recovery, password changes, donor views on
  desktop and mobile, escaped certificate and card downloads, server logout and PDF export.
- Load test: 25 concurrent clients, 400 requests, zero failures.
- Lint and the production build passed.

All API, browser and load fixtures used throwaway databases and private generated credentials, and
no real email was sent. The raw Snyk reports are in `.local/snyk-review/`.

## Existing local installation

The existing local `obbs` database got the new `users.session_version` column, and nothing was
removed. All 44 demo accounts that still had the published password got new random credentials in
`.local/demo-credentials.json`. The custom manager password was kept. Counts for users,
appointments, donations, stock, bags, requests, transfers, notifications and campaigns were the same
before and after, and so was the total number of stock units. No clinical rule changed.

The Windows setup creates a lasting random session secret and a new manager password only when
`server/.env` does not exist yet. Existing manager accounts are kept, and `ADMIN_PASSWORD` is used
only when you run the create or reset command yourself. A manual upgrade must run
`npm run db:migrate` before starting the new API.

Snyk Secrets is disabled for this organization. Its scan returned HTTP 403 (`SNYK-CLI-0016`), so this
review claims no Secrets scan. The local test fixtures did not cover HTTPS hosting or real SMTP
delivery.
