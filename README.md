# RFQ-to-CRM Automation Workflow

An n8n workflow that turns incoming RFQ (Request for Quotation) emails into ready-to-work CRM records automatically — reading the email (and scanned attachments), extracting structured business data with an LLM, validating it, and syncing it into Zoho CRM with zero manual entry.

---

## Problem → Solution

**The problem:** Sales/ops teams that receive RFQs by email spend real time on repetitive manual work — reading each email, deciding if it's actually an RFQ, copying company/contact/product details into the CRM, checking whether it's a duplicate of a thread already being handled, and manually opening attachments (which are often scanned PDFs or images, not text). This is slow, error-prone, and doesn't scale as inbound volume grows.

**The solution:** This workflow watches the inbox continuously and runs every incoming email through an automated pipeline that:
1. Filters out anything that isn't a genuine RFQ (including auto-replies/bounces).
2. Runs OCR on attachments so scanned documents contribute to the extracted data, not just typed email text.
3. Uses an LLM with a strict, zero-assumption extraction prompt to pull out company, contact, product, and delivery/payment details as structured JSON.
4. Validates the extraction (confidence score + required-field checks) before anything touches the CRM — low-confidence or incomplete extractions are routed to a manual review queue instead of silently corrupting CRM data.
5. Checks for duplicates (Message-ID, content hash, and sender+subject+time-window matching) so the same RFQ thread never creates two CRM records.
6. Creates or matches the Account, Contact, and Deal in Zoho CRM automatically, attaches the original email attachment to the Deal, and notifies the team on Telegram.

The result: a human only has to look at an RFQ email when the system genuinely isn't confident about it — everything else is CRM-ready without manual data entry.

---

## Key Features

- **Automated RFQ detection** — subject/body regex classification with auto-reply and bounce filtering, so only real RFQs enter the pipeline.
- **OCR on attachments** — scanned PDFs/images are processed through Mistral OCR and merged with the email body text before extraction, so handwritten or scanned RFQs aren't missed.
- **LLM-based structured extraction** — a strict extraction prompt (no assumptions, no invented fields, omit-if-missing) pulls company, contact, products, quantities, delivery terms, incoterms, and payment terms into clean JSON.
- **Resilient JSON parsing layer** — recovers structured data even from imperfect AI output (markdown-fenced responses, trailing commas, brace-balancing fallback).
- **Confidence + validation gate** — a confidence-score threshold plus field-level validation stands between the AI extraction and the CRM; anything that fails is routed to a manual review queue with a Telegram alert instead of writing bad data.
- **Multi-layer deduplication** — Message-ID, content hashing, and sender+subject+7-day-window matching prevent the same thread from generating duplicate CRM records.
- **Zoho CRM sync** — automatically searches for and creates/matches Accounts and Contacts, creates the Deal with a structured description, and uploads the original attachment to the Deal record.
- **Full error handling** — failed steps are logged with the failing node and error details, alerted via Telegram, and the source email is left unread so it retries automatically on the next poll.
- **Extensible pipeline** — hands off into a downstream sub-workflow for the next processing phase (product/inventory matching).

---

## Tech Stack

| Layer | Tool |
|---|---|
| Workflow orchestration | [n8n](https://n8n.io) |
| Email ingestion | Gmail API (trigger + attachment download) |
| OCR | Mistral OCR API |
| Structured data extraction | LLM agent (n8n LangChain Agent node) with a custom extraction prompt |
| Data validation & parsing logic | JavaScript (n8n Code nodes) |
| Deduplication / logging store | Google Sheets |
| CRM | Zoho CRM REST API (Accounts, Contacts, Deals, Attachments) |
| Alerts / notifications | Telegram Bot API |

---

## Architecture

```mermaid
flowchart TD
    A[Gmail Trigger<br/>polls inbox] --> B{Has attachment?}
    B -- yes --> C[Split & OCR attachments<br/>Mistral OCR]
    C --> D[Combine email body + OCR text]
    B -- no --> D
    D --> E{Looks like an RFQ?<br/>subject/body filter}
    E -- no --> F[(Non-RFQ log)]
    E -- yes --> G{Auto-reply / bounce?}
    G -- yes --> F
    G -- no --> H[Normalize & clean<br/>email body]
    H --> I[Hash + Message-ID<br/>dedup check]
    I --> J{Duplicate?}
    J -- yes --> K[Telegram duplicate alert<br/>+ store pending]
    J -- no --> L[LLM extraction agent<br/>structured JSON]
    L --> M[Parse & repair JSON]
    M --> N{Confidence & fields<br/>valid?}
    N -- no --> O[Manual review queue<br/>+ Telegram alert]
    N -- yes --> P[Log to dedup registry]
    P --> Q[Search/Create Account<br/>in Zoho CRM]
    Q --> R[Search/Create Contact<br/>in Zoho CRM]
    R --> S[Create Deal<br/>in Zoho CRM]
    S --> T{Has attachment?}
    T -- yes --> U[Upload attachment<br/>to Deal]
    T -- no --> V[Mark email as read]
    U --> V
    V --> W[Log success<br/>+ update dedup registry]
    W --> X[Telegram success alert]
    X --> Y[Hand off to<br/>Phase 2: Product Management]

    Z[Any step fails] -.-> ZA[Log error]
    ZA -.-> ZB[Telegram error alert<br/>email stays unread → retries]
```

Full workflow canvas in n8n:

![n8n workflow canvas overview](screenshots/workflow-canvas-overview.png)

---

## Results / Impact

- Removes manual data entry from the RFQ intake process end-to-end: from "email arrives" to "Account, Contact, and Deal exist in Zoho CRM" with no human step in between for valid extractions.
- Scanned/image attachments are no longer a dead end — OCR brings that content into the same extraction pipeline as typed emails.
- Multi-layer deduplication (Message-ID + content hash + sender/subject/time-window) prevents duplicate CRM records from repeat sends or reply threads.
- A confidence-scoring and validation gate means low-quality extractions are caught and routed for human review instead of silently polluting the CRM.
- Designed and tuned for a real small-business inbox volume (~10 RFQs/day), with error handling that keeps failed emails unread so nothing is silently dropped.


## Screenshots

**Telegram alert — new RFQ processed successfully:**

![Telegram success alert](screenshots/telegram-success-alert.png)

**Telegram alert — possible duplicate detected:**

![Telegram duplicate alert](screenshots/telegram-duplicate-alert.png)

**Deduplication registry (Google Sheets):**

![Dedup registry sheet](screenshots/dedup-registry-sheet.png)

**Resulting Deal record in Zoho CRM** (auto-created from the RFQ email — note the Description field is the structured, parsed product list, not the raw email text):

![Zoho CRM deal record](screenshots/zoho-crm-deal-record.png)

---

## Notes

The workflow file is in [`workflow/`](workflow/), with setup steps in [`workflow/README.md`](workflow/README.md). Credentials, spreadsheet IDs, chat IDs and account IDs have been removed; add your own after importing.

The published file is a later revision of the design above. It runs fully locally (Docling OCR instead of Mistral OCR, and a local Ollama model), and it masks personal data (names, emails, phones, IDs, IBANs) before any text reaches the model. This is an earlier version of the project; the current system adds a product database, three AI agents, priced PDF quotes and a human review step.
