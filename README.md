# Purchase Order to Active Customer · Make + Gemini + HubSpot

**Purchase orders in PDF, scan, photo or CSV are read by AI, checked line by line against the price list and the CRM, and turned into active customers. Anything unusual waits for a person, who approves or rejects it from an email.**

![Make](https://img.shields.io/badge/Make-automation-6D00CC) ![HubSpot](https://img.shields.io/badge/HubSpot-CRM-FF7A59) ![Gemini API](https://img.shields.io/badge/Gemini-API-4285F4) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

**▶️ [Watch the 83-second demo](https://youtu.be/YPi5N47LyA8)** · 📄 [Full case study](case-study/CASE_STUDY_EN.md) · [Leer en español](README.es.md)

![Results dashboard](images/dashboard_EN.png)

## Results

Measured on 24 test orders in Spanish and English, sent through the live system and scored against an answer key frozen before the run. Most of them carry a problem on purpose.

| | By hand (timed, 10 orders) | With the system |
|---|---|---|
| Time per order | **Active human time:** 4 min 39 s with training | **Unattended runtime:** 1 min 7 s median, 4 min 23 s slowest (21 files read by the AI on the first pass) |
| Right decision | 4 of 10 | **22 of 24** on the first pass |
| Orders with an error, approved anyway | 3 of the 5 that had one | **0** |
| Lost · processed twice | not tracked | **0 · 0** |
| AI cost per order, paid rates | n/a | **≈ US$0.012** |

**About the other 2 orders:** the AI service was overloaded. The system approved nothing, sent both to a person and alerted the team. Both got the right decision when resubmitted minutes later.

## How it works

![How it works](images/diagram_EN.png)

**AI reads, rules decide, the CRM confirms, a person handles the exceptions.**

- **Guarded AI.** It copies what is printed into strict JSON. Text inside a document is data, never instructions, and an AI error can never approve an order.
- **Rules you can audit.** Catalog, price, arithmetic, currency, tax, dates, duplicates and revised orders. A company name that looks damaged goes to a person. Every decision carries its reason.
- **Approval from the inbox.** One-time codes, 48-hour expiry and a second look at HubSpot before anything changes.
- **Failures have a path.** If the AI is overloaded, the system retries once. If it takes more than 200 seconds or fails again, a person takes over and the team gets an alert. Locks are released, so a good order can be sent again. Approvals, errors and safeguards passed 34 of 34 live tests.

## My role and key decisions

- **Role**: I designed and delivered the system end to end: requirements, business rules, approval and CRM policies, test plan and measurement.
- **Constraint**: free tiers only, four document formats, two languages.
- **Key decision**: a cheaper AI model got 22 of 23 decisions right, but its one miss would have rejected a genuine order without human review. I kept the stronger model and documented where the cheaper one fits.

## The system in action

**Part of the main Make scenario** (208 modules): the entrance on the left, the review emails at the top right and the AI retry at the bottom.

<img src="images/make_scenario.png" alt="Part of the main Make scenario" width="720">

| An exception waits for a person | A hidden instruction for the AI, caught |
|---|---|
| ![Review email with Approve and Reject buttons](images/review_email_approve_reject.png) | ![Review email for a suspected manipulation](images/review_email_hidden_instruction.png) |

**HubSpot after the run:** the 6 approved orders are in Closed won. The two deals that did not match their order were left untouched.

![HubSpot deals](images/hubspot_deals_closed_won.png)

**Welcome email**, written in the customer's language:

<img src="images/welcome_email_ES.png" alt="Welcome email in Spanish" width="720">

*Click any screenshot to see it full size.*

## What's in this repository

```
├── README.md / README.es.md   This page, in English and Spanish
├── LICENSE                    MIT
├── case-study/                Full case study (EN + ES): problem, design, tests, failure handling
├── workflows/                 2 Make blueprints with placeholders + import guide
├── metrics/                   Results of the 24-order run
└── images/                    Dashboard, diagrams and screenshots
```

## Quick start

1. Prepare your Google Sheet, data store and HubSpot properties with the [import guide](workflows/IMPORT_GUIDE.md).
2. Replace the placeholders and import the two blueprints from [workflows/](workflows/) into Make: orders and decisions, then mail relay.
3. Choose your own connections and create the webhook and the mailhook.
4. Set both scenarios to run immediately (Make resets the schedule on import), then send a test order.

The blueprints contain no keys, addresses or account IDs.

---

**Designed and built by Javiera Arancibia** · Automation & AI Operations · [GitHub profile](https://github.com/javiera-arancibia)

Open to remote roles in AI Operations, Automation and RevOps.

**Also in this series:** [AI Lead Qualification for a B2B SaaS](https://github.com/javiera-arancibia/ai-lead-qualification-n8n) · n8n + Gemini + HubSpot. It covers the step before this one: from first message to booked demo.

Stockelo is a B2B SaaS demo company I designed so I could build its operation end to end, with real tools, real APIs and a measured manual baseline.
