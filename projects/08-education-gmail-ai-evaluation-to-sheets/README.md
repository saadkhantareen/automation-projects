# Gmail Enquiry / Resume AI Evaluation to Sheets

Industry: Education / Coaching
Tools: n8n, Gmail, OpenAI GPT-4o-mini, Google Sheets
Workflow file: `workflow.json` - 8 nodes in file, 6 real nodes - verified valid JSON

## Problem
Applications arrive by email as PDFs. Reading every PDF and scoring it by hand is slow.

## Solution
A new email triggers the workflow, text is extracted from the PDF, an AI agent evaluates it, and the score is added to Google Sheets.

## How it works
```
Gmail Trigger -> Extract text from PDF -> AI Agent evaluates with GPT-4o-mini -> Add result to Google Sheets
```

## Setup
1. Connect Gmail
2. Connect OpenAI, set the evaluation prompt
3. Connect Google Sheets, pick the results sheet
4. Send a test email with a PDF, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
