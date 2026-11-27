# Door 8 — Thu 10 Dec 2026 · AI — what not to paste into LLMs

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ  
**Follows:** Door 7 (Secrets) — same secrets, different exfil path.

---

## Main post (copy into Slack)

```
🚪 Advent · Door 8 — AI — what not to paste into LLMs

*Why this should interest you*
Reports from **Cyberhaven**, **LayerX**, and others (2024) found a lot of **source code** and **internal business data** going into **consumer** AI accounts—mostly **copy-paste** into chat. Yesterday was *secrets in git*. Today’s trap: you don’t paste the password—you give the model **access to the whole repo** (Cursor/Claude/Copilot workspace, “read my project,” `@codebase`, full clone in context). If that tree contains `.env`, keys, or fixtures with creds, you’ve effectively **pasted those secrets into the prompt pipeline**. Same risk, nicer UX.

*Try this today*
Before your next **AI session on a work repo**:
• (1) confirm **no secrets** in tracked files (see Door 7 / gitleaks);
• (2) **scope** the agent to the folder you need, not the entire monorepo;
• (3) **delete or clear** old chats in personal AI accounts that might still hold work snippets.

*How to do better*
• Use **approved** corporate AI where policy allows; consumer chats are “shadow IT.”
• **Redact** IDs, customer data, and tokens even when “just debugging.”
• Repo access counts: **whole repo in context ≈ pasting everything you can read**.
• Paste is optional; **@file** on a config with secrets is not “metadata,” it’s the secret.
• When in doubt: ask “would I paste this in a public GitHub issue?”—if no, don’t feed the model.

*Further reading*
• [Cyberhaven Q2 2024 AI adoption & risk (PDF)](https://info.cyberhaven.com/hubfs/Content%20PDF/Cyberhaven%20Q2%202024%20AI%20Adoption%20and%20Risk%20Report%20052024.pdf)
• [gitleaks (find secrets before AI reads the repo)](https://github.com/gitleaks/gitleaks)
```

---

## Author notes

- Add **internal AI policy** URL on Confluence + Slack when approved.
- Door 7→8 pair: consider one Confluence subsection “secrets in git vs secrets in model context.”