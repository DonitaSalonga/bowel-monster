# Build Guide (BUILD)

**Project:** Bowel Monster — fun social poop tracker with Taglish AI bots (iPhone first)
**Date:** 2026-12-05
**Version:** 0.1
**Owner:** Donita Salonga
**Status:** Draft
**Last reconciled:** 2026-12-05 — milestones M1–M10 match PRD §9
**Index:** [INDEX.md](INDEX.md)
**PRD:** [PRD.md](PRD.md)
**SDD:** [SDD.md](SDD.md)
**DSD:** [DSD.md](DSD.md)
**QAD:** [QAD.md](QAD.md)
**Agents:** [AGENTS.md](AGENTS.md)

---

## 1. How to build from these docs

Read in this order before writing code:

1. [INDEX.md](INDEX.md) — versions, status, change log, health check
2. [AGENTS.md](AGENTS.md) — how to work here
3. [PRD.md](PRD.md) — what to build (`PRD-F#`, `US-##`)
4. [SDD.md](SDD.md) — how it is built (stack, `SDD-API#`)
5. [DSD.md](DSD.md) — UI tokens and `DSD-C#`
6. [QAD.md](QAD.md) — the `QA-T#` that prove the work
7. This guide — current milestone and task

Work **one milestone at a time**, then one task at a time. Ask Donita before each major step. Each milestone ends with Donita testing on her iPhone.

**Rule: after each completed task (and each milestone close), append a Change Log row to [INDEX.md](INDEX.md) §5.**

Milestone IDs match [PRD.md](PRD.md) §9. Never renumber. Add `M11+` if needed.

---

## 2. Milestones

Status values: `Not started` · `In progress` · `Blocked` · `Done`.

A milestone is **Done** only when every task is checked and every listed `QA-T#` passes.

### M1 — Setup & onboarding

- **Status:** Not started
- **PRD-F# covered:** PRD-F1, PRD-F2, username part of PRD-F14
- **Docs to read:** [INDEX.md](INDEX.md), [PRD.md](PRD.md), [SDD.md](SDD.md), [DSD.md](DSD.md)
- **Done check:** QA-T1, QA-T2, QA-T19, QA-T20, QA-T32

Tasks:
- [ ] Ask Donita: age input (birth year vs full date) and AI-toggle default (PRD §8 items 2, 10)
- [ ] Create Expo SDK 58 TypeScript project with Expo Router; dev build (not Expo Go)
- [ ] Create Supabase project (Singapore) — ask Donita first (account creation)
- [ ] Supabase Auth: Sign in with Apple + Google (SDD-API1)
- [ ] Edge Fn `apple-token`: store Apple refresh token server-side (SDD-API2)
- [ ] `profiles` table + RLS; age gate (<18 blocked); username unique + banned-word filter (SDD-API3)
- [ ] Privacy notice + consent screen (S3): group-sharing checkbox, separate AI toggle (provider name placeholder TBD), policy link
- [ ] Theme tokens file from [DSD.md](DSD.md) §2.1
- [ ] Run QA-T1, QA-T2, QA-T19, QA-T20, QA-T32
- [ ] Donita tests on iPhone
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M2 — Logging

- **Status:** Not started
- **PRD-F# covered:** PRD-F3, PRD-F4, PRD-F5, PRD-F6, PRD-F7
- **Docs to read:** [PRD.md](PRD.md), [SDD.md](SDD.md), [DSD.md](DSD.md), [QAD.md](QAD.md)
- **Done check:** QA-T3, QA-T4, QA-T5, QA-T6, QA-T7, QA-T8, QA-T21, QA-T22, QA-T23, QA-T24

Tasks:
- [ ] Ask Donita: rating thresholds, problem priority, tip list (PRD §8 items 3, 4)
- [ ] `logs` (owner-only RLS) + `scores` tables (SDD §4)
- [ ] Trigger: XP, daily cap (Asia/Manila), rating, tip, red flag, recalculation on update/delete (SDD-API4)
- [ ] pgTAP: logs privacy (QA-T24), XP/cap/rating/red-flag rules
- [ ] Log screen S6 (DSD-C2), result S7 (DSD-C3, C4), doctor card S8 (DSD-C6)
- [ ] Edit/delete, 24 h backdating limit
- [ ] AsyncStorage outbox + "waiting to send" (DSD-C14)
- [ ] Run done-check QA-T#; Donita tests on iPhone
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M3 — History

- **Status:** Not started
- **PRD-F# covered:** PRD-F8
- **Docs to read:** [PRD.md](PRD.md), [DSD.md](DSD.md)
- **Done check:** QA-T9

Tasks:
- [ ] Calendar + chart with `react-native-svg` (DSD-C12)
- [ ] Run QA-T9; Donita tests on iPhone
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M4 — Friends & scoreboard

- **Status:** Not started
- **PRD-F# covered:** PRD-F9, PRD-F10, block part of PRD-F14
- **Docs to read:** [PRD.md](PRD.md), [SDD.md](SDD.md), [DSD.md](DSD.md), [QAD.md](QAD.md)
- **Done check:** QA-T10, QA-T11, QA-T15, QA-T25

Tasks:
- [ ] `friendships` + search/request/accept/remove (SDD-API6, DSD-C11)
- [ ] `scores` friend policy (indexed joins) + weekly view, Monday 00:00 Manila (SDD-API5)
- [ ] Realtime on `scores`, foreground only (SDD-API11); scoreboard S11 (DSD-C10); all-time stats on S13
- [ ] `blocks` + side effects + NOT EXISTS in policies (SDD-API10); pgTAP QA-T25
- [ ] Contact email visible in app
- [ ] Run done-check QA-T#; Donita tests on iPhone
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M5 — Group chat & bots

