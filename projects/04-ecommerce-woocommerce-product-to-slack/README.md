# WooCommerce New Product to Slack

Industry: E-commerce
Tools: n8n, WooCommerce, Slack
Workflow file: `workflow.json` - 3 nodes in file, 2 real nodes - verified valid JSON

## Problem
The team does not know when a new product goes live, so marketing and support are late.

## Solution
When a product is created in WooCommerce, a Slack alert is sent to the team instantly.

## How it works
```
WooCommerce Trigger (Product Created) -> Send to Slack
```

## Setup
1. Connect WooCommerce
2. Connect Slack, pick the channel
3. Set the alert message
4. Create a test product, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
