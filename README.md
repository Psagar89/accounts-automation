# 📄 InvoiceFlow — Accounting Automation (Modules 1–3)

**Modules:** 1️⃣ Invoice + auto reminders · 2️⃣ Bank statement parser · 3️⃣ GST/TDR/ITR deadline + document sharing
(4️⃣ AI query agent — agla step)

Standalone web app + n8n automation. Invoice banao → Google Sheet me save →
client/team ko **Telegram + WhatsApp** par auto reminders (due se 3 din pehle, due din, 3 din baad).

> Ye **Accounting Automation** series ka Module 1 hai. Baad me: (2) Bank statement parser,
> (3) GST/TDR/ITR deadline + document sharing, (4) AI query agent.

## 📦 Kit

| File | Kya hai |
|------|--------|
| `invoice-page.html` | Standalone invoice app (live preview, GST, items, demo mode) |
| `n8n-workflow-invoice.json` | Webhook → Validate → Sheet → Team notify → Reply |
| `n8n-workflow-reminders.json` | Roz 9 AM → Sheet read → due filter → Telegram + WhatsApp |
| `n8n-workflow-paid.json` | Mark Paid → Sheet update → notify |
| `query-agent.html` | Module 4: AI accounting query chat (Hinglish) |
| `n8n-workflow-query.json` | Module 4: webhook → Gemini AI → Sheet log → reply |
| `bank-statement.html` | **Module 2:** statement parse → categories → duplicates → monthly summary |
| `n8n-workflow-bank.json` | Module 2: webhook → parse → Google Sheet → Telegram |
| `compliance.html` | **Module 3:** deadline tracker + filing status + WhatsApp document share |
| `n8n-workflow-compliance.json` | Module 3: roz 8 AM → deadline check → Telegram + WhatsApp alerts |
| `n8n-workflow-docshare.json` | Module 3: document share request → Telegram |

## 🔄 Flow

```
[Web App] Invoice save ──POST──► n8n Inbox ──► Google Sheet (customer, due date, total, status)
                                                   │
Roz subah 9 AM ──► n8n Reminder Engine ──► Sheet padho ──► kis invoice ka due aaj/-3/+3 din?
                                                   ├──► Telegram alert (turant chalega ✅)
                                                   └──► WhatsApp template message (approval ke baad)
PAID mark ──► n8n ──► Sheet update status=PAID ──► reminders band
```

### Reminder rules (test kiye hain ✅)
| Din | Stage | Message |
|-----|-------|---------|
| Due se **3 din pehle** | pre | 🔔 Due me 3 din bache hain |
| **Due din** | due | 📅 Aaj due hai — client ko yaad dilao |
| Due ke **3 din baad** | overdue | ⚠️ 3 din overdue — abhi payment follow up karo |

Ek invoice ko ek hi baar reminder milega (Sheet me `reminderStage` column usse track karta hai)। PAID wale skip.

---

## 🚀 Setup (20 minute)

### Step 1: Google Sheet banao
Pehli row (exact order):
```
billNo | invoiceDate | dueDate | client | phone | email | items | subtotal | tax | total | notes | status | paidDate | reminderStage
```

### Step 2: n8n me 3 workflows import karo
- `n8n-workflow-invoice.json` → Invoice Inbox
- `n8n-workflow-reminders.json` → Reminder Engine
- `n8n-workflow-paid.json` → Mark Paid

Har workflow me **Google Sheets** node: apna account connect + Step-1 wali Sheet select.
**Telegram** nodes: apna bot token + `YOUR_TELEGRAM_CHAT_ID` replace karo.
Teeno **Active** karo. Webhook node se Production URL copy karo.

### Step 3: App me URL lagao
`invoice-page.html` me `INVOICE_WEBHOOK` me Inbox wali Production URL paste karo.

### Step 4: Test karo
1. App kholo → client naam, due date, items bharo → **Save Invoice**
2. Telegram par "📄 New Invoice saved" aaya? Sheet me row aayi? ✅
3. Kisi invoice ki due date aaj rakho → agle din 9 AM (ya workflow manually run karke) Telegram reminder
4. Paid Webhook par `{"billNo":"INV-001"}` bhejo → Sheet me status PAID

### Step 5: WhatsApp (Turant nahi — ek baar approval chahiye)
Telegram to **turant** chal jayega ✅. WhatsApp ke liye Meta ka free Cloud API approval chahiye:

