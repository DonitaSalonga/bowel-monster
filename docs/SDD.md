# System Design Document (SDD)

**Project:** Bowel Monster — fun social poop tracker with Taglish AI bots (iPhone first)
**Date:** 2026-12-05
**Version:** 0.1
**Owner:** Donita Salonga
**Status:** Draft
**Last reconciled:** 2026-12-05 — stack from HANDOFF §2 + tech.md; AI provider TBD per DECISIONS 7:55 PM
**Index:** [INDEX.md](INDEX.md)
**PRD:** [PRD.md](PRD.md)
**DSD:** [DSD.md](DSD.md)
**QAD:** [QAD.md](QAD.md)
**BUILD:** [BUILD.md](BUILD.md)

---

## 1. Architecture Overview

Thin Expo (React Native) app + Supabase backend. All rules that matter (XP, daily cap, rating, tip, red flags, privacy) run in Postgres (RLS, triggers, functions) or Edge Functions, never in the app. The app talks to Supabase directly (supabase-js); Realtime pushes scoreboard, chat and reactions. One swappable AI-provider Edge Function is the only place that talks to the AI (provider TBD). Push goes through the Expo push service. The iOS widget reads a snapshot the app writes. Implements PRD-F1–PRD-F17.

---

## 2. High-Level Architecture

Backend logic (trust boundary: everything right of the app is server; secrets live only in Edge Function secrets).

```mermaid
flowchart TD
    App["iPhone app (Expo)"] -->|Sign in with Apple / Google| Auth["Supabase Auth"]
    Auth -->|session JWT| App
    App -->|apple auth code| AppleFn["Edge Fn: apple-token"]
    AppleFn --> AppleAPI["Apple /auth/token + /auth/revoke"]
    App -->|read/write via RLS| DB[("Postgres + RLS")]
    DB --> XP["Trigger: XP, cap, rating, tip, red flag"]
    XP --> Scores[("scores")]
    Scores -->|new XP-earning score| AIFn["Edge Fn: ai-bots (ONE swappable AI-provider function)"]
    AIFn -->|allowed fields only| AI["AI provider (TBD)"]
    AI --> AIFn
    AIFn -->|validated lines OR system note| Msgs[("messages")]
    DB --> RT["Supabase Realtime"]
    Scores --> RT
    Msgs --> RT
    RT -->|scores, messages, reactions| App
    DB -->|friend request, exchange, reaction, rank passed| PushFn["Edge Fn: push"]
    PushFn --> Expo["Expo push service"] --> App
    App -->|updateSnapshot / updateTimeline| Widget["iOS widget (expo-widgets)"]
    App -->|delete| DelFn["Edge Fn: delete-account"]
    DelFn --> DB
    DelFn --> AppleAPI
```

---

## 3. Tech Stack & Services

Pin versions. Verify against official docs for the pinned versions before writing code.

| Layer | Technology | Pinned version | Used for | Convention verified |
|-------|------------|----------------|----------|---------------------|
| App | Expo (React Native) + TypeScript | SDK 58 | One codebase, iPhone first | 2026-12-05 (tech.md) |
| Navigation | Expo Router | TBD (`npx expo install`) | Native stack, swipe-back | TBD |
| Styling | React Native `StyleSheet` | built-in | No styling library | — |
| Animation | Reanimated + `expo-haptics` | TBD | XP pop-up, light vibration | TBD |
| Chart / calendar | `react-native-svg` | TBD | Hand-drawn history; icons | TBD |
| Backend / DB | Supabase Postgres, Singapore region | TBD | System of record | Region not re-checked |
| Auth | Supabase Auth (Apple + Google, ID token) | TBD | No passwords | TBD |
| Server rules | Postgres triggers/functions + Supabase Edge Functions | TBD | XP, rating, red flags, bots, push, deletion | 2026-12-05 limits (tech.md) |
| Real-time | Supabase Realtime (Postgres Changes) | TBD | Scoreboard, chat, reactions | 2026-12-05 (tech.md) |
| AI | **TBD provider/model**, behind Edge Fn `ai-bots` | TBD | Bot exchanges | — |
| Push | `expo-notifications` + Expo push service | TBD | Push + local reminder | 2026-12-05 (tech.md) |
| Offline | AsyncStorage outbox | TBD | Unsent logs | — |
| Widget | `expo-widgets` (official; stable since SDK 56) | TBD | iOS medium widget; Android later via `enableAndroid` | 2026-12-05 (tech.md) |
| Crash reports | Sentry (free Developer plan) | TBD | Crashes only; `sendDefaultPii` off | 2026-12-05 |
| Tests | Jest (`jest-expo`) + pgTAP (`supabase test db`) | TBD | Unit + DB privacy tests | TBD |
| Build / release | EAS Build + EAS Submit | CLI `eas` | TestFlight, App Store | 2026-12-05 |
| Privacy page | GitHub Pages, separate public repo | — | Privacy policy URL | — |

