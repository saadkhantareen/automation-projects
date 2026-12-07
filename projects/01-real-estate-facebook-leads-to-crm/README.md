# Facebook Lead Ads to CRM

Industry: Real Estate
Tools: n8n, Facebook Lead Ads, KlickTipp / CRM
Workflow file: `workflow.json` - 4 nodes in file, 2 real nodes - verified valid JSON

## Problem
Real estate agents get Facebook leads but copy them manually into the CRM. Leads go cold in hours, and some are missed.

## Solution
When a new Facebook lead comes in, it is subscribed and added to the CRM automatically, with no manual entry.

## How it works
```
Facebook Lead Ads Trigger -> Subscribe lead in KlickTipp / CRM
```

## Setup
1. Connect Facebook Lead Ads
2. Connect CRM / KlickTipp
3. Map Name, Email, Phone, Campaign
4. Test with a test lead, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
