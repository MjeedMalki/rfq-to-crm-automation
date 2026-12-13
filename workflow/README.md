# Workflow file: RFQ Automation v2

The n8n workflow described in the [main README](../README.md), ready to import. This version runs fully locally: **Docling** for OCR and **Ollama** for the language model, and it masks personal data before the AI step.

> This is an **earlier version** of the project, shared as a code sample. The current system is a larger rewrite (four stage workflows, three AI agents, a product database, priced PDF quotes and a human review step).

## What it does

1. **Gmail trigger** checks the inbox every minute and downloads the attachments.
2. **Filters**: subject keywords, auto-replies, and duplicates (Message-ID plus a hash of the body, checked against a log sheet).
3. **OCR**: PDF and image attachments go to a Docling server and come back as text.
4. **Privacy masking**: names, emails, phones, IDs, IBANs and card numbers are replaced with tokens such as `[PERSON_1]` before the text reaches the model. They are restored afterwards.
5. **AI extraction**: an n8n AI Agent with an Ollama chat model and a Structured Output Parser (JSON schema) returns the company, contact, products, quantities, delivery details and a confidence score.
6. **Confidence check**: low-confidence results go to a manual review sheet with a Telegram alert.
7. **Zoho CRM**: finds or creates the Account and the Contact, creates a Deal with a readable summary, and uploads the attachments to the Deal.
8. **Logging and alerts**: Google Sheets logs (success, non-RFQ, errors, PII audit) and Telegram messages for new deals, duplicates, errors and crashes.

## Stack

n8n · Ollama (local LLM) · Docling OCR · Gmail API · Zoho CRM API v6 · Google Sheets · Telegram Bot API

## How to use it

1. In n8n, go to **Import from file** and choose `RFQ_Automation_v2.json`.
2. Create your own credentials and select them in each node: Gmail OAuth2, Google Sheets OAuth2, Telegram, Zoho CRM (generic OAuth2) and Ollama.
3. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_TELEGRAM_CHAT_ID` with your own values.
4. Make a Google Sheet with the tabs the Sheets nodes use (`dedup_registry`, `rfq_logs`, `manual_review_queue`, `non_rfq_logs` and `pii_audit_log`). The column names are in each node.
5. Run Docling at `http://docling:5001`, or change the URL in the OCR node.

No credentials, account IDs or personal data are included in this file.
