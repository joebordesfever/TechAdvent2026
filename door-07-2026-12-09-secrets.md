# Door 7 — Wed 9 Dec 2026 · Secrets — not in chat/repos

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ  
**Next door:** Door 8 (AI paste) — consecutive; read both.

---

## Main post (copy into Slack)

```
🚪 Advent · Door 7 — Secrets — not in chat/repos

*Why this should interest you*
**GhostAction** (2025) showed how boring it gets: malicious **GitHub Actions** workflows in hundreds of repos hoovered **thousands of secrets**—PyPI tokens, AWS keys, the works. GitHub’s own stats talk about **tens of millions** of secret leaks in a year. The classic self-own is smaller: a `.env` in a commit, an API key in Slack, `password=…` in a test fixture. Once it’s in git history or chat, consider it **public**—rotation, not “we’ll delete the branch.”

*Try this today*
On **one repo you touched recently**: run a quick **secret scan** (or check CI already does), and confirm **no secrets in the last few commits** you care about. If you only have five minutes: search the repo for patterns like `password`, `api_key`, `BEGIN PRIVATE`, and `.env` tracked by git.

*How to do better*
• **Never** commit secrets; use CI/env stores; add `.env` to `.gitignore` and mean it.
• **Review workflow file changes** in PRs like application code—GhostAction lives there.
• Paste in Slack/DM? Same as paste in repo—**rotate** if it was real.
• Found something? Fix + rotate; Door tomorrow is about AI—same secrets, different pipe.

*Further reading*
• GitGuardian — [GhostAction campaign](https://www.gitguardian.com) (search “GhostAction” for their write-up)
• [gitleaks](https://github.com/gitleaks/gitleaks) — secret scanner for repos & CI
• [GitHub — secret scanning & push protection](https://github.blog/security/application-security/next-evolution-github-advanced-security/)
• **Use a password/secrets management application** (Door 11)
```

---

## Author notes

- Replace GitGuardian URL with exact post if you pin one on Confluence.
- Internal: link org scanner policy on Confluence Door 7.