1. [developers.facebook.com](https://developers.facebook.com) → Business app → WhatsApp productAdd karo
2. Test number verify karo (apna phone) → temporary access turant mil jata hai (apne number par)
3. **Phone Number ID** milega → workflow ke WhatsApp node me `YOUR_PHONE_NUMBER_ID` replace karo
4. **Message template** banao: naam `invoice_reminder`, language English, body:
   ```
   Hi {{1}}, your invoice {{2}} for Rs.{{3}} is due on {{4}}. Please pay on time. Thank you!
   ```
5. Template **Approved** ho jaye (kuch minute–ghante) → real customers ko bhejna shuru

> Approval tak Telegram branch chalte rahoge — koi rukavat nahi.

### Step 6: Host karo (optional)
`invoice-page.html` GitHub Pages / Netlify par daalo — team kahin se bhi invoice bana sake.

---

## 💰 Isko bech kaise karein

Chhoti firms/coaching/shops ko pitch:
> "Invoice banao, baaki yaad dilana humara system karega — client ko WhatsApp + tumhe Telegram, due se pehle, due din, aur overdue me. Koshta registration/Excel tracking khatam."

- India: setup ₹3,999–₹7,999 + ₹499–₹999/month
- Har client ke liye alag Sheet tab ya alag workflow (multi-tenant baad me)

---

## 🧪 Test report (build ke dauran chalaya gaya)

`node test_accounts.js` — **11/11 PASS**:
- invoice total (₹25,000 + 18% = ₹29,500), empty reject
- reminder stages (pre/due/overdue), PAID skip, duplicate-skip
- Telegram + WhatsApp dono wired, cron 9 AM
- Paid update status + date

## 🔧 Troubleshooting

| Dikkat | Hal |
|--------|-----|
| Sheet me row nahi aayi | Sheets node me Sheet select kiya? headers exact? workflow Active? |
| Telegram alert nahi aaya | Chat ID sahi? Bot ko pehle message bheja tha? |
| WhatsApp 400 error | Phone Number ID + template name/approval check karo; pehle Telegram chalte rehne do |
| reminder baar-baar aata hai | Sheet me `reminderStage` column values check karo |
| purana URL kaam na kare | Workflow inactive par Test URL chalta hai — Active karke Production URL lo |

---

## 🏦 Module 2 — Bank Statement Parser

Live app: `bank-statement.html` · Workflow: `n8n-workflow-bank.json`

- CSV paste/upload (comma ya tab): **Date, Description, Debit, Credit** (+ balance column optional)
- Auto-category: Salary/Interest/Refund → income; Rent, Grocery, Utilities, Fuel, Food, Transport, EMI, Health, Office… → expense
- **Duplicate detector**: same date + amount + description = DUP (summary me skip)
- Monthly summary: income / expense / net + category bar chart
- **Google Sheet** columns: `date | description | category | type | amount | batch`
- n8n webhook: `bank-statement` → validate → Sheet → Telegram summary

Sheet headers (exact): `date | description | category | type | amount | batch`.

## ⏰ Module 3 — Compliance Deadline + Document Sharing

Live app: `compliance.html` · Workflows: `n8n-workflow-compliance.json`, `n8n-workflow-docshare.json`

- Deadlines (har mahine): **GSTR-1 (11th), GSTR-3B (20th), TDS payment (7th), TDS return (31st), ITR (31st)**
- Table par countdown badge: 🔴 due aaj/1 din · 🟡 3 din · 🟢 safe · ✅ Complete
- **Complete / Undo** toggle (browser me save) — n8n se WhatsApp/Telegram message bhi bhej sakte ho
- Documents: **Bank statement, Sales invoice, GST report, Expense bill** — har ek ke paas "WhatsApp par bhejo" button
- n8n roz **8 AM** par check: 3 din pehle, 1 din pehle, due din → Telegram (turant) + WhatsApp template (approval ke baad)
- WhatsApp template `deadline_alert` banana padega: `{{1}} due {{2}} — {{3}}`

> Test ke dauran ek bug mila tha: due din subah 8 AM par deadline agle mahine me chali jati thi —
> `now.setHours(0,0,0,0)` se fix kiya, ab TODAY alert sahi aata hai ✅

## 🤖 Module 4 — AI Query Agent (24/7 accounting answers)

Live app: `query-agent.html` · Workflow: `n8n-workflow-query.json`

- Chat UI (Hinglish + English) — GST rate, GSTR dates, TDS/ITR, invoice rules, duplicate payments…
- **Demo mode me turant kaam karta hai** — built-in accounting knowledge base se jawab
- **Live mode:** n8n webhook → **Gemini 2.0 Flash** → jawab + har sawaal Sheet me log

### Setup (Module 4)
1. Google Sheet: pehli row `askedAt | question | answer | channel`
2. `n8n-workflow-query.json` import karo → Gemini node ke URL me `YOUR_GEMINI_API_KEY` replace karo
   ([aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) se free API key — free tier roze 1000 requests)
3. Google Sheets credential lagao, workflow **Active** karo → Production URL copy karo
4. `query-agent.html` me `QUERY_WEBHOOK` me wo URL paste karo → live

> System prompt Hinglish me jawab dene ke liye set hai — accountant/client dono samajh sakte hain.

## 🧪 Test report

`node test_accounts.js` → **11/11 PASS** (Module 1)
`node test_modules23.js` → **18/18 PASS** (Module 2 + 3): CSV parse, categories, dup detect,
month summary, deadline stage detection (3 din / 1 din / aaj / normal din), dual channel fan-out.
`node test_query.js` → **12/12 PASS** (Module 4): KB answers, prompt build, Gemini response parsing
(candidates/response.text/plain fallback), Sheet columns, reply chain.

## 📌 Sab modules ke live links

| Module | Live |
|--------|------|
| 1 — InvoiceFlow | https://Psagar89.github.io/accounts-automation/ |
| 2 — Bank parser | https://Psagar89.github.io/accounts-automation/bank-statement.html |
| 3 — Compliance | https://Psagar89.github.io/accounts-automation/compliance.html |
| 4 — AI Query Agent | https://Psagar89.github.io/accounts-automation/query-agent.html |

---

# 🚀 PRO CONSOLE — sab modules ek hi product me

Live: **`pro-console.html`** (Demo PIN: `1234`) · PWA install supported.

### Kya kya hai (ek hi screen par)
| Feature | Details |
|---------|---------|
| 🔐 **Auth + roles** | Accountant (sab) / Client (sirf apna data). Production me OAuth/email-OTP lagana hai |
| 👥 **Multi-client** | 3 seed clients + add client; har client ka alag data, upar selector |
| 📊 **Analytics** | Outstanding, overdue count, income/expense/net, cashflow bars, deadline health |
| 📄 **Invoices** | Naya invoice, remind (WhatsApp link), mark Paid — sab audit log me |
| 🏦 **Bank OCR** | CSV turant parse + **PDF/photo → Gemini Vision** (`n8n-workflow-ocr.json`), categories, duplicates |
| 📅 **Compliance** | GSTR/TDS/ITR deadlines + Done/Undo toggle |
| 📎 **Documents** | 4 docs ka WhatsApp delivery (`n8n-workflow-docsend.json`) |
| 🤖 **Grounded AI** | AI jawab ab **client ke apne data se** (`n8n-workflow-query-pro.json`) — local fallback bhi hai |
| 💳 **Billing** | 3 plans + Razorpay webhook (`n8n-workflow-billing.json`) |
| 📜 **Audit log** | Har action ka time, role, client ke saath record |
| 📱 **PWA** | `pro-manifest.json` + `pro-sw.js` — phone pe install, offline cache |

### Pro setup (live mode)
1. 4 nayi workflows import karo: `n8n-workflow-ocr.json`, `n8n-workflow-docsend.json`, `n8n-workflow-billing.json`, `n8n-workflow-query-pro.json`
2. Gemini API key (`aistudio.google.com/app/apikey`) un URL me replace karo
3. Telegram Chat ID + Google Sheets credentials lagao; workflows **Active** karo
4. `pro-console.html` me 4 config constants replace karo: `OCR_WEBHOOK`, `DOC_WEBHOOK`, `QUERY_WEBHOOK`, `RAZORPAY_KEY`
5. PIN badlo: `ADMIN_PIN = "1234"` → apna PIN (ya production me real auth)

> ⚠️ **Demo PIN sirf UI gate hai** — real security ke liye backend auth (Supabase/Firebase/Auth0) chahiye. Client data browser localStorage me hai; production me Google Sheet hi single source of truth hoga.

### Bechne ka naya pitch (Pro)
> " ek ₹999–4,999/month ke console me poora accounting desk: invoices + reminders, bank OCR, deadlines, AI assistant, client portal, sab audit ke saath."

`node test_pro.js` → **18/18 PASS** (CSV parse, dup detect, grounded AI, Gemini fenced-JSON parse, phone normalize, Razorpay paise→₹, prompt grounding).
