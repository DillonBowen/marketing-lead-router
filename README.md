# ⚙️ Marketing Lead Router — Automated Capture & Intelligent Routing

**A deployable stack for automated lead capture, normalization, and intelligent routing.**
Built for digital marketing teams to remove manual lead processing, reduce data discrepancies, speed follow-ups, and improve marketing attribution.

---

## Table of contents

* [Project Overview](#project-overview)
* [Key Components](#key-components)
* [Features](#features)
* [Business Impact](#business-impact)
* [Architecture & Workflow](#architecture--workflow)

  * [Simplified Flow](#simplified-flow)
  * [Expanded Architecture](#expanded-architecture)
* [Setup & Deployment](#setup--deployment)

  * [Prerequisites](#prerequisites)
  * [Quick Start](#quick-start)
  * [Detailed Steps](#detailed-steps)
* [Webhook / Payload Example](#webhook--payload-example)
* [Google Sheet Suggested Schema](#google-sheet-suggested-schema)
* [Testing & Validation](#testing--validation)
* [Troubleshooting](#troubleshooting)
* [Contributing](#contributing)
* [License & Contact](#license--contact)

---

## Project Overview

This project provides a robust, deployable stack for automated lead capture, intelligent normalization, and efficient routing. It’s designed to eliminate manual lead processing, reduce data discrepancies, and ensure faster follow-ups for improved conversion rates and clearer marketing attribution.

---

## Key Components

* **Google Apps Script Webhook** — receives incoming lead data and processes it into the canonical sheet.
* **Zapier / Make** — connects lead sources (forms, ads, landing pages) to the webhook.
* **Canonical Google Sheet Database** — a single source of truth with automated tagging, normalization, and routing logic.

---

## Features

* **Automated Lead Capture**: Collect leads from multiple marketing channels automatically.
* **Data Normalization & Tagging**: Standardize lead fields and automatically tag by source, campaign, and custom params.
* **Intelligent Routing**: Route each lead to the right campaign or owner instantly.
* **Instant Notifications**: Configurable alerts to lead owners for timely follow-up.
* **Eliminates Manual Entry**: Reduce administrative work and human error.
* **Improved Data Hygiene**: Avoid duplicates and mis-tagged records.
* **Enhanced Attribution**: Clean, standardized data for accurate reporting.

---

## Business Impact

* **Reduced manual work** — time reclaimed from data entry and cleaning.
* **Faster follow-ups** — higher conversion likelihood from quicker contact.
* **Single source of truth** — consistent reporting and central control.
* **Clearer ROI** — better attribution to marketing efforts to optimize spend.

---

## Architecture & Workflow

### Simplified Flow

```mermaid
flowchart TD
    A["Lead Sources (Forms, Ads)"] --> B["Zapier / Make"]
    B --> C["Google Apps Script Webhook"]
    C --> D["Canonical Google Sheet (Database)"]
    D -- "Automated Logic" --> E{"Tagging & Normalization"}
    E --> F["Route to Campaign / Owner"]
    F -- "Notification Trigger" --> G["Sales / Marketing Team"]
```

### Expanded Architecture

```mermaid
graph TD
    subgraph "Lead Sources"
        A[Facebook Ads]
        B[Web Forms]
        C[Landing Pages]
    end

    subgraph "Middleware"
        D(Zapier / Make)
    end

    subgraph "Processing & Storage"
        E[Google Apps Script Webhook]
        F[/Canonical Google Sheet/]
    end

    subgraph "Logic & Routing"
        G{Auto-Tagging & Routing Logic}
    end

    subgraph "Outputs"
        H[Campaign A - Owner Notification]
        I[Campaign B - Owner Notification]
        J[Reporting Dashboard - Looker Studio]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G -- Route 1 --> H
    G -- Route 2 --> I
    G -- Reporting --> J
```

## Diagram(s) included alongside this README  for reference.
`assets_architecture_simple.png` 
`assets_architecture_expanded.png`

---

## Setup & Deployment

This stack is designed for easy deployment and flexible for most organizations.

### Prerequisites

* Google Account (for Apps Script & Google Sheets)
* Zapier or Make account (integration layer)
* Optional: Slack/Email/Teams webhook credentials for notifications

### Quick Start

1. Duplicate the canonical Google Sheet template and rename it for the project.
2. Deploy the Google Apps Script as a web app and get the webhook URL.
3. Create a Zap/Scenario in Zapier/Make that POSTs lead data to the webhook.
4. Submit a test lead and confirm it lands in the sheet and triggers routing/notifications.

### Detailed Steps

#### 1 — Duplicate the Canonical Google Sheet

* Create a copy of the template sheet (replace this with your template link).
* Rename it to reflect the environment (e.g., `Leads - Production`, `Leads - Staging`).

#### 2 — Deploy Google Apps Script Webhook

* Open the Apps Script editor from the Google Sheet: `Extensions → Apps Script`.
* If you have a `setup.gs` or `setup.js` file, paste it into the project.
* Set up any environment/config constants (sheet ID, tab names, owner mappings).
* **Deploy** the project as a Web App. Set appropriate access:

  * For public capture: **Anyone, even anonymous** (or **Anyone with link**) — subject to your org security rules.
  * For internal use: restrict by Google Workspace domain.
* Copy the generated Webhook URL.

> **Security note:** If you expose the webhook publicly, ensure you implement a validation token, HMAC verification, or another authentication/validation mechanism on incoming requests.

#### 3 — Configure Zapier / Make Recipe

* Create a new Zap/Scenario.
* **Trigger:** Your lead source (Typeform, Facebook Lead Ads, Google Forms, etc.).
* **Action:** Use a `Webhook` → `POST` module to send lead data to the Google Apps Script Webhook URL.
* Map form fields to the webhook’s expected JSON payload. Include UTM params and source/campaign info if available.

#### 4 — Implement Routing & Notifications (Apps Script or Sheet Logic)

* Implement tagging and normalization logic either:

  * Directly in Apps Script before inserting into the sheet, **or**
  * As formulas/scripts inside the canonical sheet that run when rows are added.
* Notifications: trigger Slack/email/Teams alerts on insert or when a routing decision is made.

---

## Webhook / Payload Example

A simple, recommended POST JSON payload:

```json
{
  "first_name": "Jane",
  "last_name": "Doe",
  "email": "jane@example.com",
  "phone": "+1-555-555-5555",
  "source": "Facebook-Lead-Ad",
  "campaign": "Spring-Promo",
  "utm_source": "facebook",
  "utm_medium": "cpc",
  "utm_campaign": "spring",
  "raw_payload": {
    "form_id": "abcd1234",
    "response": { "...": "..." }
  }
}
```

Map incoming fields in your Zap/Scenario to these keys, or adapt to your existing schema.

---

## Google Sheet Suggested Schema

Create columns to support normalization, routing, and reporting:

* `Timestamp` (when lead was received)
* `First Name` | `Last Name`
* `Email` | `Phone`
* `Source` (Facebook, Typeform, Landing Page)
* `Campaign` | `Ad Set` | `Ad Name`
* `UTM Source` | `UTM Medium` | `UTM Campaign` | `UTM Content` | `UTM Term`
* `Owner` (assigned sales/owner)
* `Tags` (auto-generated)
* `Status` (New, Contacted, Qualified, Converted)
* `Routing Notes` | `Notifications Sent`
* `Duplicate Key` / `Normalized Email` / `Normalized Phone`
* `Raw Payload` (JSON blob for audit)

---

## Testing & Validation

1. **Unit test** your script logic locally (where possible) or with test rows.
2. **Integration test**: Submit a test lead through each source (Typeform, FB, landing page).
3. Verify:

   * Row appears in the canonical sheet with correct normalization/tags.
   * Owner is assigned correctly.
   * Notification(s) are received by target owners.
   * Duplicate detection works as expected.
4. Check Looker Studio / reporting dashboard for consistent ingestion.

---

## Troubleshooting

* **No data appears**: Check the webhook response logs in Apps Script and Zapier/Make task history.
* **Malformed fields**: Confirm the Zap/Scenario mappings and whether the payload keys match the Apps Script expectations.
* **Duplicates**: Ensure normalization logic for email/phone is working (trim, lowercase, remove punctuation).
* **Notifications failing**: Validate the notification webhook credentials and test sending manually from Apps Script.

---

## Contributing

Contributions welcome. Suggested flow:

1. Fork the repo.
2. Add or update scripts, the canonical sheet template, or docs.
3. Open a PR describing changes and testing steps.

If you want, I can add a PR checklist or sample Apps Script functions for:

* request validation (HMAC / token)
* normalization helpers (email, phone)
* owner-routing mapping (by campaign/source)

---

## License & Contact

* **License:** .
* **Contact / Maintainer:** 

---
