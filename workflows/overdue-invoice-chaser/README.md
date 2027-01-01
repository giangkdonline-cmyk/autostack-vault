# 5-Minute Setup Guide â€” $0 AI Overdue Invoice & Quote Chaser (Living Kit v2.0)

> **Replaces $43â€“$59/mo Invoicing Automations â€¢ Built-in 10s Test Mode â€¢ Never Emails Paid Clients**

## Architecture (3-Layer Safety Defense Â· 8 Make.com Modules)
1. **Layer 1 ($0 Paid-Status & 5-Day Cooldown Gate â€” 0 AI Tokens):** Blocks any invoice marked `PAID` and any client already reminded within the last 5 days before touching AI.
2. **Layer 2 (Tone-Tier Escalation + Groq Free LLM):** Automatically chooses 1 of 3 calm tones based on `Days Past Due`:
   - `1â€“7 days` â†’ **`FRIENDLY_NUDGE`** (warm check-in)
   - `8â€“14 days` â†’ **`FIRM_REMINDER`** (clear payment request)
   - `15+ days` â†’ **`FINAL_NOTICE`** (concise final reminder, zero aggressive threats)
3. **Layer 3 (Exact Amount-Lock + Drafts-Only Guardrail):** Verifies that the exact dollar amount (e.g., `$1,850.00`) and invoice ID appear verbatim in the AI output, then saves to **Gmail Drafts Only** (`ActionCreateDraft`) â€” never auto-sends without your 5-second skim.

---

## Step 1: Test All 5 Invoice Cases in 10 Seconds (No Google Sheets Needed!)
1. Log into [Make.com](https://www.make.com/en/register?pc=autostackflow) (Free plan: 1,000 ops/month, $0).
2. Create a new Scenario â†’ click **More (`...`) â†’ Import Blueprint** â†’ upload `make_overdue_invoice_chaser_blueprint.json`.
3. Get a free Groq API key at `https://console.groq.com/keys` ($0, no credit card).
4. Open **Module 1 (`Config`)**, paste your key into `groq_api_key`, and click **Run once**!
5. Watch all 5 built-in sample invoices run:
   - `INV-1041` (`PAID`) â†’ **Blocked at Layer 1** (`0 AI tokens`, never emails a paid client!)
   - `INV-1042` (`4 days overdue`) â†’ **`FRIENDLY_NUDGE`** draft generated
   - `INV-1043` (`11 days overdue`, reminded 2 days ago) â†’ **Blocked by 5-Day Cooldown Lock** (`0 AI tokens`, zero client spam!)
   - `INV-1044` (`12 days overdue`, reminded 7 days ago) â†’ **`FIRM_REMINDER`** draft generated
   - `INV-1045` (`21 days overdue`, `$1,850.00`) â†’ **`FINAL_NOTICE`** draft verified with Exact Amount-Lock!

---

## Step 2: Go Live with Your Own Invoices in 3 Minutes
1. Import `invoice_tracker_template.csv` into a new **Google Sheet**.
2. Replace **Module 2 (`ParseJSON`)** with **Google Sheets â†’ Search Rows** filtered by `status = UNPAID`.
3. Connect your Gmail OAuth account in **Module 8 (`Create a Draft`)** and optionally add a **Google Sheets â†’ Update a Row** module to stamp `last_reminded_date = {{1.today_iso}}`.
4. Set the Schedule to **Every day at 9:00 AM** (~20â€“30 ops/month â€” stays comfortably inside Make's 1,000 free ops!).

---

## Error Playbook (Top 3 Setup Errors & 2-Minute Fixes)

| Error | Why It Happens | 2-Minute Fix |
|---|---|---|
| **`401 Unauthorized` on Module 6** | Placeholder `PASTE_YOUR_FREE_GROQ_API_KEY_HERE` was left in Module 1, or key has an extra space. | Re-copy your key from `console.groq.com/keys`, paste cleanly into Module 1 (`groq_api_key`), and click **Run once**. |
| **`404 model_not_found` on Module 6** | Groq periodically retires older model IDs (e.g., `qwen/qwen3-32b` returned `404` during our live test!). | Open Module 1 (`groq_model`) and switch to an active free model from `console.groq.com/docs/models` (live-verified: `qwen/qwen3.8-27b` or `openai/gpt-oss-120b`). |
| **`429 Rate Limit Exceeded` on Module 6** | Groq Free Tier caps chat models at **10 RPM / 100 RPD**. Running 15+ overdue invoices at once hits the per-minute ceiling. | Open **Module 5 (`Sleep`)** and increase duration from `2` seconds to `6` seconds (guarantees `<= 10 RPM` automatically). |
| **Make Free Plan says "2 Active Scenarios Limit Reached"** | Make.com's $0 plan allows a maximum of **2 active scenarios** at the same time. | Pause an unused scenario, combine daily jobs with a Router, or self-host n8n locally if you run 3+ active workflows. |

---

## Honest Free-Tier Limits (When You DON'T Need to Upgrade)
- **Stay on $0 if:** You chase `< 50` overdue invoices per month and run `<= 2` active Make.com scenarios.
- **Privacy note:** Never send sensitive bank account numbers or tax IDs to free LLM tiers â€” this workflow only sends client name, invoice ID, dollar total, and your public payment link.

---
More $0 live-tested n8n & Make.com workflows: https://autostack-vault.giang-kdonline.workers.dev/ | YouTube: https://www.youtube.com/@autostackworkflows
