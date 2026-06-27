# Setup guide

This guide walks through importing both workflows into your own n8n instance and connecting them to your own services.

## Prerequisites

- An n8n instance (cloud or self-hosted)
- An Airtable account with a base set up for member records
- A Gmail account with OAuth2 credentials configured in n8n
- A Telegram bot (only needed for the staff-alert step in Workflow 1)
- A form tool that can send webhook payloads (this project used [Fillout](https://fillout.com), but any form tool with webhook support works with minor field-mapping changes)

## 1. Set up your Airtable base

Create a base with two tables:

> **Note:** the **Profile Picture** upload must be a required field on your signup form. The `Create record` node reads it directly as `questions[4].value[0].url` with no fallback — if a member skips it, the workflow will error out instead of creating the record. Either make it required on your form, or add a fallback/conditional check in the Code node if you want it to stay optional.

**Enrollment List** — one row per member
| Field | Type |
|---|---|
| Full Name | Single line text |
| Email Address | Single line text |
| Phone Number | Single line text |
| Subscription | Single line text |
| Start Date | Date |
| End Date | Date |
| Profile Picture | Attachment |

**Renewal List** — one row per renewal event
| Field | Type |
|---|---|
| Full Name | Single line text |
| Email Address | Single line text |
| Phone Number | Single line text |
| Subscription | Single line text |
| Amount Paid | Number |
| Payment Reference | Single line text |
| Date of Payment | Date |
| New Start Date | Single line text |
| New End Date | Single line text |
| Renewal Status | Single select (e.g. "Completed") |

## 2. Import the workflows

1. In n8n, go to **Workflows → Import from File**
2. Import `workflows/enrollment-and-reminder-workflow.json`
3. Import `workflows/renewal-workflow.json`

Both will import with placeholder credential references — you'll need to reconnect real credentials in the next step.

## 3. Connect your credentials

For each workflow, click into every **Airtable**, **Gmail**, and **Telegram** node and reconnect them to your own credentials:

- **Airtable nodes**: select or create an Airtable Personal Access Token credential, then update the `base` and `table` fields to point at your own base and tables
- **Gmail nodes**: select or create a Gmail OAuth2 credential
- **Telegram node** (Workflow 1 only): select or create a Telegram API credential, and replace the `chatId` parameter with your own chat ID

## 4. Update the webhook URLs in your forms

Each workflow's **Webhook** node generates a unique URL once activated. Copy that URL into your form tool's webhook/integration settings so form submissions trigger the right workflow.

If you're not using Fillout, you'll need to adjust how form fields are read. This project assumes payloads arrive as:
```
body.submission.questions[0].value  // first question's answer
body.submission.questions[1].value  // second question's answer
```
Adjust the field indices/paths in the **Create record** and **Code** nodes to match your form tool's payload structure.

## 5. Activate both workflows

Toggle both workflows to **Active** in n8n. Workflow 1's schedule trigger will begin running daily at 6am (adjustable in the **Schedule Trigger** node); both webhooks will start listening for form submissions immediately.

## 6. Test end-to-end

1. Submit a test enrollment through your form — confirm a record appears in Airtable and a welcome email arrives
2. Manually set a test record's End Date to 3 days from today, then run Workflow 1's schedule branch manually in n8n to confirm the reminder email and Telegram alert fire correctly
3. Submit a test renewal through your form — confirm the existing record updates, a new Renewal List entry is created, and both confirmation emails arrive

## Adapting this for a different business

The core pattern here — webhook intake → database lookup/write → conditional branching → multi-channel notification — works for any subscription-based business, not just gyms. To adapt it:

- Swap the Airtable schema for your own membership/subscription fields
- Adjust the plan-length logic in the Code nodes to match your own pricing tiers
- Change the email templates' branding and copy
- Adjust the reminder window (currently 3 days) in the **If** node's date comparison
