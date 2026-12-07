# Google Sheets to Google Calendar Events

Industry: Healthcare / Clinics
Tools: n8n, Google Sheets, Google Calendar
Workflow file: `workflow.json` - 6 nodes in file, 3 real nodes - verified valid JSON

## Problem
Appointments kept in a sheet are not on the calendar, so double bookings and missed appointments happen.

## Solution
A new event row in Sheets creates a Google Calendar event automatically, with the date formatted correctly.

## How it works
```
New Event Entry Listener (Sheets) -> Event Date Formatter -> Google Calendar Event Creator
```

## Setup
1. Connect Google Sheets, pick the appointments sheet
2. Connect Google Calendar, pick the calendar
3. Map Date, Time, Patient, Notes
4. Add a test row, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
