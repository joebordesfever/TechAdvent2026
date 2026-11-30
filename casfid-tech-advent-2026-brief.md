# Casfid Tech Advent 2026 — runbook & editorial index

**Status:** Approved — editorial index locked (Nov 27, 2026)  
**Channel:** `#casfid-tech-all` · **Language:** English only · **09:00** Europe/Madrid · **Weekdays 1–24 Dec** (18 doors)  
**Tone:** Useful first; **dry empathy / light humor** where it fits (“could be us”, not mocking victims).

---

## Post template (v2 — Slack mrkdwn)

**Links always last.** Target length: **~12–15 lines** on news/security doors; **~8–11 lines** on work/wellbeing/intro/close.

```
🚪 Advent · Door N — <short title>

*Why this should interest you*
<1–3 lines: real incident from the past year, or a relatable scenario — empathy / dry humor>

*Try this today*
<one concrete action>

*How to do better*
<2–4 short bullets or 1 tight paragraph — practical advice>

*Further reading* (optional)
<link 1>
<link 2>
```

**Day 1:** Publish Door 1 with link to **Confluence index** (no pinned Slack index): https://casfidtech.atlassian.net/wiki/x/FwCgaQ

### Voice

- Hook first so people see **stakes** without inferring them.
- Humor = **relatable dread**, not punching down at breached employees.
- News hooks use **incidents from the past ~12 months** (batch-written now; no “this week” required).

### Content guardrails (unchanged)

- Security: generic advice OK; some doors link **existing** internal runbooks at the end only — no new policy via Slack.
- AI: approved patterns & don’ts; no new tooling decisions.
- Life: work-adjacent only.

---

## Editorial index — what each door is (curated)

**Hard rule:** **9–10 Dec** (Doors **7 → 8**) = **Secrets** then **AI paste** (consecutive weekdays, that order).

**18 weekdays:** Your curated set + **3 Covey habits**; **CI supply-chain** = Door **15** (21 Dec); **23–24 Dec** = Sharpen + close.

| Door | Date | Title (Slack) | Hook / angle | *Try this today* | Length |
|------|------|---------------|--------------|----------------|--------|
| **1** | Tue 1 Dec | Welcome to Tech Advent | Meta: hooks, humor, links at end; **Confluence** index | Open Confluence index; pick ~1 door/week | Short |
| **2** | Wed 2 Dec | Be proactive | **Covey Habit 1** — respondability vs “that’s just how it is” | Fix **one** small thing you’ve been blaming on “process” that you can change today | Short |
| **3** | Thu 3 Dec | Social engineering — one red flag | **Scattered Spider–style (2024):** urgency, MFA fatigue, fake IT | Verify urgent asks in a **second channel** before click/approve | News |
| **4** | Fri 4 Dec | Definition of done | Scenario: “merged” ≠ shippable | Add **outcome + evidence** DoD lines on active ticket (pairs with Door 6) | Short |
| **5** | Mon 7 Dec | Passwords, MFA & infostealers | **Snowflake / UNC5537 (2024):** infostealers, MFA off | Enable **app-based MFA** on top work login | News |
| **6** | Tue 8 Dec | How to test | Happy path / regression (pairs with Door 4 DoD) | Write **happy path + one fail + one regression** for current ticket; run happy path before merge | Medium |
| **7** | Wed 9 Dec | Secrets — not in chat/repos | **GhostAction (Sep 2025):** **~3,325** secrets exfiltrated via malicious GitHub Actions | Scan or review one repo for **hardcoded secrets**; check recent workflow file changes | News |
| **8** | Thu 10 Dec | AI — what not to paste into LLMs | **Cyberhaven / LayerX (2024):** paste **or whole-repo** context (`.env`, keys) | Scope agent to folder; scan for secrets (Door 7); clear old personal AI chats | News |
| **9** | Fri 11 Dec | Async update clarity | Scenario: wall-of-text thread | Post **headline + 3 bullets + “I need: …”** | Short |
| **10** | Mon 14 Dec | AI — verify before ship | **Slopsquatting / agent skills** — hallucinated packages & commands | **Verify** one AI-suggested command/package before run (registry, official docs) | Medium |
| **11** | Tue 15 Dec | When the password manager gets hit via GitHub | **1Password (Nov 2026):** employee **GitHub** → malicious deploy → customer metadata; vaults safe; **phishing** risk + report near-misses | Treat vendor recovery/invite emails as hostile; **report** weird GitHub/phish (internal channel) | News |
| **12** | Wed 16 Dec | AI — agentic engineering | **Many agents, one goal** — dev (code, QA, review, tests) or marketing (copy, design, mail, tracking); **Grok** as example | Sketch **3 roles** + handoffs for one real task; run **one** role in an agent today | Medium |
| **13** | Thu 17 Dec | Synergize — better together | **Covey Habit 6** — team > solo heroics; ties to Door 12 roles | Add **second voice** (agent role or async human) on one task you’d solo-ship | Short |
| **14** | Fri 18 Dec | AI — the book, the teacher (learn) | Learn *with* AI without outsourcing understanding | **Explain-back** prompt: “quiz me, then correct gaps” on one topic | Medium |
| **15** | Mon 21 Dec | The PR that steals your CI secrets | **wfx-loot (Nov 2026):** **`docs: dependency audit notes`**, **~4,837** hijacked accounts, **~1,800+** repos ran stealer, deleted runs | Search org for **`wfx-docs`** / that PR title; **rotate** secrets reachable from Actions if unsure | News |
| **16** | Tue 22 Dec | AI — how to doc | Docs as context for humans **and** agents; **Google style + Diátaxis** | Run **documentation prompt** on one repo/service; verify facts before commit | Medium |
| **17** | Wed 23 Dec | Sharpen the saw | **Covey Habit 7** — renewal before holidays | Block **30 min** for learning or rest **without guilt** | Short |
| **18** | Thu 24 Dec | Great festivities & one habit | Close — warm sign-off | Pick **one** door to keep in January; happy end-of-year festivities | Short |

