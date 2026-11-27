# Door 4 — Fri 4 Dec 2026 · Definition of done

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ  
**Related:** Door 6 (*How to test*) — DoD names *what*; testing shows *you checked it*.

---

## Main post (copy into Slack)

```
🚪 Advent · Door 4 — Definition of done

*Why this should interest you*
“Done” is a team contract: when everyone means the same thing, you stop re-opening tickets because “I thought merged was enough” or “nobody said we had to test permissions.” A thin **definition of done (DoD)** on the ticket or PR is that contract in writing—not a Scrum lecture, just *what must be true* before you move on. *How* you prove it (happy path, a failing case, a targeted test run) is Door 6; today we nail the *what*.

*Try this today*
On your active ticket, add **two DoD lines** you’d stand behind before closing:
1. One **outcome** — e.g. “promoter sees X on admin after save.”
2. One **evidence** — e.g. “How to test in PR” or “happy path checked on venta.local for role Y.”

*How to do better*
• Keep DoD on the **ticket/PR**, not in chat archaeology.
• **Outcome ≠ activity:** “PR merged” is not DoD; “buyer can complete checkout with wallet” can be.
• If security, ops, or docs care—put it in DoD now.
• Prefer **three short lines** over a checklist nobody scrolls.

*Further reading*
• [What is a Definition of Done?](https://www.scrum.org/resources/what-definition-done)
```

---

## Author notes

- **Tone:** contract/clarity, not blame for prod incidents.
- **Door 6 callback:** explicit split *what* (4) vs *how to prove* (6); no `/htt` name-drop here (6 owns that).
- Confluence Door 4: example DoD template (outcome + evidence lines).