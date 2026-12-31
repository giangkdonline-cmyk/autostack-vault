# 5-Minute Setup Guide — $0 AI Receipt Scanner Agent (n8n + Groq Vision)

This kit turns any receipt photo (`.jpg`, `.png`, `.webp`) into a verified, math-checked row in Google Sheets — using **$0 paid OCR APIs** (powered by **Groq Free Vision — Llama 4 Scout**, 1,000 free requests/day, zero credit card required).

## What's Inside This Kit
1. `n8n_receipt_scanner_agent.json` — 1-click n8n workflow (works on both Local n8n and n8n Cloud).
2. `expense_tracker_template.csv` — Ready-to-import Google Sheets tracker with exact column headers.
3. `sample_receipt_test.png` — Realistic sample receipt so you can test the entire agent in 60 seconds.

---

## Step 1: Import Into n8n (30 Seconds)
1. Open n8n (Local `http://localhost:5678` or n8n Cloud).
2. Create a new workflow → click `...` (top right) → **Import from File** → select `n8n_receipt_scanner_agent.json`.

## Step 2: Add Your Free Groq API Key (1 Minute)
1. Go to Groq Console: https://console.groq.com/keys (1-click Google sign-in, no credit card).
2. Click **Create API Key** and copy your `gsk_...` key.
3. In n8n, open Node **`2. Agent Config ($0 Groq Key)`**.
4. Paste your key into `groq_api_key` and keep `groq_model` as `qwen/qwen3.8-27b`.

## Step 3: Run Your First 5-Second Live Test (Local or Cloud)
1. Click **Execute workflow** at the bottom of n8n.
2. A clean upload form pops up automatically (`1A. Upload Receipt`).
3. Upload the included **`sample_receipt_test.png`** and click **Submit**.
4. Open Node **`5. Parse & Math-Check JSON`** → you'll see:
   - `vendor`: `Blue Bottle Coffee`
   - `subtotal`: `40.25` | `tax`: `3.47` | `total`: `43.72`
   - `math_check`: `VERIFIED` ✅

## Step 4: Connect Google Sheets (2 Minutes)
1. Create a new Google Sheet → File → **Import** → Upload `expense_tracker_template.csv` and rename the tab to **`Expenses`**.
2. Copy the Sheet ID from the URL (`docs.google.com/spreadsheets/d/THIS_PART_HERE/edit`).
3. In n8n, enable Node **`6. Save to Google Sheets Tracker`** (right-click → Activate), connect your Google Sheets OAuth credential, and paste your Sheet ID.

## Step 5 (Optional): Enable 24/7 Telegram Photo Mode
- **Why `1B. Telegram Trigger` is disabled by default:** Telegram's webhook API strictly requires a public `https://` URL. On `http://localhost:5678`, enabling Telegram Trigger directly throws `Bad Request: bad webhook: HTTPS url must be provided`.
- **Two clean ways to use it:**
  - **Local `$0`:** Use `1A. Upload Receipt Form` (zero tunneling) + enable Node **`7. Send Telegram Confirmation`** with your BotFather token & Chat ID to still get instant Telegram alerts!
  - **24/7 Mobile Telegram Bot (n8n Cloud):** On n8n Cloud (instant HTTPS webhooks included), activate Node `1B. Telegram Photo` + connect your BotFather token + activate Node `7`. Snap any receipt in Telegram and it logs to Sheets in ~1 second!

---
More $0 live-tested n8n & Make.com workflows: https://autostack-vault.giang-kdonline.workers.dev/ | YouTube: https://www.youtube.com/@autostackworkflows
