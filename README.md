# Dynamic Dazzle — Gym Membership Automation System

An end-to-end n8n automation system built for **Comfort Gym & Fitness** (brand: Dynamic Dazzle), covering the full membership lifecycle: enrollment, expiry reminders, and renewals — with zero manual data entry.

Built as a hands-on training project during AI & Automation training with TS Academy, using real-world business logic, two connected workflows, a shared Airtable database, and multi-channel notifications (Email + Telegram).

![Architecture diagram](assets/architecture-diagram.svg)

## The problem this solves

Gyms that manage memberships manually run into the same issues every time:
- New sign-ups get logged late or inconsistently
- Members forget to renew because no one reminds them
- Staff find out a membership lapsed only when the member shows up at the door
- Renewal record-keeping (payment ref, new dates, plan changes) is error-prone when done by hand

This system removes the manual steps entirely. A member fills out a form once — to join or to renew — and the rest happens automatically: the database updates, the member gets a branded confirmation email, and staff get notified exactly when follow-up is needed.

## How it works

Two n8n workflows share one Airtable base and work together as a single system.

### Workflow 1 — Enrollment & expiry reminders
`workflows/enrollment-and-reminder-workflow.json`

**Part A — New member intake** (triggered by form submission)
1. A **Webhook** receives the signup form payload (name, email, phone, plan, profile picture)
2. A **Create record** node logs the new member to Airtable, automatically calculating their subscription end date based on plan length (1, 2, or 3 months)
3. A short **Wait** step, then a branded **welcome email** goes out via Gmail with their membership details

**Part B — Daily expiry check** (triggered by a schedule, every day at 6am)
1. A **Schedule Trigger** kicks off the check
2. **Search records** pulls every member from Airtable
3. An **If** node filters for anyone whose membership expires in exactly 3 days
4. Matching members get a **reminder email** prompting them to renew
5. Staff get a **Telegram alert** with the member's name, phone number, and expiry date, so they can follow up directly

### Workflow 2 — Renewal processing
`workflows/renewal-workflow.json`

1. A **Webhook** receives the renewal form submission
2. **Search records** finds the matching member in Airtable by email
3. An **If** node confirms the member exists before continuing
4. A **Code** node calculates the new start and end dates based on the renewed plan length
5. **Update record** writes the new dates and subscription plan back to the member's existing Airtable row
6. **Create a record** logs the renewal as a separate entry in a dedicated Renewal List (payment reference, amount paid, date of payment, status)
7. The member receives a **renewal confirmation email**; the gym admin receives a separate **internal notification email** with the same details

### Why two workflows instead of one

Enrollment and renewal are different business events with different triggers (one-time signup vs. a recurring check), different logic (create vs. update), and different audiences (new member vs. existing member). Splitting them keeps each workflow simple to read, test, and modify independently — while both still operate on the same shared data source.

## Tech stack

| Tool | Role |
|---|---|
| **n8n** | Workflow orchestration (webhooks, branching logic, scheduling) |
| **Airtable** | Database — member records, renewal history |
| **Gmail API (OAuth2)** | Branded HTML transactional emails |
| **Telegram Bot API** | Real-time internal staff alerts |
| **Fillout** | Front-end forms for signup and renewal |
| **JavaScript (n8n Code node)** | Custom date logic for plan-based membership periods |

## Demo

A full walkthrough of the renewal workflow, including a live test run in n8n:

📹 [Watch the renewal workflow demo](https://www.loom.com/share/59a55dbf9c2644d89ea4048b905b1a88)

## Notable technical decisions

- **Webhook payload parsing**: Fillout sends form answers as an ordered array under `body.submission.questions`, so each field is accessed by index (e.g. `questions[0].value` for name) rather than by key — a quirk worth knowing if you're integrating Fillout with n8n.
- **Conditional date math in JavaScript**: subscription end dates are calculated dynamically in a Code node based on the selected plan (1/2/3 months), rather than hardcoded — so changing plan options doesn't require touching the date logic elsewhere.
- **Matching existing members by email**: the renewal flow searches Airtable by email before doing anything else, so a renewal only proceeds if there's a real matching member — preventing duplicate or orphaned records.
- **Separate audiences, separate emails**: renewal triggers two different emails (member-facing confirmation vs. internal admin alert) with different content, since a member doesn't need to see the same internal tracking details staff do.

## Repo structure

```
.
├── workflows/
│   ├── enrollment-and-reminder-workflow.json
│   └── renewal-workflow.json
├── assets/
│   └── architecture-diagram.svg
├── docs/
│   └── setup-guide.md
└── README.md
```

## Setting this up yourself

See [`docs/setup-guide.md`](docs/setup-guide.md) for full import instructions, required credentials, and how to adapt this for your own business.

## About this project

Built by **Awofodu Elijah Oluwafolahanmi** as part of hands-on AI & Automation training with **TS Academy**, focused on no-code/low-code automation, API integrations, and real business workflow design.

- GitHub: [OGO-1](https://github.com/OGO-1)
- LinkedIn: [linkedin.com/in/folikyz](https://linkedin.com/in/folikyz)

> **Note:** All credentials, API keys, and personal contact details have been removed or replaced with placeholders in the workflow files. The Airtable base ID and table IDs in this repo are sanitized examples — to use this workflow, connect your own Airtable base and credentials.
