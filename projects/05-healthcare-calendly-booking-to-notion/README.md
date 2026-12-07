# Calendly Booking to Notion

Industry: Healthcare / Clinics
Tools: n8n, Calendly, Notion
Workflow file: `workflow.json` - 3 nodes in file, 2 real nodes - verified valid JSON

## Problem
Clinic bookings in Calendly are not in the clinic's Notion record, so staff copy bookings by hand.

## Solution
Every new Calendly booking is logged in Notion automatically.

## How it works
```
Calendly Trigger -> Notion
```

## Setup
1. Connect Calendly
2. Connect Notion, pick the bookings database
3. Map Patient Name, Date, Time, Service
4. Book a test appointment, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
