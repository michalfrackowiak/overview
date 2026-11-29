# Neptunoff

Neptunoff is a Google Apps Script application for managing hotel and summer-house reservations through a Google Sheets workbook. It uses Google Calendar as the source for room bookings and provides spreadsheet-based tools for reservations, pricing, point-of-sale records, and task management.

## Capabilities

- Import and refresh room events from configured Google Calendars into the `Rezerwacje` and `Booking` sheets.
- Create reservations from the workbook, including by selecting dates in the booking grid.
- Associate accommodation rooms with calendars and occupancy details through the `Legenda` sheet.
- Calculate reservation prices using rates stored in `Ceny`.
- Open a point-of-sale interface backed by the `POS`, `Sprzedaż`, and `Płatności` sheets.
- Display and manage Google Tasks, along with custom spreadsheet dialogs and sidebars.
- Configure caching and logging through workbook settings.

The workbook menu is added when the spreadsheet opens. Menu labels and parts of the interface are in Polish.

## Architecture

- `.gs` files contain the Apps Script server-side code for spreadsheet menus, reservation and calendar processing, pricing, POS, and tasks.
- `.html` files provide dialogs, sidebars, and the POS interface.
- `appsscript.json` configures the V8 runtime, OAuth scopes, and Advanced Google Services, including Sheets, Calendar, Docs, Drive, Admin Directory, and Tasks.

The script expects specific worksheet names and fixed cell ranges. The primary reservation workflow uses `Legenda`, `Booking`, `Rezerwacje`, and `cal`; pricing and POS workflows also use `Ceny`, `POS`, `Sprzedaż`, and `Płatności`. Set up each sheet using the layouts expected by the corresponding code before using those features. Room-to-calendar mappings are read from `Legenda`.

## Setup

1. Create or open the Google spreadsheet that will host the application, then create or open its spreadsheet-bound Apps Script project.
2. Add the repository's Apps Script (`.gs`) and HTML (`.html`) files to the project, and apply the settings in `appsscript.json`.
3. Create and populate the required workbook sheets, including room and calendar mappings in `Legenda`.
4. Enable the Advanced Google Services used by the features you intend to run, and enable their corresponding APIs in the associated Google Cloud project when prompted.
5. Run the application from the spreadsheet and grant the requested Google permissions.

The manifest declares web-app access as `ANYONE_ANONYMOUS` and execution as the deploying user. Review and change the web-app access setting before deploying if public access is not intended; do not deploy publicly without understanding the permissions of each web-app endpoint.

## Use

Open the spreadsheet and use its Neptun menu to create or refresh reservations, open the POS interface, or access task tools. A reservation refresh reads events from the configured calendars, updates reservation records, and fills the booking grid. The workbook must be connected to the appropriate Google account and calendars.

## Tests

This repository does not include an automated test runner or test suite. It contains manual test functions, including JSON-model and price-rate checks, that can be run in the Apps Script editor; these require a configured Google Apps Script project and workbook.

## Technology Stack

- **Language:** Google Apps Script (.gs JavaScript) with HTML dialogs/sidebars
- **Platform:** Google Workspace — Sheets, Calendar, Tasks, Add-on manifest
- **Bundled libs:** Bootstrap, jQuery, Moment.js, daterangepicker (vendored `___*` files)
- **Focus:** accommodation reservation management from Google Sheets + Calendar, booking dialogs, POS sheet interface