**Deprecations:**

| Stale / do not use | Current convention | Since |
|--------------------|--------------------|-------|
| Hand-written Swift WidgetKit target (handoff §9) | `expo-widgets` | 2026-12-05 (tech.md rec.; refresh-when-app-runs caveat accepted in DECISIONS) |
| `claude-haiku-5-5` / Gemini API / OpenRouter as the bot model | AI provider TBD behind `ai-bots` | 2026-12-05 7:55 PM (DECISIONS) |
| Minimum age 16 / parental consent | 18+, no parental flow | 2026-12-05 7:30 PM (DECISIONS) |

---

## 4. Data Model

Supabase Postgres is the system of record. Phone holds only the outbox and the widget snapshot. All timestamps `timestamptz`; "day"/"week" computed in `Asia/Manila`.

| Store / collection | Key / partition | Key fields | TTL | Notes | PRD-F# |
|--------------------|-----------------|------------|-----|-------|--------|
| `profiles` | `id` (= auth user id) | username (unique, filtered), birth input (year vs date: TBD), bot_character (1–5), bot_name, ai_consent + ai_consent_at, group_share_consent_at, group_push_muted, push_token, created_at | none | Owner read/write; friends/group read username + bot name only (via view or column grant: TBD) | PRD-F1, F2, F12, F15 |
| `apple_tokens` | `user_id` | refresh_token | until deletion | **Service role only.** No client policy. Stored at sign-up for revoke | PRD-F1, F17 |
| `logs` | `id` | user_id, logged_at, bristol_type 1–7, ease, color, blood, pain, note, water_glasses 0–15, fiber, xp, rating, tip, red_flag, created_at, updated_at | none | **Owner only (RLS).** No friend/group policy ever. CHECK: logged_at ≤ now and ≥ now − 24 h on insert | PRD-F3–F6 |
| `scores` | `log_id` | user_id, logged_at, xp, rating | none | Owner + accepted friends read, minus `blocks`. No client writes | PRD-F4, F10, F16 |
| `friendships` | (requester_id, addressee_id) | status pending/accepted | none | Index both ids (RLS joins) | PRD-F9 |
| `groups` | `id` | created_by, created_at | none | One per person | PRD-F11 |
| `group_members` | (group_id, user_id) | status invited/active | none | `user_id` unique (handoff) = one group per person; max 10 enforced by trigger. Note: unique also limits a user to one pending invite: TBD if acceptable | PRD-F11 |
| `messages` | `id` | group_id, kind bot/system, bot_owner_id, bot_name, bot_character, text, log_id, created_at | none | Active group members read, minus blocks. Written only by service role | PRD-F11, F13 |
| `reactions` | (message_id, user_id) | reaction (enum of 4–5, names TBD) | none | Group members insert/delete own | PRD-F11 |
| `reports` | `id` | reporter_id, message_id, created_at, reason (TBD) | none | Insert-only by reporter; nobody reads in app; Donita reviews in dashboard | PRD-F14 |
| `blocks` | (blocker_id, blocked_id) | created_at | none | Owner-only; NOT EXISTS checks in friend/score/message policies (indexed) | PRD-F14 |
| Banned-word list | — | words | — | For usernames + bot-line validation. Storage (table vs constant): TBD | PRD-F13, F14 |
| Phone outbox | AsyncStorage | pending logs | until sent | Never sent to Sentry | PRD-F7 |
| Widget snapshot | App Group (via `expo-widgets`) | myRank, myWeeklyXp, top5 [{name, rank, weeklyXp}], updatedAt | overwritten | No health data | PRD-F16 |

---

## 5. API & Interface Contracts

Function names are proposals; keep IDs stable if renamed.