- **Status:** Blocked — AI provider not chosen (Donita)
- **PRD-F# covered:** PRD-F11, PRD-F12, PRD-F13, report part of PRD-F14
- **Docs to read:** [PRD.md](PRD.md) §7, [SDD.md](SDD.md), [DSD.md](DSD.md), [QAD.md](QAD.md)
- **Done check:** QA-T12, QA-T13, QA-T14, QA-T26, QA-T27, QA-T28, QA-T29, QA-T30, QA-T36, QA-T37

Tasks:
- [ ] Get from Donita: AI provider + model; approval of 5 bot characters ([PRD.md](PRD.md) §7.1); reaction set; closer speaker; pseudonyms vs usernames; group state before first accept
- [ ] Read the chosen provider's current official docs; do not write the AI call from memory
- [ ] Update consent + privacy notice wording with the provider name and data terms
- [ ] `groups`, `group_members` (one group, ≤10, invite/accept/leave), closed state (SDD-API8)
- [ ] `messages`, `reactions` + RLS; Realtime (SDD-API9, SDD-API11); chat S12 (DSD-C7, C8)
- [ ] Bot pick in onboarding (S5) + rename/switch in S13 (DSD-C9)
- [ ] Edge Fn `ai-bots` with one provider adapter, allowed-field builder, kind mode, speaker logic, validator, system-note fallback (SDD-API7)
- [ ] DB trigger → `ai-bots` (verify webhook / `pg_net` approach in current Supabase docs)
- [ ] `reports` insert + report sheet (DSD-C15)
- [ ] 20-sample Taglish test with Donita (QA-T37)
- [ ] Run done-check QA-T#; Donita tests on iPhone
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M6 — Notifications

- **Status:** Not started
- **PRD-F# covered:** PRD-F15
- **Docs to read:** [PRD.md](PRD.md), [SDD.md](SDD.md)
- **Done check:** QA-T16, QA-T31 (push part), QA-T35

Tasks:
- [ ] `expo-notifications` setup; store push token
- [ ] Edge Fn `push` for friend request, exchange/reaction (respect mute), friend passed you (SDD-API12; detection method: decide + ask)
- [ ] Local daily reminder at user-picked time
- [ ] Run done-check QA-T#; Donita tests on iPhone
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M7 — Widget

- **Status:** Not started
- **PRD-F# covered:** PRD-F16
- **Docs to read:** [PRD.md](PRD.md), [SDD.md](SDD.md), [DSD.md](DSD.md)
- **Done check:** QA-T17, QA-T31 (widget part)

Tasks:
- [ ] Add `expo-widgets` (verify current docs); medium widget (DSD-C13)
- [ ] Write snapshot (with updatedAt) on app open, foreground score event, after each log (SDD-API14)
- [ ] "updated X min ago"; no health data
- [ ] Run done-check QA-T#; Donita tests on iPhone
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M8 — Release prep & private beta

- **Status:** Not started
- **PRD-F# covered:** PRD-F17
- **Docs to read:** [QAD.md](QAD.md), [PRD.md](PRD.md), [SDD.md](SDD.md)
- **Done check:** QA-T18, QA-T33, QA-T34 + all of [QAD.md](QAD.md) §8

Tasks:
- [ ] Edge Fn `delete-account` + Apple revoke (SDD-API13)
- [ ] Privacy policy page (GitHub Pages, public repo) naming the AI provider
- [ ] App Store privacy label; Entertainment category; age rating set 18+
- [ ] Sentry (`sendDefaultPii` off, no log data)
- [ ] Full pgTAP + Jest run; placeholder art in place
- [ ] TestFlight build for Donita + 3 friends (ask before upload)
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M9 — Public iOS release

- **Status:** Not started
- **PRD-F# covered:** none new
- **Docs to read:** [QAD.md](QAD.md) §7–§8, [PRD.md](PRD.md) §8–§9
- **Done check:** [QAD.md](QAD.md) §8 + §7 compliance items

Tasks:
- [ ] Review beta feedback with Donita
- [ ] Supabase Pro (ask; costs money)
- [ ] Confirm AI provider limits/cost fit launch scale (Donita)
- [ ] NPC sworn declaration filed (Donita)
- [ ] Report-review routine agreed (Donita)
- [ ] Submit for App Review (ask first)
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

### M10 — Android (later, out of v1)

- **Status:** Not started
- **PRD-F# covered:** PRD-F18 (Won't-Have v1)
- **Docs to read:** [PRD.md](PRD.md), [SDD.md](SDD.md)
- **Done check:** TBD

Tasks:
- [ ] TBD when Donita schedules Android (Google sign-in, FCM V1 credentials, `expo-widgets` `enableAndroid`, Play closed test 12 testers / 14 days)
- [ ] Append an [INDEX.md](INDEX.md) Change Log entry

---

## 3. Conventions

- Implement only the `PRD-F#` in the current milestone. YAGNI.
- Follow pinned versions in [SDD.md](SDD.md) §3; use `npx expo install` for Expo libraries.
- UI follows [DSD.md](DSD.md) tokens and `DSD-C#`.
- No secrets in the repo or in chat. Keys only in Edge Function secrets.
- Commits use `caveman-commit` (no AI attribution). See [AGENTS.md](AGENTS.md).

---

## Self-Check

- [x] Every milestone ID matches [PRD.md](PRD.md) §9
- [x] Every implementation milestone lists the `PRD-F#` it covers and the `QA-T#` that proves it
- [x] Every milestone has ordered checkbox tasks and a status
- [x] Each milestone includes the Index Change Log task
- [x] Docs-to-read lists are relative links that resolve
- [x] No invented facts; unknowns are marked `TBD`