### Weekly balance (by theme)

| Week | Doors | Mix |
|------|-------|-----|
| **1–4 Dec** | 1–4 | Welcome · Covey · SEC · **DoD** |
| **7–11 Dec** | 5–9 | SEC · **test** · **secrets → AI paste** · async |
| **14–18 Dec** | 10–14 | AI · SEC · AI · **Synergize** · AI |
| **21–24 Dec** | 15–18 | SEC (wfx-loot) · AI doc · **Sharpen** · **close** |

### Theme totals

| Theme | Count | Doors |
|--------|-------|--------|
| Security / incidents | 5 | 3, 5, 7, 11, 15 (+ paste risk on 8) |
| AI | 5 | 8, 10, 12, 14, 16 |
| Covey | 3 | 2, 13, 17 |
| Work | 3 | 4, 6, 9 |
| Meta | 2 | 1, 18 |

### Suggested further-reading (when drafting)

| Door | External anchor (examples) |
|------|----------------------------|
| 3 | CISA Scattered Spider / social engineering guidance |
| 5 | Mandiant UNC5537; Snowflake MFA guidance |
| 7 | GitGuardian GhostAction; GitHub secret scanning blog |
| 8 | Cyberhaven Q2 2024; internal AI policy link |
| 10 | Aikido slopsquatting & agent-skills posts; OWASP Top 10 for LLM apps |
| 11 | 1Password Nov 2026 blog; BleepingComputer; clickjacking (optional); **internal security report** |
| 15 | Aikido wfx-loot; BleepingComputer / The Hacker News (Nov 2026); StepSecurity WFX Phantom |

---

## Confluence index (canonical)

**Page:** [Tech Avent 2026](https://casfidtech.atlassian.net/wiki/x/FwCgaQ) · space `ETTECHDOC` · page id `1772093463`  
Slack Door 1 links here; expand per-door sections on Confluence as you publish.

---

## Pre-launch checklist

1. [x] Teammate feedback on tone & structure
2. [x] Approve editorial index (this table)
3. [x] Draft all 18 in v2 template; [ ] verify incident facts + links
4. [ ] Add internal links (MFA, AI policy, security report) on doors 5, 8, 11
5. [ ] Schedule 09:00 Madrid in `#casfid-tech-all`
6. [ ] 1 Dec: Door 1 + Confluence index linked

---

*Planning doc — not official Casfid policy.*