| ID | Method / event | Path or contract | Auth | Request / response | Implements |
|----|----------------|------------------|------|--------------------|------------|
| SDD-API1 | Auth | Supabase Auth `signInWithIdToken` (apple, google) | public → JWT | ID token → session | PRD-F1 |
| SDD-API2 | Edge Fn POST | `apple-token` | user JWT | { authorizationCode } → exchanges at Apple `/auth/token`, stores refresh token in `apple_tokens`; → { ok }. Native flow may not expose refresh token (unverified) | PRD-F1, F17 |
| SDD-API3 | Table | `profiles` insert/update | user JWT, RLS owner | Trigger rejects under-18 and banned/taken usernames | PRD-F1, F2, F12, F14 |
| SDD-API4 | Table + trigger | `logs` insert/update/delete | user JWT, RLS owner | Client sends log fields only. Trigger recalculates XP (cap 3/day, Manila), rating, tip, red_flag for affected day(s); upserts `scores`; returns row with xp/rating/tip/red_flag | PRD-F3, F4, F5, F6 |
| SDD-API5 | Table / view | `scores` select; weekly view (name TBD) | user JWT, RLS owner + friends − blocks | Weekly sum from Monday 00:00 Manila; all-time stats | PRD-F10, F16 |
| SDD-API6 | Table | `friendships` insert/update/delete | user JWT | request / accept / remove; blocked pairs rejected | PRD-F9 |
| SDD-API7 | Edge Fn (DB-triggered) | `ai-bots` — **the one swappable AI-provider function** | service role (invoked by DB webhook / `pg_net`: pick + verify at M5) | In: { log_id }. Out: inserts ≤6 `messages` rows (kind=bot) OR 1 row kind=system "The bots are being fixed. They'll be back soon." Provider, model, key via Edge Function secrets/config (names TBD) | PRD-F13 |
| SDD-API8 | Table / RPC | `groups`, `group_members` | user JWT | create (from friends), invite, accept, leave; trigger enforces one group, ≤10 | PRD-F11 |
| SDD-API9 | Table | `messages` select; `reactions` insert/delete | user JWT, active member − blocks | No message insert from clients | PRD-F11 |
| SDD-API10 | Table | `reports` insert; `blocks` insert/delete | user JWT | Block side effects (trigger): delete friendship, remove from shared group, deny re-request | PRD-F14 |
| SDD-API11 | Realtime | Postgres Changes on `scores`, `messages`, `reactions` | user JWT (needs `select` grant + RLS policy, else events never arrive) | Subscribe only while foregrounded | PRD-F10, F11 |
| SDD-API12 | Edge Fn (DB-triggered) | `push` → Expo push API | service role | Events: friend request, new exchange/reaction (skip if muted), friend passed you (detection method TBD). Text has no health details | PRD-F15 |
| SDD-API13 | Edge Fn POST | `delete-account` | user JWT | Deletes all user rows + auth user; revokes Apple token via `/auth/revoke`; if no token, deletes anyway and returns manual-revoke flag | PRD-F17 |
| SDD-API14 | On-device | `expo-widgets` `updateSnapshot` / `updateTimeline` | — | Snapshot per §4; called on app open, foreground score event, after each log | PRD-F16 |

---

## 6. Backend Logic

1. **Sign-up (PRD-F1, F2):** Apple/Google ID token → Supabase session. App sends Apple auth code to `apple-token` (from M1). Age gate (block <18), consent, username (filter trigger). AI consent stored separately.
2. **Log (PRD-F3–F6):** app inserts `logs` (or outbox if offline). Trigger: base 5, +5 type 4, +3 easy, +2 if within 60 min of any log yesterday (time of day); only first 3 logs per Manila day by logged_at earn XP; recompute the affected day(s) on update/delete. Rating: start Excellent, −1 level per problem (thresholds TBD), any red flag → Bad. Tip = biggest problem (priority TBD). Red flag: blood, pain, black, red, or red-flag week (≥5 logs in last 7 Manila days, all 1–2 or all 6–7). Upsert `scores`.
3. **Bot exchange (PRD-F13):** new `scores` row with xp > 0 → `ai-bots`. Function (service role):
   1. Skip unless owner has `ai_consent` and an active group with ≥2 active members.
   2. Load allowed fields only; drop black/red color; drop non-consenting members.
   3. Red flag → kind mode (one owner-bot line, no detail).
   4. Code picks speakers: owner's bot opens, other consenting members' bots reply, closer (speaker TBD); cap 6.
   5. One provider request via an adapter (provider TBD) returning structured lines.
   6. Validate each line: length limit (TBD chars), no emoji, banned-word list, forbidden details (blood/dugo, pain, black, red and similar).
   7. All valid → insert all lines at once. Any error/refusal/invalid → insert one system note. Never retry that log later.
