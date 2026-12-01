# Niche agent workspace (working name)

> A Yoji-style "agentic workspace", rebuilt deep for one ICP instead of wide for everyone.

## 1. The idea in one line
One desktop/web app where a specific type of professional sees their **agents, inbox, tasks, calendar and docs** in one place, with agents and integrations pre-built for *their* job.

## 2. Reference product: yoji.sh
| | Yoji |
|---|---|
| What | "Minimal agentic workspace": Agents, Inbox, Tasks, Calendar, Docs |
| Platform | Desktop (Mac/Win/Linux), v0.1.4, open source (firecrawl/yoji) |
| Integrations | Slack, Asana, Google Calendar, "Capy Captains" agents |
| Data | Backend you own, tokens encrypted at rest |
| Pricing | None shown (free/OSS) |
| Who | Not stated, general knowledge workers |

**Gap we exploit:** generic shell + agents tied to Capy. No domain workflows, no domain integrations, no clear buyer.

## 3. Candidate ICPs (pick one)
| # | ICP | Their mess today | Killer agent | Why they pay |
|---|---|---|---|---|
| A | Small agencies (marketing/dev, 3-20 ppl) | Client Slack, ClickUp, Gmail, invoices everywhere | Client-status agent: drafts weekly client updates, flags scope creep | Hours = money; billable time recovered |
| B | Indie SaaS founders | Support, Stripe, PostHog, GitHub, Twitter | Morning brief: churn, bugs, support, MRR in one view | Already pay for 10 tools; one fewer tab is easy sell |
| C | Recruiters / small staffing firms | ATS, LinkedIn, email, calendar juggling | Pipeline agent: chases candidates, schedules, updates ATS | Per-placement fees are large; speed wins |
| D | Real estate agents | Leads from portals, WhatsApp, showings, docs | Lead follow-up agent + showing scheduler | 1 extra deal/yr pays for years of subscription |
| E | Roblox / indie game studios | Discord, Roblox analytics, Trello, devlogs, DevEx | Community + live-ops agent: Discord triage, update notes, metrics | Fast-growing, under-served, creators earn real money |

## 4. Next steps
- [ ] Pick ICP
- [ ] 10 customer conversations (script in `docs/interviews.md`)
- [ ] Pick 3 must-have integrations for that ICP
- [ ] Clickable prototype / landing page + waitlist
- [ ] Decide: fork Yoji (OSS) vs build fresh
