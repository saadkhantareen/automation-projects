# Shopify Customers to Odoo Contacts

Industry: E-commerce
Tools: n8n, Shopify, Odoo
Workflow file: `workflow.json` - 6 nodes in file, 5 real nodes - verified valid JSON

## Problem
New Shopify customers are not in Odoo, so invoicing and support have to re-enter customer data.

## Solution
A new Shopify customer is filtered, checked in Odoo, and created as an Odoo contact automatically.

## How it works
```
Shopify Trigger -> Filter -> Search Odoo Contact -> Create Contact in Odoo
```

## Setup
1. Connect Shopify
2. Connect Odoo
3. Map Name, Email, Phone, Address
4. Test with a test order, then Activate

## How to import
1. Download `workflow.json`
2. In n8n: Workflows > Import from File
3. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
4. Test with sample data, then Activate

## Source
Built from an open-source MIT workflow template, customized for this use case. See `../../SOURCES.md`.
