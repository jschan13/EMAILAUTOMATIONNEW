# 🚀 AI Bulk Email Generator — n8n Workflow

Generate **up to 30 realistic AI-written emails** in one click and download them as a **ZIP of `.eml` files** — powered by **Groq Llama 3.3 (Free AI)**.

No coding needed. No paid tools. Just paste your webhook URL and click Generate.

---

## 📸 What It Does

- Open the HTML tool in your browser
- Paste your n8n Webhook URL in the input box
- Pick how many emails you want (1–30) and a category
- Click **Generate & Download ZIP**
- n8n generates each email using Groq AI and packages them into `.eml` files
- ZIP downloads automatically to your computer ✅

---

## 📧 Email Categories

| Category | Examples |
|----------|----------|
| **Promotional** | Sale offers, discount coupons |
| **Transactions** | Order confirmations, payment receipts |
| **High Impact** | OTP emails, password resets |
| **Social** | Event invites, friend requests |
| **Updates** | App update notifications |
| **News** | Daily news digests |

---

## 📦 What's Inside This Repo

```
├── index.html        # Browser UI — open this to generate emails
└── README.md         # This file
```

> **Note:** The n8n workflow JSON is sold separately on n8n Basket.  
> Get it here → [n8n Basket Listing Link]

---

## ⚙️ Setup Instructions

### Step 1 — Get a Free Groq API Key
1. Go to [console.groq.com](https://console.groq.com)
2. Sign up for free (no credit card needed)
3. Go to **API Keys** → click **Create API Key**
4. Copy and save your key

---

### Step 2 — Import the Workflow into n8n
1. Open your n8n instance (cloud or self-hosted)
2. Click **"New Workflow"** → **"..."** menu → **"Import from File"**
3. Select the `emailgenerator.json` file you downloaded from n8n Basket
4. Click on the **HTTP Request** node
5. Under **Credential** → click **"Create New"** → paste your Groq API Key
6. Click **Save**
7. Click **Activate** (toggle at top right must be ON) ✅

---

### Step 3 — Get Your Webhook URL
1. Click on the **Webhook** node in your imported workflow
2. Copy the **Production URL** — it looks like this:
   - Self-hosted: `http://localhost:5678/webhook/abc123`
   - n8n Cloud: `https://yourname.app.n8n.cloud/webhook/abc123`

> ⚠️ Make sure the workflow is **Activated** before copying the URL. Test URL will NOT work.

---

### Step 4 — Open the HTML Tool
1. Download `index.html` from this repo (click the file → click Download)
2. Double-click `index.html` to open it in your browser (Chrome recommended)
3. **Paste your Webhook URL** in the **Step 1 input box**
4. The input border turns **green** ✅ when the URL is valid

---

### Step 5 — Generate Your Emails
1. Enter number of emails (1–30)
2. Select a category
3. Click **⚡ Generate & Download ZIP**
4. Wait a few seconds
5. `emails.zip` downloads automatically with all your `.eml` files ✅

---

## 🛠️ Requirements

| Requirement | Details |
|-------------|---------|
| n8n | Self-hosted or Cloud (any version) |
| Groq API Key | Free at [console.groq.com](https://console.groq.com) |
| Browser | Chrome, Firefox, Safari, Edge |
| No other tools | Nothing else needed |

---

## 💡 Who Is This For?

- **Email marketers** — generate realistic sample emails instantly
- **Developers** — test email clients, inboxes, or UI with real `.eml` files
- **QA testers** — need bulk email data for testing pipelines
- **AI/ML builders** — need realistic email datasets for training
- **n8n learners** — great real-world workflow to study and extend

---

## ✅ Features

- ⚡ Powered by **Groq Llama 3.3** — fastest free AI model available
- 📁 Outputs real `.eml` files — open directly in Gmail, Outlook, Apple Mail
- 🗜️ Auto ZIP packaging — all emails in one download
- 🎨 Clean browser UI — no coding required to use
- 🔄 Handles 1 to 30 emails per run
- 💸 Zero running cost — Groq free tier is very generous
- 🌍 Works on self-hosted AND n8n Cloud

---

## ❓ Troubleshooting

| Problem | Fix |
|---------|-----|
| ❌ Error: Could not reach webhook | Make sure workflow is **Activated** in n8n |
| ❌ Error: Could not reach webhook | Check your webhook URL is the **Production URL** not Test URL |
| ⏳ Taking too long | Try generating 5 emails first to test |
| ZIP downloads but files are empty | Re-check your Groq API key in the HTTP Request node |
| URL box stays red | Make sure URL starts with `http://` or `https://` |

---

## ⚠️ Important Notes

- Max 30 emails per run (to stay within Groq free tier limits)
- Each email takes ~2 seconds to generate
- Generated emails contain **fictional** names and addresses — for testing/dataset use only
- Do **NOT** use for actual spam or phishing — this is for legitimate testing purposes only

---

## 📬 Support

Having trouble setting up? Open a **GitHub Issue** and describe your problem — I'll help you fix it fast.

---

## 🏷️ Tags

`n8n` `automation` `email` `groq` `llama3` `ai` `bulk-email` `eml` `no-code` `workflow` `email-generator` `n8n-workflow`