4. **Realtime (PRD-F10, F11):** clients subscribe while foregrounded; app stages bot lines with typing dots.
5. **Push (PRD-F15):** DB events → `push` → Expo. Daily reminder is a local notification on the phone.
6. **Widget (PRD-F16):** app writes snapshot (with updatedAt) on open, on foreground score event, after each log; widget shows "updated X min ago". Optional (research, not decided): stale/new-week timeline entries.
7. **Delete (PRD-F17):** `delete-account` deletes rows, auth user, revokes Apple token.

Write-path rules: clients never write `xp`, `rating`, `tip`, `red_flag`, `scores`, or `messages`. Only `ai-bots` (service role) reads log details for other features.

---

## 7. Infrastructure & Deployment

| Component | Service | Notes |
|-----------|---------|-------|
| Database, Auth, Realtime, Edge Functions | Supabase, Singapore | Free for beta (pauses after 1 week inactive, no backups: take manual weekly backup); Pro ($25/mo) before public launch. Realtime caps: Free 200 / Pro 500 concurrent |
| Edge Function limits | Supabase | 2 s CPU, 150 s idle timeout; AI call is async I/O |
| AI | TBD | Free-tier limits/cost TBD |
| Push | Expo push service | Free; 600/s per project |
| Builds | EAS Build/Submit (free: 15 iOS builds/mo) | Widget needs a development build, not Expo Go |
| Crash reports | Sentry free | 5,000 errors/mo |
| Privacy page | GitHub Pages (public repo) | Code repo private |

**Environments:** Local (Supabase CLI + dev build), Production (Supabase Singapore). Staging: TBD. See [QAD.md](QAD.md) §4.

**CI/CD:** none defined; pgTAP + Jest run before every build (manual/agent). CI: TBD.

**Rollback:** previous TestFlight/App Store build; disable `ai-bots` → system note only; migrations backward-compatible for one release (align with [PRD.md](PRD.md) §9).

---

## 8. Security & Authentication

- **Authentication:** Supabase Auth, Sign in with Apple + Google; no passwords.
- **Authorization:** RLS on every table. `logs` owner-only. Friends read `scores` only (xp, rating, logged_at). Members read own group's messages/reactions. `blocks` excluded everywhere. `apple_tokens` service role only.
- **Secrets:** Supabase service role key, AI provider key, Apple keys only in Edge Function secrets. Never in the app bundle, docs, or commits.
- **Data protection:** logs = sensitive health data (PH RA 10173). Encryption in transit/at rest per Supabase (confirm in current docs before quoting). AI receives only allowed fields; data leaves PH (disclose; provider/country TBD). Notifications, widget, Sentry: no health data (`sendDefaultPii` off, no log objects in breadcrumbs). Delete account removes all rows.
- **Other controls:** server-side XP; daily cap; username + bot-line filters; report/block; pgTAP proves friend, group member, stranger, blocked user cannot read `logs`/scores/messages.

---

## 9. Non-Functional Requirements

| NFR | Metric / target | Verification | PRD-F# |
|-----|-----------------|--------------|--------|
| Log speed | < 10 s to save a log | Manual timing on iPhone (QA-T3) | PRD-F3 |
| Privacy | 0 rows of another user's `logs` readable | pgTAP before every build (QA-T24) | PRD-F3 |
| AI isolation | Logging/XP/rating/tip work with AI down | QA-T26 | PRD-F13 |
| Exchange size | ≤ 6 lines, ≤ 3 exchanges/user/day | QA-T14, QA-T22 | PRD-F13 |
| Availability | TBD (Supabase Free pauses after 1 week inactive) | — | — |
| Scalability | ≤ 500 concurrent Realtime (Pro, spend cap on) | Subscribe only foregrounded | PRD-F10 |

---

## Self-Check

- [x] Exact stack listed; versions pinned where verified, rest TBD
- [x] System diagram maps how components communicate
- [x] Every `SDD-API#` and data store cites the `PRD-F#` it implements
- [x] NFRs are testable and reflected in [QAD.md](QAD.md)
- [x] Security, secrets handling, and rollback are explicit
- [x] Answers *how*, not *what* ([PRD.md](PRD.md))
- [x] No invented facts; unknowns are marked `TBD`
