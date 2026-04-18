# Authorization Document Reader — 1-page write-up

**Author:** Alexander Dalhog Jr. — Tutor Me Education paid test project
**Option:** A — Authorization Document Reader
**Stack:** n8n Cloud workflow + Gmail trigger + Google Gemini 2.5 Flash + Google Sheets API
**Delivery mode:** Live, email-triggered automation (not a CLI)

## What I built

An email-triggered n8n workflow that replaces the manual process described in Tutor Me's *Auth Data Entry Training Guide*. When an authorization PDF arrives in the configured Gmail inbox, the workflow extracts the PDF's structured fields with Gemini, finds the student in the masterfile by UCI, and updates the five auth-specific columns exactly as the training guide describes — then emails the sender a confirmation.

**Flow:** Gmail trigger → Extract Password + Config → Extract PDF Text → Merge PDF+Config → Gemini extract (structured JSON) → Parse → Format → Get masterfile rows → Match student by UCI → Prepare update (append to comments, rotate auth slots, normalize dates) → Update sheet row → Send confirmation email.

Chose a live n8n workflow over a local CLI because Daniel's follow-up said *"we'll send you an email with the other ones to see if it works"* — an email-triggered pipeline is what that workflow actually tests.

## Three tradeoffs I made

1. **n8n workflow over a Python CLI.** A CLI is easier to unit-test and audit, but would have forced Daniel to set up a local environment to test it. The workflow is triggered by Gmail so Daniel can literally just reply to my submission with a PDF attachment and watch the sheet update live. Tradeoff: n8n workflow exports are JSON (less readable than Python source); I mitigated this with a Loom walkthrough that narrates each node's job.

2. **Single-prompt Gemini extraction over regex templates.** The brief warned the PDFs are "intentionally diverse." A regex/template parser would break on format #2. A single Gemini prompt with an explicit field list is one round-trip per PDF (~1–2 seconds, well under a penny at current pricing) and degrades gracefully: when a field is missing, Gemini returns `null` and the downstream code flags it in the confirmation email rather than crashing.

3. **UCI-first match with strict fallback rather than fuzzy-first.** I considered fuzzy name matching as the primary strategy, but a wrong match silently mutates the wrong student's row. Instead: match by exact UCI from the PDF's `CLIENT I.D.` field. If no match, the workflow errors out cleanly (the execution log shows which PDF failed and why) rather than guessing. This is the safer default; fuzzy fallback + a "Needs Review" tab is the first thing I'd add with more time (see below).

## Intentionally out of scope

- **Slot overflow handling** — if all 4 Authorization slots are already filled, the workflow currently doesn't route to a Needs Review tab. ~30 minutes to add.
- **Student-not-found routing** — same fix, same place: a conditional branch out of `Match Student` that writes to a Needs Review tab with fuzzy-match candidates.
- **Status downgrade to "Expired"** — the workflow only ever sets Authorization Status to "Received". A scheduled trigger scanning `Current Auth Expiration Date` would catch expirations.
- **OCR for scanned PDFs** — text-layer only. Flagged but not processed.
- **Authorization Comments truncation** — Google Sheets has a 50K char per cell limit; the comments cell grows unboundedly today.

## With another ~10 hours I'd add

- Needs Review tab + routing for the three edge cases above (slot overflow, no match, ambiguous fuzzy match).
- Scheduled workflow that downgrades expired auths to "Expired" and flags upcoming ones for renewal.
- OCR fallback via Gemini Vision for scanned PDFs (the same Gemini node, different input mode).
- Eval harness: a gold set of 10–20 masterfile diffs that regression-test prompt or model changes before they ship.
- Slack notification on Needs Review writes so a coordinator sees it without having to open the sheet.

## Bonus: password-protected PDFs

The `Extract Password + Config` node scans the incoming email body and subject for `password:`, `pwd:`, or `passphrase:` patterns (regex-based, case-insensitive) and extracts the value. The `Extract PDF Text` node's Password field is wired to `{{ $json.pdfPassword }}`, so if an email arrives with a password in the body like *"Password: xyz123"*, it decrypts automatically.

**Honest caveat:** the sample PDF you sent isn't encrypted, so the password path is built and wired correctly but wasn't exercised end-to-end. When you test with an encrypted PDF, just include the password anywhere in the body or subject and it should work.

## How to evaluate it

1. **Send a test email** with a PDF authorization attached to **alexdalhog@gmail.com**. Optionally include `Password: xxx` in the body if the PDF is encrypted.
2. **Watch the Google Sheet** update within ~10 seconds: https://docs.google.com/spreadsheets/d/11lWpyD67QlPhhVFcPGwfhGfWutG9-bUdSYUmr8areG8/edit
3. **Check your inbox** for the confirmation email summarizing what was extracted and written.

Row 4 (Alex Rivera, UCI 1122334) in the sheet shows the output shape from my own test run against your sample PDF. Happy to walk through any node in detail on the follow-up call.
