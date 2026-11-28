<div align="center">

<img src="assets/banner.jpeg" alt="Covered: Shifts covered. Fairly." width="100%">

<br>

![Hackathon](https://img.shields.io/badge/Agent_Stack_48-Hackathon-0B1F4D?style=for-the-badge)
![Track](https://img.shields.io/badge/Track_01-Specialized_AI_Agents-3B6FE0?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Building-34D399?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)

### An AI agent that heals work schedules for small businesses.
When someone can't make their shift, Covered finds a replacement who fits the work rules, negotiates the swap over chat, and explains every decision.

[🎬 Demo video](#) &nbsp;•&nbsp; [🌐 Live demo](#) &nbsp;•&nbsp; [📊 Benchmark](#-proof-not-promises) &nbsp;•&nbsp; [👥 Team](#-team)

</div>

---

## 🔥 The problem

Picture a coffee shop with four employees. It is 9:30 PM, and the opening barista texts: *"Sorry boss, I have a fever, I can't come in tomorrow."*

What happens next is the same in almost every small business:

| What goes wrong | Why it hurts |
|---|---|
| 📱 **The owner scrambles in a group chat.** They message people one by one and wait. | The gap is filled in hours, not minutes, often at the last moment. |
| ⚖️ **The same people get asked every time.** Whoever answers fastest becomes the default replacement. | Quiet overload, resentment, and burnout for the most reliable staff. |
| ⏱️ **Nobody checks the work rules.** Weekly hours, rest between shifts, and overtime are tracked in the owner's head. | Employees end up on back-to-back shifts, and the owner takes on risk without noticing. |
| ❓ **No one can explain why.** "Why do I always get the night shift?" has no real answer. | Employees feel the schedule is unfair, and trust drops. |

Existing HR and scheduling tools are built for larger companies. Small owners don't have the time to learn them, so the group chat stays.

## 💡 The solution

**Covered lives where small businesses already work: in chat.** It turns the "someone's sick" moment into a managed process.

| Problem | How Covered solves it |
|---|---|
| Slow, manual search for a replacement | The agent finds valid candidates instantly and contacts them for the owner. |
| The same people always asked | Candidates are ranked by remaining hours, rest time between shifts, and **who was asked least recently**. |
| Work rules ignored | A **deterministic solver** checks every candidate against the business's configured rules. The AI model never decides the schedule. |
| Candidate declines or doesn't answer | The agent waits, moves to the next candidate, and **escalates to the owner** if nobody is left. |
| Agent acting without oversight | The owner gets a **final approve / reject** step before any change is applied. |
| "Why did I get this shift?" | Employees can ask in chat and get an answer built from real data and the rule that was applied. |

### 💬 Example flow

```text
Budi (employee):  Sorry boss, I have a fever, can't make Wednesday evening.

Covered → Siti:   Hi Siti, Budi is out for Wednesday 15:00–23:00.
                  Can you cover it? It keeps you at 38h this week.

Siti:             Sorry, I can't.

Covered → Andi:   Hi Andi, can you cover Wednesday 15:00–23:00?
                  You have 12h of rest before it and 34h scheduled this week.

Andi:             Sure!

Covered → Owner:  Proposed swap: Andi replaces Budi on Wed evening.
                  Rules checked: max weekly hours, minimum rest between shifts.
                  [ ✅ Approve ]  [ ❌ Reject ]
```

## 🧠 How it works

| | Stage | What Covered does |
|---|---|---|
| 🧩 | **Reason** | Understands free-text messages and computes valid replacements with a constraint solver. |
| 🔌 | **Connect** | Talks to employees and the owner through chat, and keeps every step in a database. |
| ⚡ | **Act** | Offers the shift, handles declines and timeouts, and asks the owner for approval. |
| ✅ | **Prove** | Logs and explains every decision, and measures rule violations in a benchmark. |

### Design principles

- 🛡️ **The LLM never decides the schedule.** Gemini only understands messages and writes replies. The solver makes every scheduling decision.
- 📋 **Rules are explicit configuration, not model opinion.** The agent names which rule it applied. Covered is not legal advice.
- 🧑‍⚖️ **Human in the loop.** The owner has the final say.
- 🔍 **Explainable by default.** Every decision is recorded in an audit log.

## 📊 Proof, not promises

We run the same disruption scenarios in two modes and count schedules that break the configured work rules.

| Mode | Scenarios | Rule violations |
|---|---|---|
| 🤖 LLM only | TBD | TBD |
| 🛡️ LLM + solver (Covered) | TBD | TBD |

> Results are filled in after the benchmark run during the build.

## 🧰 Tech stack

![Gemini](https://img.shields.io/badge/Gemini-8E75FF?style=for-the-badge&logo=googlegemini&logoColor=white)
![OR-Tools](https://img.shields.io/badge/OR--Tools_CP--SAT-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

## 👥 Team

<div align="center">

<img src="assets/team.jpg" alt="Team Covered" width="70%">

</div>

| Name | Role |
|---|---|
| **M. Vasco Al Ghazi** | Builder |

Built during **Agent Stack 48** (Dec 11–13, 2026).

## ⚠️ Limitations

- Demo data uses fictional employees.
- Work rules are configurable examples, not a substitute for local labor law advice.
- Telegram is used for the demo. The messaging layer is designed so WhatsApp Business API can replace it in production.

## 📄 License

MIT
