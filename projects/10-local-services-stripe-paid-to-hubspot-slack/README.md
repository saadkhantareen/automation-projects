# Stripe Invoice Paid to HubSpot + Slack

Industry: Local Services / B2B Agencies
Tools: n8n, Stripe, HubSpot, Slack
Workflow file: `workflow.json` - 9 nodes in file, 8 real nodes - verified valid JSON

## Problem
When a client pays, sales does not know, the HubSpot deal stays open, and the team is not told.

## Solution
When a Stripe invoice is paid, the HubSpot deal is updated to Paid and the team gets a Slack notification.

## How it works
```
Stripe Invoice Paid -> Update HubSpot Deal to Paid -> Send Slack message
```

## Setup
1. Connect Stripe
2. Connect HubSpot, map PO / deal
3. Connect Slack, pick the channel
4. Test with a test invoice, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
