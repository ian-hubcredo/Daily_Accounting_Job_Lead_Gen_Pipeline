# FlexScale Flow

## Overview

This is a **fully automated daily lead generation pipeline for the accounting and bookkeeping industry**. Every 24 hours, it scrapes job postings from LinkedIn and Indeed for accountant/bookkeeper roles, uses AI to verify each company's domain and industry classification, splits leads into two tracks (bookkeepers vs accountants), finds decision-makers via Apollo, verifies emails through Reoon bulk verification, logs everything to separate Google Sheets, and pushes qualified leads to Instantly for email outreach and Aimfox for LinkedIn outreach.

## How It Works

```
Schedule (24h) -> Scrape LinkedIn + Indeed -> Filter Accounting Jobs -> AI Verify Domains -> Split by Role -> Apollo People Search -> Bulk Email Verify -> Google Sheets -> Instantly + Aimfox
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Schedule Trigger\nEvery 24 hours"] --> B["LinkedIn Scrape\nAccountant/Bookkeeper jobs"]
    A --> C["Indeed Scrape\nAccountant/Bookkeeper jobs"]
    A --> D["LinkedIn Manual Scrape"]
    B --> E["Filter + Clean Jobs"]
    C --> E
    D --> E
    E --> F["AI Agent - GPT-4.1-mini\nVerify domain + industry"]
    F --> G{"Bookkeeper\nor Accountant?"}
    G -- "Bookkeeper" --> H["Apollo People Search\nOps & Finance leaders"]
    G -- "Accountant" --> I["Apollo People Search\nOps & Finance leaders"]
    H --> J["Apollo Bulk Enrich"]
    I --> K["Apollo Bulk Enrich"]
    J --> L["Reoon Bulk Email Verify"]
    K --> M["Reoon Bulk Email Verify"]
    L --> N["Bookkeepers Sheet"]
    M --> O["Accountancy Sheet"]
    N --> P["Instantly + Aimfox"]
    O --> Q["Instantly + Aimfox"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style C fill:#2C5F7C,color:#fff
    style F fill:#3D5A80,color:#fff
    style G fill:#4A6D7C,color:#fff
    style J fill:#2C5F7C,color:#fff
    style L fill:#3D5A80,color:#fff
    style N fill:#274C36,color:#fff
    style O fill:#274C36,color:#fff
```

### Key Features

- **Dual job board scraping** from LinkedIn (two scrapers) and Indeed
- **AI-powered company verification** using GPT-4.1-mini + Tavily search to confirm domain, industry (Accounting/Bookkeeping/Other), and company size
- **ICP filtering** for companies with 1-200 employees in the accounting industry
- **Role-based splitting** into separate bookkeeper and accountant pipelines
- **Apollo people search** targeting CFO, COO, Owner, President, VP/Director of Operations and Finance
- **Bulk email verification** via Reoon with valid/catch-all/safe filtering
- **Max 3 leads per domain** to avoid over-targeting
- **Dual outreach** via Instantly (email) and Aimfox (LinkedIn)

## Integrations

- **Apify** - LinkedIn and Indeed job scraping
- **OpenAI (GPT-4.1-mini)** - Company domain and industry verification
- **Tavily** - Web search for domain lookup
- **Apollo.io** - People search and bulk enrichment
- **Reoon** - Bulk email verification
- **Google Sheets** - Separate sheets for bookkeepers and accountants
- **Instantly** - Email outreach campaigns
- **Aimfox** - LinkedIn outreach campaigns

## Setup

1. Import `FlexScale_Flow.json` into your n8n instance.
2. Update all credentials (Apify, OpenAI, Tavily, Apollo, Reoon, Google Sheets, Instantly, Aimfox).
3. Update the Instantly campaign ID and Aimfox campaign/key in the Config node.
4. Activate the workflow to run automatically every 24 hours.
