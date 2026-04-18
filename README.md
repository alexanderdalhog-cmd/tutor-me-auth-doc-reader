# Authorization Document Reader

**Tutor Me Education — AI Automation Engineer paid test project**
**Author:** Alexander Dalhog Jr. · **Option:** A · **Mode:** Live, email-triggered

An n8n Cloud workflow that ingests authorization PDFs from email, extracts structured fields via Google Gemini, and updates the student masterfile in Google Sheets — matching the manual process from Tutor Me's *Auth Data Entry Training Guide*.

## Quick links for reviewers

- 🎥 **Loom walkthrough (5 min):** https://www.loom.com/share/d76ee71e65154615b1d7826022fac0f4
- 📊 **Live Google Sheet:** https://docs.google.com/spreadsheets/d/11lWpyD67QlPhhVFcPGwfhGfWutG9-bUdSYUmr8areG8/edit
- 📝 **Write-up (architecture + tradeoffs):** [WRITEUP.md](./WRITEUP.md)
- 🔧 **Workflow JSON (importable to n8n):** [auth-doc-reader-workflow.json](./auth-doc-reader-workflow.json)

## How to test it

1. Send any authorization PDF as an attachment to **alexdalhog@gmail.com** (include `Password: xxx` in the body if encrypted).
2. Watch the Google Sheet populate within ~10 seconds.
3. Check the sender inbox for a confirmation email summarizing what was processed.

Row 4 (Alex Rivera, UCI `1122334`) is populated from a prior test run against the sample PDF.

## Pipeline (per PDF)

Gmail trigger → Extract Password + Config → Extract PDF Text → Merge → **Gemini extract (structured JSON)** → Parse → Format → Get students → Match by UCI → Prepare update → Update sheet row → Send confirmation email.

## Fields extracted

`client_id` (UCI) · `client_name` · `caseworker_name` · `authorization_number` · `service_description` · `hours_per_month` · `service_start_date` · `service_end_date` · `authorization_date` · `confidence` · `warnings`

## Columns updated

- **Authorization Comments** — appends `<date>: Auth/POS received - N hours | <from> - <to> | AUTHORIZATION No. <num>`
- **1st/2nd/3rd/4th Authorization** — fills next empty slot with `<from> - <to>`
- **Current Auth Expiration Date** — overwrites with new end date
- **Hours Per Month** — appends `N hours a month (<from> - <to>)`
- **Authorization Status** — sets to `Received`

## Bonus: password-protected PDFs

The `Extract Password + Config` node regex-scans email body and subject for `password:` / `pwd:` / `passphrase:` and wires it to the PDF decryption step. Wired correctly but not exercised end-to-end (sample PDF isn't encrypted).

## Out of scope (discussed in write-up)

- Needs Review tab routing (slot overflow, no-match, low confidence)
- Auto-downgrade of Authorization Status to `Expired` on passed end-dates
- OCR for scanned PDFs
- Authorization Comments cell truncation at 50K char Sheets limit

## Importing the workflow

1. n8n → Workflows → `⋯` → **Import from File** → select `auth-doc-reader-workflow.json`.
2. Reconnect Gmail and Google Sheets credentials.
3. In **Extract Password + Config**, set `geminiKey` and `spreadsheetId` to your own.
4. Activate.

## Stack

n8n Cloud · Google Gemini 2.5 Flash · Google Sheets API · Gmail API

---

Happy to walk through any node on the follow-up call. — Alexander
