# Door 5 — Mon 7 Dec 2026 · Passwords, MFA & infostealers

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ

---

## Main post (copy into Slack)

```
🚪 Advent · Door 5 — Passwords, MFA & infostealers

*Why this should interest you*
In 2024, campaign **UNC5537** hit **Snowflake customer** accounts—not by “hacking Snowflake the company,” but by reusing **usernames and passwords stolen from employees’ own machines** (infostealer malware). Many accounts had **no MFA**; some creds were still valid years after the theft. Ticketmaster-scale names were in the headlines. You don’t have to be careless—one infected laptop and a reused password can put **cloud data** one login away. None of us want to learn that in a Mandiant report with our employer’s vendor in the footnotes.

*Try this today*
Turn on **app-based MFA** (TOTP, not SMS if you can help it) on the **one account** that matters most for your job—usually corporate SSO, Google/Microsoft, or cloud console. While you’re there: **unique password** for that account in your password manager (no recycling the personal Netflix password).

*How to do better*
• **MFA beats leaked passwords**; leaked passwords beat no MFA.
• Infostealers harvest browsers and managers—don’t stay logged into work SaaS on a personal PC you game on.
• **Rotate** if you ever had malware on a machine that touched work logins; “I changed it later” is fine—later starts today.
• Work on sensitive data: prefer **short-lived SSO**, not long-lived API keys on a sticky note (Door 7 is about those).

*Further reading*
• [Google/Mandiant — UNC5537 & Snowflake customer instances](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion)
• [Your Data on the Dark Web: How to Find It Without Ever Opening Tor — Hive Security](https://hivesecurity.gitlab.io/blog/your-data-on-the-dark-web-how-to-find-it/)
```

---

## Author notes

- **Length:** news door (~12–15 lines).
- Add **internal MFA / device policy** link on Confluence Door 5 when available (not in Slack until confirmed).
- Pair mentally with Door 11 (password managers + reporting)—different angle (infostealer vs clickjacking).