# Door 11 — Tue 15 Dec 2026 · When the password manager gets hit via GitHub

**Index title (Confluence / runbook):** Password managers, GitHub & reporting — Slack headline below.

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ  
**Hook incident:** 1Password — Nov 2026 — compromised **employee GitHub** → malicious backend deploy → customer metadata (not vaults).

---

## Main post (copy into Slack)

```
🚪 Advent · Door 11 — When the password manager gets hit via GitHub

*Why this should interest you*
In **November 2026**, **1Password** disclosed that an attacker got into an **employee’s corporate GitHub account**, pushed **malicious code** into backend services, and copied **customer account metadata** (names, emails, some invite/recovery-related tokens). **Vault passwords and Secret Keys were not taken**—the vault crypto held. But none of us would want to be the employee who learns their **GitHub session** was the blast door. And for customers, the fallout is **trust**: attackers now have a fresh list for **phishing** that *looks* like 1Password (“secure your account after the breach… click here”). Same week you’re merging before the holidays. **Your** GitHub and **your** users’ inboxes are more connected than we like to admit.

*Try this today*
• (1) Treat **unexpected** vendor **invite / recovery / verify** emails as hostile—open the app or official site yourself, not the link.
• (2) If you nearly fell for one, or something felt off on **corporate GitHub**—**report** via internal security (near-miss = signal, not shame).

*How to do better*
• **Corporate GitHub** is attack surface: MFA, no shared tokens, review **what CI can deploy**.
• Door 7 still applies: **secrets in repos** + stolen dev account = very bad week at a security company.
• Door 5: MFA on GitHub/SSO; don’t reuse personal passwords on work GitHub.
• Browser **autofill/clickjacking** on managers is a **separate** risk—update extensions; copy/paste on untrusted sites.
• Vendor incident? Confirm on the **official blog**—scammers race ahead of real comms.

*Further reading*
• [1Password — incident update (Nov 2026)](https://1password.com/blog/update-on-nov-2026-security-incident)
• [BleepingComputer summary](https://www.bleepingcomputer.com/news/security/1password-customer-data-stolen-after-employee-github-account-breach/)
• [DEF CON — password-manager clickjacking (different issue, 2025)](https://www.bleepingcomputer.com/news/security/major-password-managers-can-leak-logins-in-clickjacking-attacks/)
• [Next Level Phishing Emails (Reply-Chains)](https://casfidtech.atlassian.net/wiki/spaces/ETTECHDOC/pages/708149290)
• [CASFID Password manager](https://passwd.casfid.com/)
```

---

## Author notes

- **Primary narrative:** teammate ask (GitHub → major PM vendor → empathy + phishing + report).
- Confluence: internal security report URL; optional clickjacking detail.