# QA & Test Plan (QAD)

**Project:** Bowel Monster — fun social poop tracker with Taglish AI bots (iPhone first)
**Date:** 2026-12-05
**Version:** 0.1
**Owner:** Donita Salonga
**Status:** Draft
**Last reconciled:** 2026-12-05 — every Must-Have PRD-F# mapped to ≥1 QA-T#
**Index:** [INDEX.md](INDEX.md)
**PRD:** [PRD.md](PRD.md)
**SDD:** [SDD.md](SDD.md)
**DSD:** [DSD.md](DSD.md)
**BUILD:** [BUILD.md](BUILD.md)

---

## 1. Test Strategy

| Layer | Framework / tool | What's tested | Executed by |
|-------|------------------|---------------|-------------|
| Database / privacy | pgTAP (`supabase test db`) | RLS, XP/rating/red-flag triggers, block rules, group limits | Agent, before every build |
| Unit | Jest (`jest-expo`) | Outbox, validation helpers, widget snapshot shaping | Agent |
| Edge Functions | TBD (Deno test or manual invoke) | `ai-bots` validation + failure path, `delete-account`, `push` | Agent |
| Manual device | TestFlight / dev build on iPhone | Every happy path, timing, widget, push | Donita (end of each milestone) |
| AI taste | 20-sample exchange review | Taglish quality, tone rules | Donita (M5) |

No Detox/Maestro E2E (deliberately left out).

---

## 2. Happy Path Scenarios (must pass 100%)

| ID | PRD / US ref | Scenario | Given | When | Then |
|----|--------------|----------|-------|------|------|
| QA-T1 | `US-01` / PRD-F1 | Sign in + username | New user | Signs in with Apple, then Google (separate accounts) | Session created; age, consent, username asked; unique username saved |
| QA-T2 | `US-02` / PRD-F2 | Consent gate | First open | Reaches S3 | Notice + policy link shown; cannot continue without group-sharing tick; AI toggle names provider (TBD) and is a separate choice |
| QA-T3 | `US-03` / PRD-F3 | Fast log | Log screen | Pick type, ease, color, save | Saved in < 10 s (stopwatch) |
| QA-T4 | `US-03` / PRD-F3 | Edit/delete | Existing log | Edit then delete | XP, rating, tip, red_flag, scores recalculated; bot messages stay |
| QA-T5 | `US-04` / PRD-F4 | Max XP | Log yesterday 08:00 | Type 4, easy, at 08:30 | XP = 15 |
| QA-T6 | `US-05` / PRD-F5 | Rating + tip | Logs with 0, 1, 2, 3 problems, and one red flag | Save each | Excellent, Fine, Ok, Bad, Bad; exactly one tip each; no emoji |
| QA-T7 | `US-06` / PRD-F6 | Doctor card | Logs with blood; pain; black; red; 5 logs in 7 Manila days all type 1–2 | Save | Card shows to owner only; no "treat/cure/diagnose" |
| QA-T8 | `US-07` / PRD-F7 | Offline outbox | Airplane mode | Save log, then reconnect | "Waiting to send", then sent with server XP |
| QA-T9 | `US-08` / PRD-F8 | History | ≥1 log; then new user with none | Open History | Calendar + chart; empty state for none |
| QA-T10 | `US-09` / PRD-F9 | Friends | Users A, B | A requests, B accepts, A removes | Both on boards after accept; both gone after remove |
| QA-T11 | `US-10` / PRD-F10 | Live scoreboard | A and B friends, both apps open | B logs | A's board updates without refresh; Monday 00:00 Manila resets week view; old logs not deleted |
| QA-T12 | `US-11` / PRD-F11 | Group | A with friends B, C | A creates group, invites; B accepts, C declines; B leaves | Members correct; no text input; reactions work |
| QA-T13 | `US-12` / PRD-F12 | Bot pick/rename/switch | Onboarding (M5+) | Pick bot; later rename + switch | Saved; new lines use new name/character; old messages unchanged |
| QA-T14 | `US-13` / PRD-F13 | Exchange | A, B consenting, active group | A saves XP-earning log | One exchange, ≤6 lines, owner bot first, staged with typing dots |
| QA-T15 | `US-14` / PRD-F14 | Block | A, B friends in same group | A blocks B | Friendship gone; B out of shared group; B can't re-request; neither sees other's scores/messages |
| QA-T16 | `US-15` / PRD-F15 | Push + reminder | Push allowed; reminder 21:00 | Friend request, exchange, friend passes; 21:00 | Pushes arrive; local reminder fires with no server |
| QA-T17 | `US-16` / PRD-F16 | Widget refresh | Widget added | Open app, log, receive score event | Widget data updates; shows "updated X min ago" |
| QA-T18 | `US-17` / PRD-F17 | Delete account | Apple-signed-in user with data | Delete in app | All rows gone (DB check); Apple token revoked |

---

## 3. Sad Paths & Abuse Cases

