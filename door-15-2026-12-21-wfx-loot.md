# Door 15 — Mon 21 Dec 2026 · The PR that steals your CI secrets (wfx-loot)

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ

---

## Main post (copy into Slack)

```
🚪 Advent · Door 15 — The PR that steals your CI secrets

*Why this should interest you*
In **November 2026**, the **wfx-loot** campaign used **thousands of compromised GitHub accounts** to open innocent-looking PRs—title like **`docs: dependency audit notes`**—and slip in workflows that **steal Actions secrets** (cloud tokens, npm, PyPI, AWS). In repos where the payload ran, attackers often **deleted the workflow run** so the log looks clean. Many probes never merged; many orgs never noticed. If you’re merging before the holidays: *boring PR titles are not automatically safe.* None of us want to be the person who approved “just docs” and fed the keys to a script that scrubbed its own tracks.

*Try this today*
In org repos you care about, search (GitHub code search or your usual tooling) for:
• PR title **`docs: dependency audit notes`**
• branch **`wfx-docs`**
• commits **`ci: refresh build cache`**, **`chore: add dependency audit workflow`**

Nothing found? Still worth confirming **who can approve workflow changes** and whether secrets are scoped tighter than “everything in prod.”

*How to do better*
• Treat **new/changed** `.github/workflows/**` like auth code—always in review.
• If a probe or payload **might** have run: assume **secrets reachable from Actions are burned**—rotate.
• Stolen **GitHub token** on an employee account (Door 11’s 1Password story) and **malicious workflow** (this campaign) rhyme: dev identity = supply chain.
• Door 7: don’t leave secrets in repos for Actions to leak in the first place.

*Further reading*
• [Aikido — wfx-loot campaign](https://www.aikido.dev/blog/compromised-github-accounts-push-ci-secret-stealer-to-tens-of-thousands-of-repositories)
• [StepSecurity — WFX Phantom](https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer)
• [The Hacker News](https://thehackernews.com/2026/11/4837-hijacked-github-accounts-ran-ci.html)
```

---

## Author notes

- **Length:** news door; link to Door 11 + 7 lightly.
- Confluence: org search results / rotation playbook if applicable.