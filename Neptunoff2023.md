# Neptunoff2023

Neptunoff2023 is a Google Apps Script project for managing accommodation reservations and related hotel operations from Google Sheets and Google Calendar. The repository also contains a Node.js companion API and browser-automation utilities for Booking.com-related workflows.

## What it contains

- **Reservations and calendars:** create and update reservations, read calendar events, and synchronize reservation data with spreadsheet sheets. Calendar event data is also used to build booking records.
- **Google Sheets tools:** a custom spreadsheet menu, dialogs, sidebars, room availability views, booking sheets, and spreadsheet cleanup helpers.
- **Point of sale:** a small POS interface that reads items from the `POS` sheet and writes orders and payments to the `Sprzedaż` and `Płatności` sheets.
- **Google Tasks integration:** Apps Script helpers for listing task lists and tasks and adding tasks.
- **Booking.com support utilities:** the `api/` directory contains an Express server, queue/log endpoints, and Puppeteer scripts used by the companion import and room-processing workflows.

The Apps Script sources are primarily at the repository root (`.gs` files and HTML templates). `appsscript.json` configures the Apps Script V8 runtime, time zone, OAuth scopes, and Google advanced services. The Node.js utilities and their dependencies are separate under `api/`. The `pyt/` directory contains a small, separate Python/HTML experiment.

## Setup

### Google Apps Script

1. Add the root `.gs` and HTML files to an Apps Script project bound to the Google spreadsheet used by your deployment. This repository does not include a `clasp` configuration or an automated Apps Script deployment command.
2. Configure the spreadsheet tabs and room/calendar mappings to match the deployment. The code refers to sheets including `Booking`, `Legenda`, `POS`, `Sprzedaż`, and `Płatności`.
3. In the Apps Script project and its associated Google Cloud project, enable and configure the services required by `appsscript.json` (including Calendar, Sheets, Drive, Docs, Admin Directory, and Tasks), then authorize the script's requested OAuth scopes.
4. Review the manifest's web app and execution API access settings before deployment. In particular, the manifest currently sets web app access to `ANYONE_ANONYMOUS`; change this if anonymous access is not intended.
5. Open the bound spreadsheet and use its custom menu to access reservation, POS, task, and sheet utilities.

### Optional Node.js companion

The Express/Puppeteer utilities are in `api/` and have their own `package.json`:

```sh
cd api
npm install
```

They require a compatible Node.js runtime, the Google API access configured for the intended environment, and any browser/system dependencies required by Puppeteer. The scripts include environment-specific paths and are not configured as a portable, one-command deployment. Review and adapt those settings before running the service.

## Security and configuration

The Apps Script manifest requests access to Google services, and the companion utilities interact with external accounts and services. Use only credentials provisioned for your environment, keep secrets and private keys out of source control, and review OAuth scopes and deployment access before use. Do not expose the companion API or its log/queue endpoints to untrusted networks without adding appropriate access controls.

## Tests

No working automated test suite is configured for the root project. The `api/` package's `test` script is a placeholder that exits with an error; it is not a test runner. Validate changes in a non-production Apps Script project and a suitably isolated companion-service environment.

## Technology Stack

### Core platform — Google Apps Script (V8 runtime)

- **Runtime:** Apps Script V8 (`runtimeVersion: V8`), Europe/Warsaw timezone, Stackdriver exception logging; deployed as a **web app** (`ANYONE_ANONYMOUS`) and an **Execution API** (`ANYONE`), plus a **Gmail add-on** (`File Picker` homepage trigger)
- **Enabled advanced services:** Sheets v4, Calendar v3, Docs v1, Drive v2, Admin Directory, Tasks v1
- **External Apps Script library:** `RangeListApp` v2 (advanced range/rows/cols sheet operations — see `SHEET_*` modules)
- **OAuth scopes:** Calendar (read/write + legacy feeds), Drive, Documents, Gmail add-on execution, Presentations, Tasks, Spreadsheets, Userinfo email, Script runtime/UI, external requests
- **URL fetch whitelist:** Booking.com (`admin.booking.com`, `account.booking.com`, `booking.ck123.io`), the hotel's own endpoint (`hotel-neptun.ddns.net`, `217.171.61.28/log`), script/asset hosts
- **UI layer:** HTML dialogs, sidebars and dialogs served from `__*.html` templates — custom menus (`menu.gs`, 26 menu entries), booking dialog, calendar view, POS interface, color picker, date-range picker, spinners
- **Vendor-bundled browser libs (in HTML templates):** Bootstrap 5 + Bootstrap 3 CSS, jQuery, Popper, Moment.js, daterangepicker
- **Major Apps Script modules:** reservation & pricing engine (`reservation*.gs`), calendar full sync + event cleaners (`CALENDAR_FULL_SYNC.gs`, `calendar_*.gs`), Booking.com importer bridge (`BOOKING_IMPORTER.gs`), sheet UI helpers (`SHEET_B1/B2`, history, scroll-on-open), POS processors, Gmail integration, JSON handlers, cache handler, trigger installers (`_on_install.gs`, `_on_edit.gs`, …)

### Companion Node.js API (`api/`)

- **Language/runtime:** Node.js (~21) with CommonJS modules; package managed with npm (`package-lock.json`)
- **HTTP server:** Express 4 + `body-parser` + `cors`; **HTTPS** with self-hosted TLS certs (`cert.pem`, `key.pem`, CSR) serving `hotel-neptun.ddns.net`
- **Process orchestration:** `child_process.fork` queue workers (`index.js` reads room files from `rooms/` and `names/` directories as the job queue); shell drivers `task.sh`, `loop.sh`, `ppprocess.sh` chaining runs every few minutes, with `xdotool` keystrokes for desktop automation
- **Browser automation:** Puppeteer 21 + `puppeteer-extra` with **stealth** and **adblocker** plugins; OAuth flow automation against `admin.booking.com` / `account.booking.com` (see root `scrapper.js`, ~1000 lines of documented HTTP request scenario, and `scrapper2.js`); session cookies persisted as JSON (`admin.booking.com.cookies.json`, `oauth2.keys.json`)
- **Google integrations (Node side):** `googleapis` ^128, `google-auth-library`, `@google-cloud/local-auth` (OAuth flow), `google-spreadsheet` v4 (direct Sheets API writes); Gmail inbox polling for room notifications (`list.js`)
- **Other Node deps of note:** axios, node-fetch, ws (WebSockets), basic-ftp, yargs, chalk, node-forge (key/cert generation)

### Auxiliary

- **Python utility** (`pyt/opinionfinder.py`) — small opinion-sentiment script with sample data files
- **Root package.json** (Node ≥21): `google-auth-library`, `googleapis`, `touch`
- **No test suite:** the api `test` script is a placeholder; validation is manual
