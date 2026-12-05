# Documentation Index

**Project:** Bowel Monster — fun social poop tracker with Taglish AI bots (iPhone first)
**Date:** 2026-12-05
**Version:** 0.1
**Owner:** Donita Salonga
**Status:** Draft
**Last reconciled:** 2026-12-05 — initial generation; health check run (see §4)
**Agents:** [AGENTS.md](AGENTS.md)

This file is the map for agents and the project change log. There is no separate `SPEC.md`. Start here every session. After each change, append a row to §5.

Sources (outside docs/, priority order): `../DECISIONS-2026-12-05.md` (later sections win), `../HANDOFF-2026-12-04.md`, `/home/box/shared/research/outputs/bowel-monster/`.

---

## 1. Document map

| Document | Path | Purpose | When to read | Owner |
|----------|------|---------|--------------|-------|
| Index | [INDEX.md](INDEX.md) | Map, ID registry, health check, change log | First, every session; after every change | Donita Salonga |
| Product Requirements | [PRD.md](PRD.md) | Problem, users, `PRD-F#`, `US-##`, AC, scope, bot character drafts, open items | Before any feature work | Donita Salonga |
| Design System | [DSD.md](DSD.md) | Designer handoff guide, tokens, `DSD-C#`, screens, states, a11y | Before any UI work | Donita Salonga |
| System Design | [SDD.md](SDD.md) | Architecture + backend mermaid, stack, data, `SDD-API#`, security | Before any backend or infra work | Donita Salonga |
| QA & Test Plan | [QAD.md](QAD.md) | `QA-T#`, environments, severity, release DoD | Before calling a feature done; before release | Donita Salonga |
| Build Guide | [BUILD.md](BUILD.md) | Milestones `M#`, checkbox tasks, done checks | Before writing code; after each task | Donita Salonga |
| Agent Harness | [AGENTS.md](AGENTS.md) | Session start, ask-before-step, propagation, commits | First session, and when process is unclear | Donita Salonga |
| Contrast check (tool) | [tools/contrast-check.py](tools/contrast-check.py) | WCAG check of DSD §2.1 palette (pre-existing file) | After any color change | Donita Salonga |

---

## 2. Read order

1. [INDEX.md](INDEX.md) — this file (status, change log, health check)
2. [AGENTS.md](AGENTS.md) — how to work in this repo
3. [BUILD.md](BUILD.md) — current milestone
4. [PRD.md](PRD.md) — what to build
5. [SDD.md](SDD.md) — how it is built
6. [DSD.md](DSD.md) — how it looks
7. [QAD.md](QAD.md) — how to prove it

Load `ponytail` and `caveman` per `/home/box/shared/global.md` before building.

---

## 3. ID registry

IDs are permanent. Never renumber. Add a new ID; do not reuse a retired one.

| Prefix | Pattern | Defined in | Meaning |
|--------|---------|------------|---------|
| `PRD-F` | `PRD-F1`, `PRD-F2`, … | [PRD.md](PRD.md) §3 | Feature |
| `US-` | `US-01`, `US-02`, … | [PRD.md](PRD.md) §4 | User story |
| `DSD-C` | `DSD-C1`, `DSD-C2`, … | [DSD.md](DSD.md) §3 | UI component |
| `SDD-API` | `SDD-API1`, `SDD-API2`, … | [SDD.md](SDD.md) §5 | API or contract |
| `QA-T` | `QA-T1`, `QA-T2`, … | [QAD.md](QAD.md) §§2–3, §6 | Test scenario |
| `M` | `M1`, `M2`, … | [PRD.md](PRD.md) §9 and [BUILD.md](BUILD.md) | Milestone |
| `CR-` | `CR-001`, `CR-002`, … | this file, §5 | Change Record |

Screen IDs `S1`–`S14` ([PRD.md](PRD.md) §5.1) are labels, not registry IDs; keep them stable too.

Issued IDs:

