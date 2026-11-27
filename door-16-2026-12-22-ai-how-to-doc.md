# Door 16 — Tue 22 Dec 2026 · AI — how to doc

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ

---

## Main post (copy into Slack)

```
🚪 Advent · Door 16 — AI — how to doc

*Why this should interest you*
Agents and chat models are only as useful as the **context they can read**. A README that says “see Confluence” (404), a runbook with no **owner**, or a service with no **how to run locally** means every session starts with archaeology—yours and the model’s. Good docs are **APIs for humans and bots**: stable headings, facts in the repo, “last verified” dates on volatile bits. December is a fair time to gift **future you** one page that stops the daily “where was that again?”

*Try this today*
On **one** repo or service you touch often, paste this **documentation prompt** (pick *one* Diátaxis type; replace the placeholders; **you** verify facts before commit):

    you are a technical documentation expert who follows Google developer documentation style guide (https://developers.google.com/style) and uses Diátaxis (https://diataxis.fr/) to create documentation pages.
    Write a Tutorial|How-To guide|Explanation|Reference about the next content
    {write the content here}

*How to do better*
• Put **run paths** next to code—not only in Confluence—so agents with repo scope see them (Door 8: no secrets in those snippets).
• LLM models are trained in human readable documentation, they are good at it, so write for humans, we aren't good at reading their docs.
• **Diátaxis:** don’t mix tutorial prose with reference tables in one page—split or label clearly.
• Door 12: a **docs agent role** in the pipeline after code, before merge.
• Outdated doc worse than none—**date stamp** or delete.

*Further reading*
• [Google developer documentation style guide](https://developers.google.com/style)
• [Diátaxis](https://diataxis.fr/)
```

---

## Author notes

- Confluence: store the documentation prompt + Diátaxis cheat sheet; enterticket AGENTS.md cross-link if useful.
- Pairs with Door 4 (DoD can include “doc updated”).