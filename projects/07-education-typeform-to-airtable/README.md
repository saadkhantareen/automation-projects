# Course Enquiry Form to Airtable

Industry: Education / Coaching
Tools: n8n, Typeform, Airtable
Workflow file: `workflow.json` - 3 nodes in file, 2 real nodes - verified valid JSON

## Problem
Course enquiries from Typeform sit in the form tool. Admissions have to export and copy them to Airtable.

## Solution
Every Typeform submission is saved to Airtable automatically.

## How it works
```
Typeform Trigger -> Airtable
```

## Setup
1. Connect Typeform, pick the enquiry form
2. Connect Airtable, pick the enquiries base
3. Map Name, Email, Course, Message
4. Submit a test form, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
