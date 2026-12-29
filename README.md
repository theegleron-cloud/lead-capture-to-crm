# Lead Capture to CRM (n8n)

By Muhammad Saad (theegleron-cloud). **Demo / showcase** — describes my workflow pattern; no client data, credentials, or claimed results.

## Problem
Leads from a website form, landing page or ad sit in an inbox and get followed up late, or twice.

## Workflow
1. Form submission hits an n8n webhook.
2. Fields are validated and normalised (name, phone/WhatsApp, email, source, message); spam/empty submissions are dropped.
3. The CRM is searched by phone/email to avoid duplicates — existing contact is updated, new lead is created.
4. Lead is tagged by source/service and assigned a status (e.g. New).
5. Owner gets an instant alert; the lead gets a polite confirmation message.
6. A follow-up task/reminder is created if no reply is logged.

## n8n nodes used
- Webhook (trigger) / Form Trigger
- Set / Edit Fields, IF, Switch (validation & routing)
- Code (phone/email normalisation, optional)
- HTTP Request or CRM node (HubSpot / Pipedrive / Airtable / Google Sheets as a lightweight CRM)
- Gmail / Send Email, WhatsApp/Telegram-style messaging node (alerts)
- Wait + IF (follow-up check)

## Setup notes
Use your own form endpoint, CRM credentials and message templates. Test with sample leads before activating.
