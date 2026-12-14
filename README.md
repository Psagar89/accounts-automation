# 📄 InvoiceFlow — Invoice + Auto Reminders (Module 1)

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
