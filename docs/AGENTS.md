# Agent Harness (AGENTS.md)

**Project:** Bowel Monster — fun social poop tracker with Taglish AI bots (iPhone first)
**Date:** 2026-12-05
**Version:** 0.1
**Owner:** Donita Salonga
**Status:** Draft
**Last reconciled:** 2026-12-05 — behavior rules from global.md + HANDOFF §0
**Index:** [INDEX.md](INDEX.md)
**BUILD:** [BUILD.md](BUILD.md)
**PRD:** [PRD.md](PRD.md)
**SDD:** [SDD.md](SDD.md)
**DSD:** [DSD.md](DSD.md)
**QAD:** [QAD.md](QAD.md)

---

## 1. Who this is for

Operating rules for any coding or docs agent working on Bowel Monster. Product facts live in the other docs; this file is behavior only.

---

## 2. Session start

1. Open [INDEX.md](INDEX.md). Read versions, status, the Change Log, and the health check.
2. Load `ponytail` and `caveman` per `/home/box/shared/global.md`. Tell any sub-agent you start to load them too.
3. Run the health check in [INDEX.md](INDEX.md). Surface failures to Donita before writing code.
4. Read [BUILD.md](BUILD.md). Find the current milestone and next unchecked task.
5. Map the request to a `PRD-F#`, `US-##`, and/or `QA-T#` before editing.

Do not start a new milestone while a prior one is `In progress` or `Blocked`, unless Donita says to.

---

## 3. Ask before each major step

Ask Donita before each major step. Silence is not approval. Major steps: starting a milestone, adding or changing a `PRD-F#`, changing stack or architecture, building a part that depends on a `TBD` ([PRD.md](PRD.md) §8 open items), deploying, committing, pushing.

- Never commit, push, create paid accounts, or spend money without Donita's explicit yes.
- Donita is not a developer: explain in plain, simple English (what a tool does, not jargon).
- Never fabricate. Missing fact → mark `TBD` and ask.
- Before writing any AI-provider code, read that provider's current official docs. Never write the AI call from memory. The provider is `TBD` until Donita names it.

---

## 4. How to build

- Milestone by milestone, task by task, from [BUILD.md](BUILD.md). Donita tests each milestone on her iPhone before the next starts.
- Prefer `lean-build`, `surgical-patch`, `safe-refactor`, `verify-and-stop` (caveman plugin).
- Review with `ponytail-review` or `caveman-review`.
- Run pgTAP privacy tests before every build.
- After each completed BUILD task, append a Change Log row to [INDEX.md](INDEX.md) §5.
- A feature is not done until its `QA-T#` in [QAD.md](QAD.md) passes.

---

## 5. Edit propagation

```
[PRD] ──> [SDD] ──> [DSD] ──> [QAD] ──> [BUILD] ──> [INDEX Change Log]
```

1. **PRD** — `PRD-F#`, `US-##`. Never renumber.
2. **SDD** — architecture, `SDD-API#`, stack, data model.
3. **DSD** — tokens, `DSD-C#`, screens. Re-run [tools/contrast-check.py](tools/contrast-check.py) after color changes.
4. **QAD** — `QA-T#`, release criteria.
5. **BUILD** — milestone tasks and done checks.
6. **INDEX** — Change Log row and Last reconciled dates.

If only implementation changes and the docs still match, still add an INDEX Change Log entry.

---

## 6. Secrets and commits

- No secrets, tokens, keys, or connection strings in chat, docs, or commits. Keys live only in Supabase Edge Function secrets / env vars.
- Commits use `caveman-commit`. No AI attribution.

---

## 7. Incident notes

If a P0/P1 regression is found, record it in the [INDEX.md](INDEX.md) Change Log and do not mark the BUILD milestone Done.

---

## Self-Check

- [x] Agents are told to start at [INDEX.md](INDEX.md)
- [x] Ponytail and caveman required via `/home/box/shared/global.md`
- [x] Ask-before-each-major-step and never-fabricate are explicit
- [x] BUILD is the source of milestone order; INDEX is the change log
- [x] Propagation order is PRD → SDD → DSD → QAD → BUILD → INDEX
- [x] No-secrets and `caveman-commit` are explicit
- [x] This file does not copy product requirements from the PRD
