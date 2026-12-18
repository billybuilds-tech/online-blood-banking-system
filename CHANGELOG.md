# Changelog

## 2026-12-19: Dependency updates

- Fix all 22 Dependabot alerts, one of them critical. The frontend now uses Vite 8.3.8, React Router
  7.18.7 and DOMPurify 3.5.1 (through jsPDF). The server uses Nodemailer 10.1.7 and
  serialize-javascript 7.1.5, with body-parser 1.20.9, qs 6.16.2, semver 7.8.6 and ip-address 10.7.7
  underneath. None of them moved to a new major version, and each release was at least two weeks old.

Validation: lint, build and the 38 unit checks passed. All 72 API checks and the 10 browser security
checks passed against a local MariaDB 10.4, and `npm audit` finds nothing in either package.

## 2026-12-08: Plainer documentation

- Rewrote the README, this changelog and the security notes in plainer words. No code changed.

Validation: lint, build and the 38 unit checks passed.

## 2026-10-29: Online hosting

- Serve the built frontend from the API when `SERVE_CLIENT=1`. Hashed assets get long caching, pages
  and the service worker get `no-cache`, and app routes outside `/api` are served too.
- Connect to hosted MySQL over verified TLS with `DB_SSL_CA`.
- Keep `NOW()` and `TIMESTAMP` values in Tanzanian time with `DB_TIME_ZONE` on UTC servers.
- Give hosted connections the XAMPP SQL mode with `DB_SQL_MODE`, because Aiven defaults to ANSI
  modes (`ANSI_QUOTES`, `PIPES_AS_CONCAT`, `ONLY_FULL_GROUP_BY`).
- Add a Render Blueprint (`render.yaml`) that creates the tables and runs migrations on each start.

Validation: lint, build and the 38 unit checks passed. I ran the system in production mode (Secure
cookies, CSP, `SERVE_CLIENT=1`) against a throwaway copy of the local database. In Edge it served the
home page and the manager, blood bank, donor and recipient dashboards with no page errors or blocked
resources. The copy kept every row count and stock total, and I dropped it afterwards. All 72 API
checks also passed against Aiven MySQL 8.4 with `DB_TIME_ZONE` and `DB_SQL_MODE` set.

## 2026-10-10: Security recommendations and Snyk findings

- Fix all 41 Snyk code findings, without ignoring any or excluding application source.
- Upgrade the vulnerable PDF dependencies and use patched mail and rate-limit libraries.
- Move browser sessions to HttpOnly cookies with signed-cookie CSRF protection.
- Add server logout, session-version revocation, strict JWT algorithms and claims, and stream expiry.
- Add rate limits on authentication, security headers and no-store private API responses.
- Enforce bcrypt's byte limit and stronger manager passwords, and remove public password fallbacks.
- Generate private demo and test credentials, and refuse demo seeding in production.
- Validate notification IDs, serialize events safely and protect certificate and card downloads.
- Reject malformed input types, and encode validated phone links while still accepting valid local
  formats.
- Stop logging confidential email contents and reset links, and require SMTP TLS in production.
- Add isolated API, load and browser test environments, and a safe Windows setup with locked
  dependencies.
- Upgrade the local session schema and replace 44 published demo passwords, keeping the custom
  manager password, all record counts and stock totals.
- Document the configuration changes and checks in [SECURITY.md](docs/SECURITY.md).

Validation: Snyk Code reported zero findings and zero ignores. Both Snyk dependency scans and the npm
audits were clean. All 38 unit checks, 72 API checks and 10 browser checks passed, and so did lint
and build. The 400-request load check had zero failures. The tests used throwaway databases and never
sent real email. Snyk Secrets is still disabled (HTTP 403).

## 2026-10-08

### Project documentation

- Added my GitHub profile to the README.
- Wrote down how documentation and commit attribution should be handled in future updates.

### Tanzanian mobile number validation

Registration and profile forms used to accept invalid numbers such as `00000000`. The doctor phone
check allowed any country code, and courier phone numbers were not checked at all. All these fields
now use the same rules in React and in the Express API.

- Accept local mobile numbers of exactly 10 digits that start with `06` or `07`.
- Accept the international forms that start with `+2556` or `+2557`.
- Allow spaces and hyphens, and save accepted numbers in the standard `+255` format.
- Reject wrong prefixes, country codes, lengths and non-string values before saving.
- Show the validation messages in English or Swahili.
- Leave existing records as they are. The new format applies to new registrations and updates.

For example, `0612345678` becomes `+255612345678`, and `0712 345 678` becomes `+255712345678`. This
checks the format only. It can't tell whether the number belongs to the person.

### Validation

- 28 unit tests passed, including the accepted formats and malformed inputs.
- 64 API tests passed, including registration for all three roles, profile updates, doctors' numbers
  and courier dispatches.
- The production build and lint passed.
- 120 browser phone checks passed across all four forms at desktop (1440 px) and mobile (390 px)
  widths, with no JavaScript errors.
