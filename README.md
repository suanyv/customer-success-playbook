# GlanAir Customer Success Playbook — SaaS Journey Edition

The GlanAir plays, organised the way a SaaS customer success team runs the journey:
**Sales handoff → Onboarding → Training content → Account health → Churn intervention → Product feedback → Growth.**
Different product (physical DTC instead of software seats), identical logic. Each play: **Trigger → Action → Owner → Success metric**, plus the SaaS-CS equivalent it maps to.

> **Context:** I ran the GlanAir pilot by hand and mostly reactively, then wrote this playbook from what I learned. The plays describe how I would run the operation proactively and at scale. The metrics are targets unless marked as pilot results.

---

## Stage 1 — Sales-to-Success handoff

**Trigger:** Opportunity moves to Closed Won.
**Action:** Success takes ownership within 1 hour — order confirmed, expectations set (delivery, what happens next), context from the sales conversation carried over so the customer never repeats themselves.
**Owner:** Customer Success Lead.
**Success metric:** 100% of new customers contacted within 1 hour of close; zero "who are you?" moments.

*SaaS equivalent:* the handoff from Sales after discovery — aligned on needs, expectations, and next steps so the transition feels seamless.

## Stage 2 — Onboarding

**Trigger:** Order confirmed.
**Action:** Understand the customer's situation before pushing product detail — what problem are they solving (damp room, allergies, drying clothes), what does success look like for them. Then quick wins first: set up the one or two features that solve their immediate pain instead of overwhelming them with everything. Leave them with something they can refer back to — a short walkthrough video of the features that matter for their use case — and guide them through warranty registration in the portal so the admin is done before they need it. Follow up on a schedule to catch blockers early.
**Owner:** Customer Success Lead.
**Success metric:** Time to first value (customer running confidently, unprompted); first-week confusion cases trending down.

*SaaS equivalent:* leading onboarding after handoff — discovery first, quick wins first, a reference artifact after every session, follow-ups until the customer is independent.

## Stage 3 — Training content & self-serve

**Trigger:** The same confusion arrives twice.
**Action:** Build the asset once, deploy it forever. Flagship example: the defrost-cycle walkthrough video — the unit goes quiet during defrost, customers assumed it was broken, so a short video explaining exactly what it does turned a panic-message pattern into self-serve reassurance. Each recurring question became a knowledge-base entry (15 built, each traceable to a source case), feeding the AI agent so the next customer never has to ask.
**Owner:** Customer Success Lead.
**Success metric:** Deflection rate up, repeat-question volume down. Estimate from the pilot: around 50% of pre-sale questions could have been handled by self-serve content or the AI agent.

*SaaS equivalent:* creating training tools — instructional videos, onboarding content, help docs — that scale customer knowledge beyond 1:1 sessions.

## Stage 4 — Account health

**Trigger:** Case activity, or the absence of it — scored continuously.
**Action:** Health status computed as green / yellow / red from behavioural risk signals, not just satisfaction scores. Two signals proved most predictive: a customer asking about the defrost cycle (confusion that precedes a return attempt), and a customer going quiet after purchase (disengagement that precedes giving up). Either flips the account to yellow or red. Colour determines cadence: green = normal, yellow = check-in within 24h, red = immediate proactive outreach.
**Owner:** Customer Success Lead.
**Success metric:** Zero red accounts without a logged outreach; CSAT at 4.5 or above. Pilot result: five of the six recorded scores were 5/5.

*SaaS equivalent:* engagement-based health scoring — feature-adoption gaps and usage drop-offs as churn predictors, monitored so the team acts on signal, not surprise.

## Stage 5 — Proactive churn intervention (the defrost play)

**Trigger:** Account flips yellow/red on a churn-predictive signal — a defrost question, post-purchase silence, or a return enquiry.
**Action:** Don't wait for the return request. Reach out first with the specific fix for their specific confusion — the walkthrough video plus the troubleshooting FAQ — so the retention conversation happens before the customer has decided to leave. Not every churn risk gets the same treatment: understand what changed in their engagement, address that, agree next steps, follow up to confirm it landed.
**Owner:** Customer Success Lead.
**Success metric:** Return attempts intercepted before escalation; retention conversations initiated pre-decision rather than post-complaint.

*SaaS equivalent:* identifying churn risk from usage signals and intervening with an action plan before renewal is in question — catch it early, don't wait.

## Stage 6 — Product feedback & feature requests

**Trigger:** A case reveals a product gap, recurring confusion, or a customer asks for something the product doesn't do.
**Action:** First understand the business goal behind the request — often another existing path achieves the same outcome. If not, document the use case clearly and pass it to the product side. Stay transparent with the customer; never promise a feature or a timeline that can't be guaranteed. Recurring confusion gets the same treatment: categorise, log, and when a pattern hits twice, ship a fix (content or product). Three process improvements shipped this way.
**Owner:** Customer Success Lead → internal team.
**Success metric:** Feedback items traced from case → change shipped; category volume shrinking after each fix; zero over-promises.

*SaaS equivalent:* being the voice of the customer to Product — feedback gathered from the front line, communicated with the use case attached, expectations managed honestly.

## Stage 7 — Growth & expansion

**Trigger:** Stock-out with live demand (the DTC version of a capacity limit), or a healthy repeat-purchase signal.
**Action:** Never lose the demand — waitlist the customer, notify on restock, convert. Built after 5 opportunities were lost to stock-outs with no capture mechanism; the fix turns lost revenue into pipeline.
**Owner:** Founder / Operations.
**Success metric:** Waitlist conversion rate post-restock vs. the baseline 0%.

*SaaS equivalent:* spotting revenue-growth opportunities inside existing accounts — expansion isn't a pitch, it's noticing unmet demand you already own.

---

## KPI definitions

| Metric | Definition | Target |
|---|---|---|
| Time to first contact | Close → first Success touch | <1 hour |
| Response time | Case open → first reply | <30 min |
| Resolution rate | Cases closed without reopening | >95% |
| CSAT | Avg satisfaction on resolved cases | ≥4.5 |
| Deflection rate | Inquiries self-served via video / FAQ / AI agent | Growing |
| Saves | Return attempts intercepted pre-decision | Tracked per intervention |
| Health coverage | Accounts with a current green/yellow/red status | 100% |

## Related
- [glanair-ops-case-study](https://github.com/suanyv/glanair-ops-case-study) — the system these plays run on
- [glanair-sql-analysis](https://github.com/suanyv/glanair-sql-analysis) — the queries behind the metrics
- [api-troubleshooting-fundamentals](https://github.com/suanyv/api-troubleshooting-fundamentals) — API/OAuth troubleshooting companion project
