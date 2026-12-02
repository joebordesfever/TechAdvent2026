# Candidate door — Proofs that it works

**Status:** Open draft — **do not publish** until you pick a slot (or drop it).  
**Not tied to:** Door 4 (DoD) or Door 6 (How to test). Same neighbourhood, different ask.  
**Channel / send / index:** unset on purpose.

---

## Main post (copy into Slack)

```
🚪 Advent · Door — Proofs that it works

*Why this should interest you*
A few teams spent a year *un-learning* the old rules: almost nobody reviews PRs; in a lot of cases the author barely glances either. When you submit code to a human, you feel responsible for understanding it. When you know nobody will look—including, increasingly, an agent that wrote it—it’s much easier to cut that corner too. Review was never only “find the bug.” It was peer pressure to *know* the change. The tempting move is to call the AI-native camp hype and keep 2019 process. The other tempting move is to copy them. Both skip the actual question: if the diff is no longer the shared artefact, **what is?**

*Try this today*
On your next PR, attach a **proof pack** that it works—receipts a stranger could replay, not “tested locally”:
• happy path (who / where / what you saw)
• one thing that *should* fail
• one screenshot, log, or command output

*How to do better*
• If review is thin, **evidence has to get thicker.** “LGTM” on unread agent code is theatre; a replayable proof is not.
• Old codebases were already messy. Agents will keep the windows broken unless we make “show it works” cheaper than “hope it works.”
• Don’t take any old ritual for granted. Erase the whiteboard when the evidence changes. Today’s bet: the PR is the place we **upload proofs**, not the place we pretend we read every line.

*Further reading*
• https://www.manager.dev/newsletter/i-reversed-almost-every-decision-this-year
• https://www.manager.dev/newsletter/the-broken-windows-theory-of-coding-agents
```

---

## Author notes

- **Intent:** propose a habit (proofs on the PR), not a new review policy. Leave Door 6’s happy/fail/regression teaching alone unless you later merge the ideas.
- **Source mix:** Ido’s “I reversed almost every decision” (review as peer pressure; 99% unreviewed; don’t dismiss AI-native as hype; wipe the whiteboard) + broken-windows / agents (pre-agent software already sucked; reviews aligned *how we work*; if agents write it, line-by-line taste matters less than outcomes).
- **Tone:** “could be us,” not “those reckless startups.” Proposal, not mandate.
- **Open questions for you:** calendar slot (or never); whether proof packs should mention `/htt`; whether Casfid wants this as optional experiment vs Door 6 replacement.
