# Online Blood Banking System

Final Year Project, BSc Information Technology, Institute of Finance Management (2025/2026).

A web platform that connects donors, recipients, blood banks and the Blood Bank Manager (the admin).
It has a React 19 and Vite frontend, a Node.js/Express REST API and a MySQL database.

Maintained by [Billy Patrick](https://github.com/billybuilds-tech).

## Features

- Dashboards for donors, recipients, blood banks and the manager, each showing what that role can do.
- Donation appointments, donor screening, campaigns and donation history.
- Blood bag tracking, expiry alerts and first-expiry-first-out stock allocation.
- Hospital blood requests confirmed with the doctor, and delivery tracking.
- Transfers between banks, donor appeals and real-time notifications.
- English and Swahili interfaces. Phone numbers are checked by the same rules in the browser and on the server.

[CHANGELOG.md](CHANGELOG.md) lists each update and how it was tested.

## Account and data security

Browser sessions use HttpOnly cookies, and no bearer token is kept in localStorage. In production
the cookies are marked Secure. Logging out, changing a password or resetting it ends the earlier
sessions, using a session version stored in the database. Browsers that saved a token before this
change have to log in again. A logged-in event stream closes when its session expires or is revoked.

Every API write must send a JSON body with a JSON content type, plus an `X-CSRF-Token` from
`/api/csrf-token` together with its signed cookie. The browser app gets the token itself, and if the
server rejects it, the app fetches a new one and tries once more. Clients that use bearer tokens still
work, and they need the CSRF token too. Login, registration and password reset limit repeated
attempts. Private API replies carry `Cache-Control: no-store` and security headers.

Passwords are limited to 72 UTF-8 bytes, because bcrypt ignores anything past that. In production the
API will not start with a missing, sample or short session secret. Set a random `JWT_SECRET` of at
least 32 bytes, `NODE_ENV=production`, HTTPS, the correct `CLIENT_ORIGIN` and SMTP with TLS. By
default the API listens on localhost only, for use behind a reverse proxy. Set `TRUST_PROXY=1` only
when a trusted proxy sits in front of it. Password reset links and notification contents never go
into the logs.

A Snyk review on 2026-10-10 found 41 code issues. All of them were fixed, none were ignored, and the
vulnerable PDF library was upgraded. [SECURITY.md](docs/SECURITY.md) covers the checks, how to rotate
the local credentials, and the Snyk Secrets feature, which was not available.

## Requirements

- Node.js 22.12 or newer (https://nodejs.org)
- MySQL 8 or MariaDB. XAMPP works: start MySQL in the XAMPP Control Panel.

## Quick start (Windows + XAMPP)

Double-click `start.bat`. It starts MySQL. On the first run it also installs the dependencies,
prepares the database and writes private random credentials to a new `server/.env`. Then it starts
the API and the frontend, each in its own window, and opens http://localhost:5173. Close the two
windows to stop the system.

Dependencies are installed from the committed lockfiles. Close the API and frontend windows before
you update them. `start.bat` keeps the existing database records and the manager's existing password.

## Manual setup

```bash
# 1. Backend
cd server
npm install
copy .env.example .env        # set DB_PASSWORD, a random JWT_SECRET and a private ADMIN_PASSWORD
npm run db:init               # creates the database and its tables
npm run create-admin          # creates the Blood Bank Manager account from .env
npm run seed:demo             # optional: demo banks, donors, recipient and stock
npm run seed:history          # optional: a year of demo history for the charts (after seed:demo)
npm run dev                   # API on http://localhost:5000

# 2. Frontend (new terminal, project root)
npm install
npm run dev                   # open http://localhost:5173
```

There is no default manager password. A fresh Windows setup generates a private `ADMIN_PASSWORD` in
`server/.env`. For a manual setup, pick a password of at least 12 characters with letters and
numbers. `npm run create-admin` creates the account. If the manager already exists, it resets that
password on purpose and ends the manager's older sessions.

- Email: `manager@obbs.local`
- Password: the private `ADMIN_PASSWORD` used when the account was created

After `npm run seed:demo`, the demo accounts have private generated passwords, saved in
`.local/demo-credentials.json` (a file git ignores): `muhimbili@demo.local`, `dodoma@demo.local`,
`bugando@demo.local` (banks), `asha@demo.local`, `joseph@demo.local`, `neema@demo.local` (donors) and
`hassan@demo.local` (recipient). The demo seeders will not run in production mode, and they keep any
password that was changed by hand.

The local security update replaced the published demo passwords of 44 accounts and removed no users,
stock, donations, requests or notifications. It kept your own manager password. The new password in
`.env` is used only when you create or reset that account yourself.

## Hosting (Render + Aiven)

The online copy is one free Render web service, set up in `render.yaml`. The API also serves the built
frontend (`SERVE_CLIENT=1`), so the pages and `/api` share one HTTPS address. The database is a free
Aiven MySQL service, reached over TLS.

1. Create a free MySQL service on Aiven and download its CA certificate.
2. In Render choose **New → Blueprint**, select this repository and enter the Aiven host, port,
   user, password and the full CA certificate (`DB_SSL_CA`). Render generates `JWT_SECRET`.
3. Every start creates any missing tables (`init-db.js`) and applies the migrations (`migrate.js`)
   before the API starts. The health check is `/api/health`.
4. Add the custom domain in Render and list every public address in `CLIENT_ORIGIN`.

`TZ=Africa/Dar_es_Salaam` and `DB_TIME_ZONE=+03:00` keep dates and `NOW()` in Tanzanian time on
servers that run on UTC. Aiven uses ANSI SQL modes by default, so `DB_SQL_MODE` gives every
connection the SQL mode of the XAMPP server the system was tested on. A free Render service sleeps
after 15 minutes without visits; an uptime monitor that opens `/api/health` every few minutes keeps
the demo awake. The hosted copy has no SMTP account, so notifications appear only inside the system.

## Tests (Chapter 5)

```bash
cd server
npm run test:unit    # 38 business-rule, phone and security checks (no database needed)
npm run test:api     # 72 API/security checks in an automatically created disposable database
npm run test:load    # Table 5.2: 25 concurrent users x 4 rounds x 4 calls = 400 requests

# Project root
npm run test:security-ui # browser sessions, CSRF recovery and safe downloads
```

The API, load and browser checks each create a throwaway `obbs_test_*` database, random manager
credentials and their own API. When they finish, they stop their processes and drop that database.
They never use the main manager account and never send real emails. `clean:test` refuses ordinary
database names; it can clean an `obbs_test*` database that you set in the configuration.

After pulling a newer version of the code, run `npm run db:migrate` in `server`. It adds any new
database columns without losing data. `start.bat` does this for you.

## Home, login and registration pages

Phone fields accept Tanzanian mobile numbers only: `06XXXXXXXX`, `07XXXXXXXX`, `+2556XXXXXXXX` or
`+2557XXXXXXXX`. Spaces and hyphens are allowed to make a number easier to read, and the API saves
valid numbers in `+255` format. The same check applies to registration, profile updates, doctors'
numbers and couriers' numbers, in the browser and on the server. The shared rules live in
`shared/phone.js`. Numbers saved earlier are not rewritten.

The home page starts with photos of blood donation that fade into each other behind the heading.
Below them come the system in numbers (blood banks, registered donors, verified donations, campaigns
to come), the upcoming campaigns, how donation works in four steps, what the system does, who it is
for, and a call to register. The page shows no blood stock, because stock levels are confidential
(see "Blood stock is confidential" below).

The photos are openly licensed photos of blood donation in Africa from Wikimedia Commons (CC0 and
CC BY-SA 4.0). Each photo shows its author and licence, and so does the footer, as the licences
require. I found no openly licensed photos of blood donation in Tanzania. To use Tanzanian photos
(taken at your own blood drive with the consent of the people in them, or photos the National Blood
Transfusion Service lets you use), put the files in `public/images/hero/` and list them with their
credit in `src/heroPhotos.js`.

The login, registration and password pages have a red panel beside the form with short messages about
blood donation that change every few seconds. The login page greets the user by the time of day. The
logo, a drop of blood with a heartbeat line, is drawn in `src/components/Logo.jsx` and
`public/favicon.svg`.

## Installing as an app (PWA)

The system can be installed like an app, with its own icon and window, without an app store. In
Chrome or Edge press Install app (in the home page header or the side menu) or the install icon in the
address bar. On a phone, use Add to Home screen. `public/manifest.webmanifest` describes the app, and
the service worker `public/sw.js` keeps a copy of the pages so the app opens without a connection.
API data is never stored offline. Browsers only install from `localhost` or an HTTPS address, so a
phone can install it once the system is hosted with HTTPS.

## Pages after login

Every page after login has a side menu on the left. It lists the sections for the user's role (for a
blood bank: Overview, Stock, Donations, Blood requests, Inter-bank, Donor appeals, Transactions),
then Profile, Notifications and Log out. A number beside an item shows what is waiting: pending
requests, open bookings or unread notifications. Each section has its own address, such as
`/dashboard/stock`, so the browser's Back button and a page refresh keep the user in place. Below
960 px wide (tablets and phones), the menu hides behind the ☰ button and slides in over the page.

## Project structure

```
server/
  schema.sql             14 tables: users, appointments, donations, blood_stock,
                         blood_requests, inter_bank_requests, blood_units, notifications,
                         deferrals, donor_appeals, appeal_recipients, campaigns, password_resets, audit_log
  config.js              connection settings and blood-banking rule values (Section 4.5)
  db.js                  connection pool and transaction helper
  middleware/auth.js     JWT check and role-based access control
  utils/rules.js         compatibility table, eligibility, expiry dates
  utils/screening.js     health questions, donation-day checks, deferral reasons
  utils/appeals.js       who receives a donor appeal
  utils/recognition.js   donor number and badges
  utils/audit.js         audit log: the recorded actions and their wording
  utils/mailer.js        sends through SMTP without logging private message contents or reset links
  utils/emailOutbox.js   sends email copies of notifications, in each user's language, with retries
  utils/reminders.js     "you can donate again" reminders (run hourly by index.js)
  utils/stock.js         blood bags: add, issue first-expiry-first-out (row lock), transfer,
                         discard, hourly expiry check, low-stock alert
  routes/                auth, users, stock, appointments, donations, donors, appeals,
                         blood-requests, inter-bank-requests, notifications, reports
  tests/                 unit, API and load tests
src/
  pages/donor/           Donor module
  pages/recipient/       Recipient module
  pages/bank/            Blood Bank module (incl. donation-day check, donor appeals)
  pages/manager/         Blood Bank Manager (admin) module
  components/            layout with side menu, live notification bell, charts, stock grid, donor card
  heroPhotos.js          the home-page photos and their credits
  nav.jsx                each role's menu sections (opened at /dashboard/<section>)
  notifications.jsx      one notification list and real-time stream for the whole page
  utils/certificate.js   downloadable HTML donation certificate
  utils/donorCard.js     printable donor card
  utils/report.js        monthly PDF report (jsPDF)
  i18n.jsx, locales/     language switch and Swahili translations
```

## Main API endpoints (Table 4.4)

| Method | Endpoint | Role |
|---|---|---|
| GET | /api/public/summary | Public (home-page counts: banks, donors, donations, campaigns to come; no stock) |
| POST | /api/auth/register, /api/auth/login | Public |
| POST | /api/auth/forgot-password, /api/auth/reset-password | Public |
| GET/PUT | /api/auth/me | Any logged-in user |
| GET | /api/users | Depends on role |
| PATCH/DELETE | /api/users/:id/status, /api/users/:id | Blood Bank Manager |
| GET | /api/stock?bankId= | Blood bank (own stock only) / manager (every bank) |
| POST | /api/stock | Blood bank (receives bags) |
| GET | /api/stock/units?status=&bloodType= | Blood bank (own bags) / manager |
| PATCH | /api/stock/units/:id/discard | Blood bank |
| GET/POST | /api/appointments | Donor (book) |
| GET | /api/appointments/screening | Any logged-in user (health questions and limits) |
| PATCH | /api/appointments/:id/status | Blood bank (approve, complete after health check, defer, reject) |
| GET | /api/donations | Donor / bank / manager |
| GET/POST | /api/blood-requests | Recipient or donor (request for a patient in hospital, with the doctor's details) |
| PATCH | /api/blood-requests/:id/status | Blood bank (approving needs `confirmed_with`: who at the hospital confirmed) |
| PATCH | /api/blood-requests/:id/delivery | Blood bank (ready, dispatched, received); requester (received) |
| GET/POST/PATCH | /api/inter-bank-requests | Blood bank |
| GET/POST/PATCH | /api/notifications | All / manager sends |
| GET | /api/notifications/email | Any logged-in user (is email set up?); the manager also sees counts |
| POST | /api/notifications/email/test | Blood Bank Manager (send a test email) |
| GET | /api/notifications/stream | Any logged-in user (Server-Sent Events) |
| GET | /api/reports/summary?month=YYYY-MM | Blood Bank Manager |
| GET/POST | /api/appeals | Blood bank sends; donor sees appeals sent to them |
| PATCH | /api/appeals/:id/close | Blood bank |
| GET/POST | /api/campaigns | Blood bank plans; donor sees campaigns to come; manager sees all |
| PATCH | /api/campaigns/:id/cancel | Blood bank |
| GET | /api/public/campaigns | Public (campaigns to come, for the home page) |
| GET | /api/donors/card | Donor |
| POST | /api/reports/reminders | Blood Bank Manager (run reminders now) |
| POST | /api/reports/expiry-check | Blood Bank Manager (run the expiry check now) |
| GET | /api/audit?category=&from=&to=&search=&userId=&before= | Blood Bank Manager (audit log) |
| GET | /api/reports/trends?from=YYYY-MM&to=YYYY-MM&bankId= | Blood Bank Manager (statistics) |

## Rule values

They are all set in one place, `server/config.js`: donors aged 18 to 65, 90 days between donations,
a 35-day shelf life, an expiry warning 3 days before, and a low-stock alert below 5 units. These are
prototype values and must be checked against NBTS guidance.

### Blood stock is confidential

Only blood banks and the manager see stock levels:

- A blood bank sees only its own stock and bags (menu *Stock*). Asking for another bank's stock gets
  a `403`.
- The Blood Bank Manager sees the stock of every approved bank (menu *Blood stock*): a table of banks
  by blood group with totals, the groups below the low-stock level in red, and bags that expire soon.
  Choosing a bank shows its usable bags, read only.
- Donors and recipients see no stock. Their *Blood banks* page lists the approved banks with region,
  address and phone, the user's own region first, and a *Request blood here* button that opens the
  request form with that bank already chosen. The bank checks its stock and answers the request.
- The home page and `/api/public/summary` give only counts (banks, donors, donations, campaigns).

The server enforces this with `requireRole` on `GET /api/stock` and `/api/stock/units`; hiding the
menu item is only for convenience. Test TC61 checks it for each role.

### Bag-by-bag stock and expiry (Recommendation 7)

Stock is tracked bag by bag in `blood_units`. Each bag has a number (`OBBS-U-000123`), its collection
and expiry dates, and where it came from: a verified donation (linked to the donor), blood received
from outside, or the opening stock recorded when bag tracking started. `blood_stock.units` holds the
count of a bank's usable bags of each group.

- An approved request or transfer takes the bags that expire first (first expiry, first out). The
  bag numbers are recorded on the request, so every bag can be traced from donor to patient.
- Expired bags leave the stock by themselves. The server checks every hour, the manager can run the
  check at once with `POST /api/reports/expiry-check`, and a bag past its expiry date is never issued.
- The bank gets one warning when bags will expire within 3 days, so it can issue them first or offer
  them to another bank.
- A transfer moves the bags themselves, with their numbers and expiry dates.
- Discarding a bag (damaged, storage temperature not kept, missing at a count, other) needs a reason
  and removes it from stock.
- When a bag from a donation is issued, the donor is told that their blood is helping a patient,
  without saying who.

### Email notifications

When an email account is set in `server/.env`, every notification also goes to the user's email:
account approvals, bookings and their results, blood requests and decisions, appeals, expiry and
low-stock warnings, reminders, security notices, and the manager's messages sent *in the system and
by email*. Each email is in the language the user last used in the system, with a button that opens
it. Users can turn email copies off under *My profile → Email notifications*. Password reset links
still go out by SMTP when the copies are off.

Emails wait in the database (`notifications.email_status`), so none is lost when the API restarts or
the email server can't be reached. A failed email is tried again after 5, 10, 15 and 20 minutes,
then marked *failed*. The system never sends to the addresses of demonstration and test accounts
(`.local`, `.test`, `example.com`), and never logs confidential message contents.

To connect Gmail (free, about 500 emails a day):

1. Turn on 2-Step Verification for the Google account, then create an app password
   (Google Account → Security → 2-Step Verification → App passwords).
2. In `server/.env` set:
   ```
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=yourname@gmail.com
   SMTP_PASSWORD=the 16-letter app password
   SMTP_FROM=Online Blood Banking System <yourname@gmail.com>
   ```
3. Restart the API. The manager's *Send notification* page shows the email gateway and how many emails
   were sent, are waiting or failed, and it can send a test email.

Any other SMTP service (Brevo, Outlook, a university mail server) works the same way.

### Forgotten password

*Forgot your password?* on the login page asks for the account's email. The server sends a link that
works once, for 30 minutes (`/reset-password?token=…`), and stores only a SHA-256 hash of the token.
The reply is the same whether or not the email has an account, and an account gets at most one link
every 2 minutes. After a reset, every session opened before it ends, the user gets a security notice,
and both steps go into the audit log. Changing the password on the profile page also ends the
account's other sessions.

The link is emailed through the account set in `server/.env` (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`,
`SMTP_PASSWORD`, `SMTP_FROM`; for Gmail use `smtp.gmail.com`, port 587 and an app password). The link
only arrives when SMTP is configured, during development too. Reset links and private email contents
are never printed in the API window.

### Statistics for the manager (Recommendation 2)

The manager's Statistics page covers a range of up to 24 months, for all banks or one. It shows
verified donations per month (standard and low volume), blood requests per month by outcome, units
requested and issued by blood group, and the bags leaving stock each month (issued, expired,
discarded). It also gives the approval rate, the average time to answer a request and the share of
bags wasted. Days of supply divides each group's current stock by the units issued per day over the
last 30 days; below 3 days is critical and below 7 is low (prototype thresholds). The charts are
plain SVG, so no chart library is downloaded.

The monthly PDF report (*Reports → Download PDF*) ends with a page of the same charts, drawn with
jsPDF: current stock by blood group against the low-stock level, days of supply, and the trends of
the 12 months up to the report's month.

`npm run seed:history` fills the demo banks with a year of demonstration history (30 demo donors,
about one request a day, bags issued first-expiry-first-out) so the charts have something to show.
It is made-up data for demonstrations and must not be reported as research results.

### Blood donation campaigns

The National Blood Transfusion Service collects much of its blood at schools, places of worship and
workplaces, so a blood bank can plan a campaign with a title, venue, region, date, hours and a
target in units. Donors in that region who could donate on the day are invited straight away. Donors
see upcoming campaigns (their own region first, with a reminder on the overview) and register with
the usual health questions and eligibility checks. Registering books an appointment for that day,
approved at once, and on the day the bank checks each donor's health under *Donations* as usual. The
bank sees each campaign's registrations, the units collected against the target, and the deferrals.
It can cancel a campaign that has not happened yet, and the registered donors are told. Upcoming
campaigns are also listed on the home page.

### Requests come from a hospital, on a doctor's advice

Blood goes to a patient in hospital when a doctor asks for it, so a request can't come from just
anywhere. A request names:

- the patient, the hospital, and the ward and bed;
- why the patient needs blood, in broad groups (surgery, childbirth or pregnancy, severe anaemia
  such as from malaria, accident or injury, sickle cell or another blood disorder, cancer treatment,
  other), with optional clinical notes;
- the doctor who asked for the blood: name, phone and, if known, the Medical Council of Tanganyika
  (MCT) registration number from the doctor's request form;
- a declaration by the requester that a doctor asked for this blood for this patient, who is in this
  hospital.

The server refuses a request without these. Before approving, the blood bank calls the doctor or the
ward to confirm that the patient is there and needs the blood, and records who confirmed it
(`confirmed_with`, `confirmed_at`). The system will not approve a request without that name, and the
audit log keeps it. The blood then goes to the hospital: someone collects it from the bank, or a
courier takes it (see below). Only broad reasons are stored, never diagnoses or test results. A
request is visible only to the person who sent it, the bank it went to and the Blood Bank Manager.
Test TC62 checks these rules.

### Delivery of approved requests

As in LifeBank in Nigeria, the system follows an approved request until the blood arrives. The blood
bank records where the blood is: being prepared, then ready for collection at the bank, or sent with
a courier (name and phone), then received. The person who asked for the blood is told at each step,
sees the progress and the courier's number on *My requests*, and confirms with *I have received the
blood* (or the bank records the hand-over). The manager's statistics show the average time from a
request to its receipt. The time to answer uses `decided_at`, so the later delivery steps don't
change it.

### Audit log

Every important action goes into `audit_log`, with who did it, the person it concerned, when, and
from which address. That covers logins (including failed and refused ones), registrations, account
approvals and deletions, bookings, verified donations, deferrals, request and transfer decisions
(with the bag numbers), bags received, discarded or expired, appeals, announcements and the
manager's manual checks. This addresses OWASP Top 10 A09:2021 (Security Logging and Monitoring
Failures). Each row is written in the same database transaction as its action, so work that is
rolled back is never logged as done, and the application never changes or deletes the rows. The
manager reads the log under *Activity → Audit log*, filtered by type, dates or a name, 50 entries at
a time. Each entry is shown in the reader's language.

### Donor health screening

Anyone can open a donor account, but having an account doesn't make someone fit to donate. Following
WHO (2012), donor selection is repeated at every donation:

1. Health questions when booking. There are six (feeling well, weight, recent illness, medication,
   pregnancy, recent surgery, tattoo or transfusion). An answer that shows a reason not to donate
   stops the booking and tells the donor what to do.
2. A health check by the blood bank on the donation day: weight, haemoglobin, blood pressure, pulse
   and temperature. Blood can be collected only when every value is within the limits in
   `SCREENING_LIMITS` (`server/config.js`). Otherwise the bank defers the donor for a number of days
   or permanently, and the donor can't book until the deferral ends.
3. Blood group confirmation. The group a donor enters at registration shows as *not yet confirmed*
   until a blood bank records the result of the grouping test on a donation day. A corrected group
   updates the donor's profile, the donation and the stock, and is then locked.

Laboratory tests on donated blood (infection markers) stay outside the system (Section 1.6). Their
results are sensitive health data under the Personal Data Protection Act, 2022. The questions and
limits are prototype values to be confirmed with NBTS.

### Donor card, badges and reminders (Recommendation 9)

Each donor has a digital donor card on the overview, as in eProgesa (Kenya). It shows the donor
number (`OBBS-D-000123`), the blood group and whether a blood bank has confirmed it, the number of
donations, the total volume given and the date the donor may donate again. The card can be downloaded
and printed at bank-card size. Donors earn non-monetary badges at 1, 5, 10, 25 and 50 verified
donations, with a notification for each new one. Once the minimum interval has passed since a
donor's last donation, the server sends a single "you can donate again" reminder. It checks every
hour, and the manager can run it at once with `POST /api/reports/reminders`.

### Urgent appeals to donors

As with BISKIT in Nigeria, a blood bank that is short of a blood group can send an appeal (menu
*Donor appeals*; the overview links to it when stock is low). The appeal reaches only donors who
could donate today: the right age, at least 90 days since their last donation, not deferred and with
no open appointment. They must be in the bank's region (or the bank picks all regions) and have the
needed group, or all compatible groups if the bank chooses that. Donors see the appeal at the top of
their dashboard with a *Book now* button that fills in the bank. The bank sees live how many donors
were reached, booked and donated. An appeal stays open for 1 to 14 days or until the bank
closes it, and only one appeal per blood group can be open at a time.

### Donors who need blood

A donor can request blood from the same account (menu *I need blood*), with no second registration.
A blood bank's pending requests are ordered by clinical urgency first. Within the same urgency,
requests from people with at least one verified donation come first, then the oldest. Being a donor
never moves a request ahead of a more urgent one, so a patient in an emergency is never kept waiting
and donating blood can't buy priority.

### Swahili and English (Recommendation 2)

Every page has an EN | SW switch. The browser remembers the choice, and the first visit follows the
browser's language. The English text is the translation key:

- `src/locales/sw.js`: interface text (pages, PDF report, certificate)
- `server/locales/sw.js`: API error and success messages, chosen from the `Accept-Language` header

System notifications are stored as English templates plus their values (`notifications.params`), so
each reader sees them in the language they are using now, even after switching. Announcements the
manager types are shown exactly as written. Names, regions and reasons typed by users are not
translated.

### Real-time notifications (Recommendation 4)

Each logged-in page opens one Server-Sent Events stream (`/api/notifications/stream`, read with
`fetch` so the token stays in the `Authorization` header). A notification is pushed as soon as its
database transaction commits, and open dashboards reload their data, so a blood bank sees a new
request without refreshing. A green dot on the bell shows that the stream is connected. If it drops,
the page reconnects and checks every 30 seconds in the meantime. Streams live in the API process's
memory, so the API runs as a single instance.

### Collection volume (Recommendation 13)

When a blood bank verifies a donation, it enters the measured volume. For a 450 mL bag the system
classifies the collection automatically:

| Volume | Class | Effect |
|---|---|---|
| 405 to 495 mL | Standard unit | Added to stock |
| 300 to 404 mL | Low-volume unit | Added to stock, marked "red cells only" |
| below 300 mL | Incomplete collection | Not added to stock; the appointment is closed as rejected and the donor may book again |
| above 495 mL | Out of range | Refused as outside the accepted range; the measurement must be checked |
