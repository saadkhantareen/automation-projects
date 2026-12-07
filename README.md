# Automation Projects

Tools: n8n, Make, Zapier, GoHighLevel, AI Automation

10 projects only. 5 industries, 2 projects each. Easy to implement.

Each project has its own folder with a problem, solution, workflow steps, setup guide, and a ready-to-import `workflow.json`.

## 1. Real Estate

1. **Facebook Lead Ads to CRM** - New Facebook lead is added to the CRM automatically.
   [projects/01-real-estate-facebook-leads-to-crm/](projects/01-real-estate-facebook-leads-to-crm/)

2. **AI Lead Qualification in Google Sheets** - New lead is qualified by GPT-4, status updated in the sheet.
   [projects/02-real-estate-ai-lead-qualification/](projects/02-real-estate-ai-lead-qualification/)

## 2. E-commerce

3. **Shopify Customers to Odoo Contacts** - New Shopify customer is synced to Odoo automatically.
   [projects/03-ecommerce-shopify-customers-to-odoo/](projects/03-ecommerce-shopify-customers-to-odoo/)

4. **WooCommerce New Product to Slack** - New WooCommerce product sends a Slack alert to the team.
   [projects/04-ecommerce-woocommerce-product-to-slack/](projects/04-ecommerce-woocommerce-product-to-slack/)

## 3. Healthcare / Clinics

5. **Calendly Booking to Notion** - New Calendly booking is logged in Notion automatically.
   [projects/05-healthcare-calendly-booking-to-notion/](projects/05-healthcare-calendly-booking-to-notion/)

6. **Google Sheets to Google Calendar Events** - New sheet row creates a Google Calendar event automatically.
   [projects/06-healthcare-sheets-to-google-calendar/](projects/06-healthcare-sheets-to-google-calendar/)

## 4. Education / Coaching

7. **Course Enquiry Form to Airtable** - Typeform enquiry is saved to Airtable automatically.
   [projects/07-education-typeform-to-airtable/](projects/07-education-typeform-to-airtable/)

8. **Gmail Enquiry / Resume AI Evaluation to Sheets** - Email PDF is evaluated by AI, result added to Google Sheets.
   [projects/08-education-gmail-ai-evaluation-to-sheets/](projects/08-education-gmail-ai-evaluation-to-sheets/)

## 5. Local Services / B2B Agencies - Sales Pipeline

9. **New Lead to WhatsApp Instantly (Twilio)** - New lead gets an instant WhatsApp reply via Twilio.
   [projects/09-local-services-lead-to-whatsapp/](projects/09-local-services-lead-to-whatsapp/)

10. **Stripe Invoice Paid to HubSpot + Slack** - Paid invoice updates the HubSpot deal and notifies the team in Slack.
    [projects/10-local-services-stripe-paid-to-hubspot-slack/](projects/10-local-services-stripe-paid-to-hubspot-slack/)

## How to use a project

1. Open the project folder
2. Download `workflow.json`
3. In n8n: Workflows > Import from File
4. Connect your own credentials, replace sheet IDs, channel names and prompts with the client's own
5. Test with sample data, then Activate

## Sources

Workflows are built from open-source MIT templates, customized for each use case. See `SOURCES.md`.
