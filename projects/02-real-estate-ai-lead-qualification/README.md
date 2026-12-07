# AI Lead Qualification in Google Sheets

Industry: Real Estate
Tools: n8n, Google Sheets, OpenAI GPT-4
Workflow file: `workflow.json` - 10 nodes in file, 5 real nodes - verified valid JSON

## Problem
Property leads pile up in a sheet. Agents waste time calling cold or unqualified leads first.

## Solution
Every new lead in the sheet is scored and qualified by GPT-4, and its status is updated back in the same sheet.

## How it works
```
Google Sheets Trigger (new lead) -> Qualify leads with GPT-4 -> Update lead status in Google Sheets
```

## Setup
1. Connect Google Sheets, pick the leads sheet
2. Connect OpenAI, set the qualification prompt
3. Map lead fields to the prompt
4. Test with 3 sample leads, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
