# Door 10 — Mon 14 Dec 2026 · AI — verify before ship

**Channel:** `#casfid-tech-all`  
**Send:** 09:00 Europe/Madrid (scheduled)  
**Index:** https://casfidtech.atlassian.net/wiki/x/FwCgaQ

---

## Main post (copy into Slack)

```
🚪 Advent · Door 10 — AI — verify before ship

*Why this should interest you*
Models are **confident** when they’re **wrong**. Attackers now register packages with names LLMs **invent**—**slopsquatting**—and wait for your `npm install` (campaigns like **PhantomRaven** have racked up huge download counts). Agent **skill files** have spread commands for packages that **never existed** until someone squatted the name—e.g. a conflation of two real tools into `react-codeshift`. Same story for **`curl | bash`** and configs copied from chat. You didn’t “paste secrets” (Door 8)—you **shipped** a hallucination. The person on-call at 2 a.m. is still you.

*Try this today*
Take **one** AI-generated **command, dependency name, or config snippet** you were about to run—and **verify it** before you execute: registry page, official docs, known publisher, or your org’s golden path. If the package didn’t exist last week, assume hostility until proven otherwise.

*How to do better*
• **Human owns the merge**—AI suggests, you attest.
• Agentic tools (Door 12): constraints up front; **verify** before “apply all.”
• Wrong in prod? Fix, postmortem—don’t treat “the AI did it” as closure.

*Further reading*
• [Aikido — slopsquatting](https://www.aikido.dev/blog/slopsquatting-ai-package-hallucination-attacks) (AI package hallucinations)
• [Aikido — agent skills & hallucinated `npx` commands (2026)](https://www.aikido.dev/blog/agent-skills-spreading-hallucinated-npx-commands)
• [OWASP — Top 10 for LLM applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
```

---

## Author notes

- **Hook:** slopsquatting / agents—evergreen pattern, current examples (no “2024 report” framing).
- Confluence: add internal “verify AI output” checklist if one exists.