| ID | PRD / SDD ref | Scenario | Trigger / action | Expected result |
|----|---------------|----------|------------------|-----------------|
| QA-T19 | PRD-F1 / SDD-API3 | Under 18 | Age < 18 | Blocked; no profile row |
| QA-T20 | PRD-F14 / SDD-API3 | Bad username | Taken or banned word | Rejected, plain message |
| QA-T21 | PRD-F3 / SDD-API4 | Bad time | Future time; 25 h ago | Rejected by server (not only UI) |
| QA-T22 | PRD-F4 / SDD-API4 | Daily cap | 4th log same Manila day | XP = 0; no `ai-bots` call |
| QA-T23 | PRD-F4 / SDD §8 | XP tampering | Client sends xp=999; client writes `scores` | Ignored / denied |
| QA-T24 | SDD §8 / SDD-API4 | Log privacy (pgTAP) | Friend, group member, stranger select another's `logs` | 0 rows. Runs before every build |
| QA-T25 | PRD-F14 / SDD-API10 | Block privacy (pgTAP) | Blocked user selects scores/messages | 0 rows |
| QA-T26 | PRD-F13 / SDD-API7 | AI down | Provider error / refusal / timeout | One system note "The bots are being fixed. They'll be back soon."; no retry later; log, XP, rating, tip OK |
| QA-T27 | PRD-F13 / SDD-API7 | Bad AI line | Line too long, emoji, banned word, or forbidden detail (blood/dugo, pain, black, red) | Whole exchange replaced by system note |
| QA-T28 | PRD-F13 / SDD-API7 | Red-flag log | Log with blood | Prompt has kind mode, no flag detail; one neutral owner-bot line; no replies |
| QA-T29 | PRD-F13 / SDD-API7 | No AI consent | Member B consent off | B excluded from prompt (inspect payload); B's logs trigger no exchange |
| QA-T30 | PRD-F11 / SDD-API8 | Group limits | 11th member; join 2nd group; only 1 member left | Rejected; rejected; closed note + no bot posts |
| QA-T31 | PRD-F15, PRD-F16 | Health-data leak | Inspect all push texts + widget snapshot | No type, color, ease, blood, pain, note |
| QA-T32 | SDD §8 | Secrets in bundle | Search built app bundle | No service role key, AI key, Apple key |
| QA-T33 | SDD §8 | Sentry leak | Force crash on log screen | Event has no log fields; `sendDefaultPii` off |
| QA-T34 | PRD-F17 / SDD-API13 | Delete w/o Apple token | Google user / missing token | Data deleted; manual-revoke message (Apple case) |
| QA-T35 | PRD-F15 | Group mute | Mute on | Exchange posts → no group push |
| QA-T36 | PRD-F14 / SDD-API10 | Report message | Report a bot line | `reports` row stored; reporter can't read reports; confirmation shown |

---

## 4. Environments

| Environment | Purpose | Data | Who runs tests |
|-------------|---------|------|----------------|
| Local | pgTAP, Jest, Edge Function tests | Supabase CLI local DB, seed fixtures | Agent |
| Staging | TBD | TBD | TBD |
| Production (Supabase Singapore) | TestFlight beta + smoke | Real beta data (4 adults) | Donita |

---

## 5. Bug Severity

| Severity | Meaning | Release rule |
|----------|---------|--------------|
| P0 | Health data leak (logs readable by others, health data in push/widget/Sentry/AI beyond allowed), secret in bundle, crash on launch | Blocks release. Must be 0. |
| P1 | Logging, XP, sign-in, or deletion broken; harmful bot line posted | Blocks release. Must be 0. |
| P2 | Feature degraded with workaround (widget stale beyond refresh rules, push missing) | Fix before public iOS (M9); beta OK |
| P3 | Cosmetic | Backlog |

---

## 6. AI Evaluation (MODULE)

| Metric | Target | Method / tool |
|--------|--------|---------------|
| QA-T37 — 20-sample Taglish test (PRD-F13) | Donita approves (binary) before provider/model locked | 20 generated exchanges, reviewed by Donita |
| Validator pass-through | 100% of posted bot lines pass validation | Validator + manual check of samples |
| Forbidden-detail leaks | 0 | QA-T27, QA-T28 |
| Tone violations (looks, weight, body, family, gender, religion, money) | 0 in samples | Donita review |

---

## 7. Privacy (MODULE)

- **Security:** pgTAP RLS suite (QA-T24, QA-T25) before every build; bundle secret scan (QA-T32) before each TestFlight upload.
- **Compliance items before public iOS (M9):** privacy policy URL live; App Privacy label declares Health & Fitness (linked, not tracking), crash data, third-party AI sharing; NPC sworn declaration (under 1,000 users); Apple age rating set 18+.

---

## 8. Release Criteria (Definition of Done)

No TestFlight beta (M8) or public release (M9) unless:

- [ ] 100% of happy-path scenarios pass (QA-T1–QA-T18)
- [ ] 100% of sad/abuse cases pass (QA-T19–QA-T36)
- [ ] 0 open P0 / P1 bugs
- [ ] QA-T37 approved by Donita
- [ ] Coverage target: TBD
- [ ] Privacy items in §7 done (M9 for public)
- [ ] Donita tested the milestone on her iPhone
- [ ] AI provider chosen and named in consent + privacy notice
- [ ] Milestone exit criteria in [BUILD.md](BUILD.md) and [PRD.md](PRD.md) §9 met

---

## Self-Check

- [x] Every `QA-T#` traces to a `PRD-F#` and/or `US-##` (or SDD ref)
- [x] Every target is numeric or binary (coverage TBD)
- [x] Section 1 tools match [SDD.md](SDD.md)
- [x] No contradictions between sections
- [x] BUILD milestones cite the matching `QA-T#`
- [x] No invented facts; unknowns are marked `TBD`
