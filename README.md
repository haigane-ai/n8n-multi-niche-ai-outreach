# 🤖 n8n Multi-Niche AI Outreach System

> Production n8n outreach system targeting Dental, HVAC, Medical and Physio companies. Routes personalized cold emails by niche automatically, handles reply detection, and updates a live CRM — zero manual input after setup.

---

## 📌 What This Does

This system automates the entire cold outreach process across 4 niches simultaneously:

1. **Picks up a new lead** from Google Sheets
2. **Detects the niche** — Dental, HVAC, Medical, or Physio
3. **Waits a random 8–20 minutes** to simulate human sending behaviour
4. **Routes to the correct email template** via Switch node
5. **Sends a personalized niche-specific email** via Gmail
6. **Updates the CRM** with thread ID, message ID, and sent date
7. **Detects replies** — classifies as real reply, no reply, or auto-reply
8. **Stops automatically** if lead has STOP-30 flag

---

## 🏗️ Architecture

```
MULTI-NICHE SHEET (Google Sheets)
        ↓
Schedule Trigger (every 30 min, Mon–Fri 8am–5pm)
        ↓
Get row(s) in sheet
filter: done=false, next_pitch=empty
        ↓
Code node → random wait (8–20 min)
        ↓
Wait node
        ↓
IF node → STOP-30 check
        ↓
Switch node → routes by Niche column
        ├── Dental / Medical / Physio → Clinic email
        └── HVAC → HVAC email
        ↓
Send email via Gmail
        ↓
Update sheet: done=true, next_pitch=Sent, sent_date=now
        ↓
Wait (3 days)
        ↓
Get Gmail thread → detect reply
        ↓
Switch: Real reply / Auto-reply / No reply
        ↓
Update sheet accordingly
```

---

## 🎯 Niche-Specific Pain Points

| Niche | Pain Point | Email Angle |
|---|---|---|
| **Dental** | No-shows — empty appointment chairs | `Your appointment chair` |
| **HVAC** | Missed after-hours calls — jobs going to competitors | `Missed calls` |
| **Medical** | No-shows + patients going quiet after booking | `Your appointment slots` |
| **Physio** | Empty slots — manual follow-up eating staff time | `Your appointment slots` |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow automation engine |
| **Google Sheets** | CRM and lead database |
| **Gmail API** | Send emails and detect replies |
| **Railway** | Cloud hosting for n8n |

---

## 📁 Repository Structure

```
n8n-multi-niche-ai-outreach/
├── README.md
├── workflows/
│   └── multi-niche-outreach.json
└── docs/
    └── email-templates.md
```

---

## 📧 Email Sequence

| Day | Action |
|---|---|
| Day 1 | First niche-specific email sent |
| Day 3 | Follow-up 1 — same thread |
| Day 7 | Follow-up 2 — same thread |
| Day 10 | Follow-up 3 — binary close |

---

## ⚙️ Google Sheet Columns

| Column | Description |
|---|---|
| `First Name` | Lead first name |
| `Email` | Lead email address |
| `Company` | Company name |
| `Website` | Company website |
| `Niche` | Dental / HVAC / Medical / Physio |
| `City` | City |
| `Province` | Province |
| `done` | TRUE after first email sent |
| `next_pitch` | Set to "Sent" after first email |
| `sent_date` | Timestamp of first email |
| `thread_ID` | Gmail thread ID for reply tracking |
| `message_ID` | Gmail message ID |
| `follow_up_1` | Set to "Sent" after Day 3 follow-up |
| `follow_up_2` | Set to "Sent" after Day 7 follow-up |
| `follow_up_3` | Set to "Sent" after Day 10 follow-up |
| `STOP-30` | Set to YES to stop outreach for this lead |
| `issues` | Bounced / Not interested / Replied flags |
| `Checked reply` | TRUE after reply check |

---

## 🚀 How to Import and Configure

### 1. Import Workflow
- Open your n8n instance
- Go to **Workflows** → **Import from file**
- Import `multi-niche-outreach.json`

### 2. Set Up Credentials
- **Google Sheets** → OAuth2 with your Google account
- **Gmail** → OAuth2 with your sending Gmail account

### 3. Configure Your Sheet
- Create a Google Sheet with the columns listed above
- Add your leads with:
  - `done = FALSE`
  - `next_pitch` = empty
  - `Niche` = Dental / HVAC / Medical / Physio

### 4. Update Node References
Replace placeholders in the workflow:
```
YOUR_SHEET_ID     → Your Google Sheet ID
YOUR_GMAIL        → Your Gmail address
```

### 5. Activate Workflow
- Click **Publish** → workflow starts automatically

---

## 📝 Email Templates

### Dental / Medical / Physio — Clinic Email
**Subject:** `Your appointment slots`

> A patient books an appointment at your clinic — then simply doesn't show up. No call. No message. Just an empty slot that could have gone to someone else. For private clinics, that empty chair hits differently — no buffer, no backup. Just lost revenue and a disrupted day. I put together a 60-second breakdown showing one way to fix it automatically. Want me to send it over?

---

### HVAC Email
**Subject:** `Missed calls`

> Most HVAC companies in the GTA lose jobs daily to missed after-hours calls and cold leads with no follow-up. Every missed call is a job that goes to the next contractor in search results. AI handles this automatically — instant response after hours, follow-up on cold leads, re-engagement of past customers. Want me to send it over?

---

## ⚠️ Important Notes

- **Anti-spam**: One email per lead per day maximum
- **Business hours only**: Cron set to Mon–Fri 8am–5pm
- **Random delay**: 8–20 minute wait between sends
- **STOP-30 flag**: Set to YES in sheet to exclude any lead
- **Remove credentials**: Never commit API keys or OAuth tokens

---

## 📊 Results

- 70+ decision makers contacted across 4 niches
- Deployed on Railway — runs 24/7 without manual intervention
- Niche-specific messaging routed automatically via Switch node

---

## 👤 Author

**Yassine Haigane** — AI Automation Specialist
🌐 [yassine-automations.com](https://yassine-automations.com)
💼 [github.com/haigane-ai](https://github.com/haigane-ai)

---

## 📄 License

MIT License — free to use and modify with attribution.
