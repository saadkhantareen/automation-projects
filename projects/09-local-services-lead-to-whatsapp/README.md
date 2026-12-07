# New Lead to WhatsApp Instantly (Twilio)

Industry: Local Services / B2B Agencies
Tools: n8n, Typeform, Twilio WhatsApp
Workflow file: `workflow.json` - 4 nodes in file, 3 real nodes - verified valid JSON

## Problem
Leads wait hours for a reply. By then they have contacted another business.

## Solution
A new Typeform lead triggers an instant WhatsApp message via Twilio. Speed-to-lead in seconds.

## How it works
```
Typeform Trigger -> Twilio WhatsApp -> Set
```

## Setup
1. Connect Typeform, pick the lead form
2. Connect Twilio WhatsApp, set the sender number
3. Write the WhatsApp message template
4. Submit a test lead, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
