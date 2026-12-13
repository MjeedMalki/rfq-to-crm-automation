# Workflow file

`RFQ_Automation_v2.json` is the n8n workflow described in the [main README](../README.md). This version runs locally: Docling for OCR, Ollama for the LLM.

## Flow

1. Gmail trigger (every minute), downloads attachments
2. Filters: RFQ subject, auto-replies, duplicates (Message-ID + body hash)
3. OCR of attachments (Docling)
4. Mask personal data (names, emails, phones, IDs, IBANs) before the LLM
5. LLM extraction (AI Agent + Ollama + Structured Output Parser) to JSON with a confidence score
6. Low confidence: manual review sheet + Telegram alert
7. Zoho CRM: find or create Account and Contact, create Deal, upload attachments
8. Logs in Google Sheets, alerts in Telegram (new deal, duplicate, error, crash)

## Setup

1. n8n: Import from file, select `RFQ_Automation_v2.json`.
2. Add your credentials in each node: Gmail OAuth2, Google Sheets OAuth2, Telegram, Zoho CRM (OAuth2), Ollama.
3. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_TELEGRAM_CHAT_ID`.
4. Create a Google Sheet with these tabs: `dedup_registry`, `rfq_logs`, `manual_review_queue`, `non_rfq_logs`, `pii_audit_log`. Column names are in each Sheets node.
5. Run Docling at `http://docling:5001`, or change the URL in the OCR node.

No credentials, IDs or personal data are included.
