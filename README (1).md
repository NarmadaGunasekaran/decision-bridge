# Decision Bridge

**One question. Right expert. Their language. Clear decision.**

> Built at **Venture Hack '26** — organised by dresden|exists & TUD|excite  
> Challenge: Connecting Expertise with Decision-Making

---

## What is Decision Bridge?

Decision Bridge is a multilingual expert routing platform that transforms how organisations make decisions.

In large global companies, critical decisions fail — not because people don't care, but because the right expert is never systematically consulted. Emails get lost. Language barriers block input. Nobody knows who was asked, what they said, or why the decision was made.

Decision Bridge fixes that.

---

## How It Works

```
Business user posts decision question
              ↓
System routes to the right domain experts
              ↓
Each expert receives it in their own language
              ↓
Experts write their assessment + set confidence score
              ↓
Business user reads plain language brief
              ↓
Approve / Reject / Escalate → logged in audit trail → Export PDF
```

---

## Live Demo

🌐 **[Try the prototype →](https://narmadagunasekaran.github.io/decision-bridge)**

**How to demo (do not refresh the browser during the session):**

1. Select **Expert user** · enter any name · choose your language · Sign in
2. Read the decision question in your language · write your review · set confidence · Submit
3. Sign out · Select **Business user** · Sign in
4. Go to **Expert reviews** · click **Generate decision brief**
5. Read the plain language summary · click Approve / Reject / Escalate
6. Go to **Audit log** · click **Export PDF**

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Multilingual routing** | Questions and responses in the user's own language — German, Spanish, Japanese, French, Mandarin, Tamil and more |
| **Dual role separation** | Business user and Expert user — separate views, separate access, no bias between reviewers |
| **Confidence scoring** | Domain-weighted scoring model with cosine similarity to detect expert consensus vs conflict |
| **Conflict detection** | Disagreements surfaced explicitly to the decision maker — never buried |
| **NIS2 compliance** | Immutable timestamped audit trail exportable to PDF — satisfies EU accountability requirements |
| **12 languages supported** | Full interface translation for both business users and experts |
| **Jira & email parsing** | Paste a Jira ticket ID or email thread — decision question extracted automatically |

---

## Why This Exists

From the challenge brief:

> *"How might we help experts, teams, and decision makers collaborate more effectively so that technical knowledge can lead to clearer, faster, and better decisions?"*

The insight behind Decision Bridge came from lived experience inside global engineering organisations — the same question asked to five people in five different languages produces five different answers, none of which reach the decision maker clearly. This platform bridges that gap.

---

## Business Case

| Value | Detail |
|-------|--------|
| **Faster decisions** | Days → Hours per decision cycle |
| **NIS2 compliance** | EU directive requires documented expert consultation and traceability |
| **SaaS model** | €2K – €25K / month · Starter · Business · Enterprise |
| **Global scale** | Works across any language, any domain, any engineering organisation |

---

## Technical Details

Built as a standalone HTML prototype — no backend, no framework, no installation required. Open the file in any browser and run the full flow.

- Role-based access — Business user and Expert user with separate screens
- Multilingual UI — 12 languages with full string translation per role
- Domain-weighted confidence scoring — custom mathematical model per decision domain
- Cosine similarity alignment — measures directional consensus across expert responses
- Audit log with PDF export — timestamped, immutable record of every action
- Jira ticket parsing — extracts decision question from ticket ID
- Email thread parsing — extracts decision question from pasted email

---

## About the Creator

**Narmada Gunasekaran**

QA Automation Engineer with 6.5 years of experience in enterprise software testing across automotive and healthcare domains. Product lead and co-creator of Decision Bridge.

- 🔗 [linkedin.com/in/narmada-g](https://linkedin.com/in/narmada-g)
- 💻 [github.com/NarmadaGunasekaran](https://github.com/NarmadaGunasekaran)
- 📍 Dresden, Germany

---

## Hackathon Context

| | |
|---|---|
| **Event** | Venture Hack '26 |
| **Organised by** | dresden\|exists & TUD\|excite |
| **Challenge** | Connecting Expertise with Decision-Making |
| **Team** | Decision Bridge |
| **Timeline** | June 5–10, 2026 · 5 days |
| **Deliverables** | Prototype · Pitch deck · Business model |

---

*Simplicity with strong value beats complexity without clarity.*