| ID | Name / summary | Status |
|----|----------------|--------|
| PRD-F1 | Sign-in & onboarding | Draft · Must-Have |
| PRD-F2 | Privacy notice & consents | Draft · Must-Have |
| PRD-F3 | Logging | Draft · Must-Have |
| PRD-F4 | XP (server only) | Draft · Must-Have |
| PRD-F5 | After-log result | Draft · Must-Have |
| PRD-F6 | Red-flag doctor card | Draft · Must-Have |
| PRD-F7 | Offline outbox | Draft · Must-Have |
| PRD-F8 | History | Draft · Must-Have |
| PRD-F9 | Friends | Draft · Must-Have |
| PRD-F10 | Weekly scoreboard | Draft · Must-Have |
| PRD-F11 | Group chat (react-only) | Draft · Must-Have |
| PRD-F12 | Bot characters | Draft · Must-Have |
| PRD-F13 | AI bot exchanges | Draft · Must-Have |
| PRD-F14 | Report, block, username filter | Draft · Must-Have |
| PRD-F15 | Notifications | Draft · Must-Have |
| PRD-F16 | Home-screen widget (iOS, medium) | Draft · Must-Have |
| PRD-F17 | Account & data deletion | Draft · Must-Have |
| PRD-F18 | Android app + Android widget | Draft · Won't-Have (v1) |
| PRD-F19 | Payments / monetization | Draft · Won't-Have (v1) |
| US-01 | Sign in and set up | Draft |
| US-02 | Understand and consent | Draft |
| US-03 | Log in under 10 seconds | Draft |
| US-04 | Earn fair XP | Draft |
| US-05 | See my result | Draft |
| US-06 | Gentle doctor nudge | Draft |
| US-07 | Log without signal | Draft |
| US-08 | See my history | Draft |
| US-09 | Add friends | Draft |
| US-10 | Weekly scoreboard | Draft |
| US-11 | Group chat | Draft |
| US-12 | My bot | Draft |
| US-13 | Bot banter | Draft |
| US-14 | Stay safe | Draft |
| US-15 | Get nudged | Draft |
| US-16 | Widget | Draft |
| US-17 | Delete my account | Draft |
| DSD-C1 | Buttons & Actions | Draft |
| DSD-C2 | Log Screen | Draft |
| DSD-C3 | Result Card | Draft |
| DSD-C4 | Rating Chip | Draft |
| DSD-C5 | Inputs & Forms | Draft |
| DSD-C6 | Doctor Card | Draft |
| DSD-C7 | Chat Bubble | Draft |
| DSD-C8 | Reaction Bar | Draft |
| DSD-C9 | Bot Character Card | Draft |
| DSD-C10 | Scoreboard Row | Draft |
| DSD-C11 | Friend Row | Draft |
| DSD-C12 | History Calendar & Chart | Draft |
| DSD-C13 | Widget | Draft |
| DSD-C14 | Outbox Pill | Draft |
| DSD-C15 | Report Sheet | Draft |
| SDD-API1 | Supabase Auth `signInWithIdToken` (apple, google) | Draft |
| SDD-API2 | `apple-token` | Draft |
| SDD-API3 | `profiles` insert/update | Draft |
| SDD-API4 | `logs` insert/update/delete | Draft |
| SDD-API5 | `scores` select; weekly view (name TBD) | Draft |
| SDD-API6 | `friendships` insert/update/delete | Draft |
| SDD-API7 | `ai-bots` — **the one swappable AI-provider function** | Draft |
| SDD-API8 | `groups`, `group_members` | Draft |
| SDD-API9 | `messages` select; `reactions` insert/delete | Draft |
| SDD-API10 | `reports` insert; `blocks` insert/delete | Draft |
| SDD-API11 | Postgres Changes on `scores`, `messages`, `reactions` | Draft |
| SDD-API12 | `push` → Expo push API | Draft |
| SDD-API13 | `delete-account` | Draft |
| SDD-API14 | `expo-widgets` `updateSnapshot` / `updateTimeline` | Draft |
| QA-T1 | Sign in + username | Not run |
| QA-T2 | Consent gate | Not run |
| QA-T3 | Fast log | Not run |
| QA-T4 | Edit/delete | Not run |
| QA-T5 | Max XP | Not run |
| QA-T6 | Rating + tip | Not run |
| QA-T7 | Doctor card | Not run |
| QA-T8 | Offline outbox | Not run |
| QA-T9 | History | Not run |
| QA-T10 | Friends | Not run |
| QA-T11 | Live scoreboard | Not run |
| QA-T12 | Group | Not run |
| QA-T13 | Bot pick/rename/switch | Not run |
| QA-T14 | Exchange | Not run |
| QA-T15 | Block | Not run |
| QA-T16 | Push + reminder | Not run |
| QA-T17 | Widget refresh | Not run |
| QA-T18 | Delete account | Not run |
| QA-T19 | Under 18 | Not run |
| QA-T20 | Bad username | Not run |
| QA-T21 | Bad time | Not run |
| QA-T22 | Daily cap | Not run |
| QA-T23 | XP tampering | Not run |
| QA-T24 | Log privacy (pgTAP) | Not run |
| QA-T25 | Block privacy (pgTAP) | Not run |
| QA-T26 | AI down | Not run |
| QA-T27 | Bad AI line | Not run |
| QA-T28 | Red-flag log | Not run |
| QA-T29 | No AI consent | Not run |
| QA-T30 | Group limits | Not run |
| QA-T31 | Health-data leak | Not run |
| QA-T32 | Secrets in bundle | Not run |
| QA-T33 | Sentry leak | Not run |
| QA-T34 | Delete w/o Apple token | Not run |
| QA-T35 | Group mute | Not run |
| QA-T36 | Report message | Not run |
| QA-T37 | 20-sample Taglish test (QAD §6) | Not run |
| M1 | Setup & onboarding | Not started |
| M2 | Logging | Not started |
| M3 | History | Not started |
| M4 | Friends & scoreboard | Not started |
| M5 | Group chat & bots | Blocked (AI provider TBD) |
| M6 | Notifications | Not started |
| M7 | Widget | Not started |
| M8 | Release prep & beta | Not started |
| M9 | Public iOS release | Not started |
| M10 | Android (later, out of v1) | Not started |

