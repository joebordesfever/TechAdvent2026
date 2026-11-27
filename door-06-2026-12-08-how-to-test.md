# Door 6 — Tue 8 Dec 2026 · How to test

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ  
**Pairs with:** Door 4 (Definition of done) — DoD says *what* “done” means; this door is *how you show it*.

---

## Main post (copy into Slack)

```
🚪 Advent · Door 6 — How to test

*Why this should interest you*
Door 4 was about *definition of done*. Testing is how you *back that up*. Industry shorthand: a **happy path** check proves the main journey works when inputs are valid; **regression** checks that your change didn’t break what already worked; **smoke** is the tiny “does it even start?” pass before you invest an hour. None of that requires a cathedral of E2E tests—often it’s one manual walk-through plus the one automated file that actually touches your diff. Testing shows *presence* of bugs, not their absence—a green happy path is necessary, not sufficient.

*Try this today*
For your current ticket, write **three lines** (ticket or PR is fine):
• (1) *happy path* — role + URL + what you did;
• (2) *one thing that should fail* (bad input, denied role, empty field);
• (3) *one thing you’re afraid to break* (regression).
Run the happy path before you merge—even if that’s “clicked save and saw the banner.”

*How to do better*
• **Match effort to risk:** payment, auth, permissions → at least happy + denied + regression; typo in copy → happy path may be enough.
• On Enterticket changes, **`/htt`** (our Cursor command) turns the *diff* into a paste-ready **How to test**.
• Automate what repeats; keep **exploratory** manual passes for weird UI—and for December merges, manual smoke beats “we’ll test in prod.”
• If DoD says “tested,” the PR should say *how*, not just “OK locally.”

*Further reading*
• [web.dev — What testing is](https://web.dev/learn/testing/get-started/what-testing-is)
• Challenge: have AI read and execute how to test guidelines (in a pipeline?)
```

---

## Author notes

- **Length:** medium work door; links at end only.
- **Confluence (Door 6):** add link to `enterticket-src/.cursor/commands/htt.md` summary + mini example TC-01 / AUTO-01; optional: happy path vs regression one-pager.
- **Door 4 rewrite:** consider aligning DoD line to “PR includes How to test (happy / denied / regression)” instead of vague “test in CI.”