---

## 4. Health check

Run at session start and before marking work done. Last run: 2026-12-05 (Doc Maker, scripted: links, ID cross-refs, coverage).

- [x] Every path in §1 resolves (relative links, files exist)
- [x] Every doc's Version / Status / Last reconciled is current (0.1 / Draft / 2026-12-05)
- [x] Every `PRD-F#`, `US-##`, `DSD-C#`, `SDD-API#`, `QA-T#`, and `M#` cited downstream exists in its defining doc
- [x] Issued IDs in §3 match the defining docs; no renumbered or duplicated IDs
- [x] Every Must-Have `PRD-F#` has a `US-##` and at least one `QA-T#`
- [x] BUILD milestone IDs match PRD §9 (M1–M10)
- [x] Every open Change Record that lists "docs touched" has been applied
- [x] No secrets in these docs
- [x] No invented facts left unmarked; unknowns are `TBD` (open list: [PRD.md](PRD.md) §8)

---

## 5. Change Log

Newest first. This table replaces `SPEC.md`. After each BUILD task or docs edit, prepend a row.

| CR ID | Date | Who | What | Why | IDs touched |
|-------|------|-----|------|-----|-------------|
| CR-001 | 2026-12-05 | Doc Maker | Initial generation of PRD, DSD, SDD, QAD, BUILD, AGENTS, INDEX (v0.1 Draft) from templates | Donita's GO (2026-12-05 7:55 PM Manila, relayed by Buseng); plan locked in DECISIONS-2026-12-05.md + HANDOFF-2026-12-04.md. AI provider TBD (on hold), legal check dropped | PRD-F1–F19, US-01–US-17, DSD-C1–C15, SDD-API1–SDD-API14, QA-T1–QA-T37, M1–M10 |

---

## Self-Check

- [x] §1 lists every doc in this folder
- [x] Read order matches [AGENTS.md](AGENTS.md) and [BUILD.md](BUILD.md)
- [x] ID prefixes in §3 match the templates in use
- [x] Change Log is present and is the only spec/change history (no `SPEC.md`)
- [x] Health check covers broken links and ID consistency
