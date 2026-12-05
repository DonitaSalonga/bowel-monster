# Product Requirements Document (PRD)

**Project:** Bowel Monster — fun social poop tracker with Taglish AI bots (iPhone first)
**Date:** 2026-12-05
**Version:** 0.1
**Owner:** Donita Salonga
**Status:** Draft
**Last reconciled:** 2026-12-05 — built from DECISIONS-2026-12-05.md (all sections, latest wins), HANDOFF-2026-12-04.md, research outputs
**Index:** [INDEX.md](INDEX.md)
**DSD:** [DSD.md](DSD.md)
**SDD:** [SDD.md](SDD.md)
**QAD:** [QAD.md](QAD.md)
**BUILD:** [BUILD.md](BUILD.md)

---

## 1. Product Purpose & Value Proposition

Bowel Monster is a fun bowel movement tracker for Filipino Gen Z and millennials (18+) that turns logging into a barkada game. **Not a medical tool. Never diagnoses.** Log in under 10 seconds, get XP, a personal health rating and one tip, compete on a weekly friends scoreboard, and watch AI bot characters banter in Taglish about your log in a react-only group chat. Powered by **Supabase** (auth, Postgres with RLS, Realtime, Edge Functions) and an **AI provider (TBD, Donita choosing)** behind one swappable Edge Function. When the AI fails, a system note replaces the bots; logging, XP, rating and tip keep working. No ads, no data selling, no user photos, no location. Revenue: out of scope (Donita's marketing team decides); no payments in v1.

Positioning (research): Poop Map already owns "social + leaderboard poop tracker". Lead with Taglish bots, health rating + tip, privacy (no photos, no location, no ads).[^1]

---

## 2. Target Personas

**Primary Persona — Barkada member (The Player)**
- *Who they are:* Filipino Gen Z / millennial, 18+, on iPhone. Beta = Donita + 3 friends (all adults, private TestFlight). Then public iOS.
- *Their core frustration:* Tracking is boring alone; existing apps are English-only leaderboards.[^1]
- *What success looks like for them:* Logs fast, laughs at the bots, beats friends on the weekly board.

**Secondary Persona — Donita (The Owner / Moderator)**
- *Who they are:* App owner, non-developer, builds with AI coding agents; publishes on her personal Apple developer account.
- *Their core frustration:* Needs App Store-safe moderation and privacy without running a team.
- *What success looks like for them:* Reports land somewhere she can review; privacy rules enforced by the database, not by trust.

---

## 3. Core Features & Priorities

All v1 features are Must-Have (handoff + decisions treat them as v1). Cuts are listed as Won't-Have.

| ID | Feature | Description | Priority |
|----|---------|-------------|----------|
| PRD-F1 | **Sign-in & onboarding** | Sign in with Apple + Google (no passwords). Age gate: block under 18. Pick unique username after first sign-in. Bot pick step added in M5. | Must-Have |
| PRD-F2 | **Privacy notice & consents** | On first open: in-app privacy notice + consent screen. Required checkbox: group members see stool type, normal colors, ease through bots. Separate AI consent toggle that names the AI provider (TBD) and its data terms. Links to privacy policy. | Must-Have |
| PRD-F3 | **Logging** | Under 10 s. Time (default now, up to 24 h back, never future), Bristol type 1–7 (illustrated icons), ease (easy / some strain / difficult), color (brown, dark brown, yellow, green, pale/clay, black, red; illustrated swatches). Optional: blood flag, pain flag, note, water 0–15 glasses, fiber Low/Some/High. Edit/delete own logs any time; derived values recalculated; posted bot messages stay. | Must-Have |
| PRD-F4 | **XP (server only)** | 5 per log; +5 type 4; +3 easy; +2 if within 60 min of the time of day of any log yesterday. Max 15. Only first 3 logs per Asia/Manila day (by logged time) earn XP; later logs 0 XP, no bot exchange. Never trusted from app. XP is only for the friends ranking. | Must-Have |
| PRD-F5 | **After-log result** | Shows XP earned, rating (Bad / Ok / Fine / Excellent), one tip. No emoji. Rating = personal health label, separate from XP: starts Excellent, drops one level per problem (hard or watery type, strain, low water, low fiber, odd color); any red flag = Bad. Tip fixes the biggest problem. ~15 short tips. | Must-Have |
| PRD-F6 | **Red-flag doctor card** | Shown to log owner only when: blood flag, pain flag, black stool, red stool, or red-flag week (every log in last 7 Manila days is type 1–2, or every log is 6–7, with ≥5 logs). Copy: "This is not medical advice. These signs are worth checking with a doctor." Never "treat", "cure", "diagnose" anywhere. | Must-Have |
| PRD-F7 | **Offline outbox** | No signal: log saved on phone as "waiting to send", auto-sent when signal returns. Scoreboard and chat need internet. | Must-Have |
| PRD-F8 | **History** | Personal calendar + chart of own logs. | Must-Have |
| PRD-F9 | **Friends** | Search by username, request, both accept, remove friend. | Must-Have |
| PRD-F10 | **Weekly scoreboard** | Weekly XP ranking of you + friends, real-time. Week starts Monday 00:00 Asia/Manila; sum of XP of logs whose logged time is in the week (filter, no reset job). All-time stats on profile. | Must-Have |
| PRD-F11 | **Group chat (react-only)** | One group per person, created from friends, max 10 members. Creator invites; each invitee accepts; members can leave. Humans only react (4–5 illustrated reaction icons), never type. Chat exists only once created. If only one member left: "Group chat is closed because there are no members left aside from you." No bot posts without a real group. | Must-Have |
| PRD-F12 | **Bot characters** | 5 ready-made characters (§7.1, drafts pending Donita). Each user picks one at sign-up; can rename and switch later. | Must-Have |
| PRD-F13 | **AI bot exchanges** | One exchange per XP-earning log, ≤6 lines, in the log owner's group. Bots may mention type, ease, normal color; never blood, pain, black, red. Red-flag log = kind mode (one neutral line, no detail, no replies). Every line validated. On any failure: one system note "The bots are being fixed. They'll be back soon." No pre-written bot lines. Only members with AI consent take part. | Must-Have |
| PRD-F14 | **Report, block, username filter** | Report a bot message; block a user (removes friendship, blocks re-requests, removes from shared group, hides scores/messages both ways); username banned-word filter. Published contact email. (Apple 1.2) | Must-Have |
| PRD-F15 | **Notifications** | Push: friend requests; new bot exchanges or reactions in your group (mute switch); "a friend passed you on the scoreboard". Local daily reminder at user-picked time (on phone, no server). Never health details in text. | Must-Have |
| PRD-F16 | **Home-screen widget (iOS, medium)** | Your weekly rank + top 5 friends with weekly XP. Names, ranks, XP only. App refreshes it whenever the app runs; shows "updated X min ago". Not live. | Must-Have |
| PRD-F17 | **Account & data deletion** | In-app delete account: deletes every row for the user; revokes Sign in with Apple token. Contact email in app. | Must-Have |
| PRD-F18 | **Android app + Android widget** | Same codebase, later. Date TBD. | Won't-Have (v1) |
| PRD-F19 | **Payments / monetization** | Revenue plan owned by Donita's marketing team. Freemium research kept as input only. | Won't-Have (v1) |

---

## 4. User Stories & Acceptance Criteria

**US-01 — Sign in and set up**
> As a barkada member (Player), I want to sign in with Apple or Google and pick a username so that I can start fast without a password.

Acceptance Criteria:
- Given a new user, when they sign in with Apple or Google, then an account is created and they are asked for age, then username.
- Given an age under 18, when they submit the age gate, then sign-up is blocked and no profile is created. (Input form TBD: birth year vs full date of birth.)
- Given a username already taken or hitting the banned-word list, when submitted, then it is rejected with a plain message (PRD-F14).

**US-02 — Understand and consent**
> As a Player, I want a clear privacy notice and separate choices so that I know what friends and the AI see.

Acceptance Criteria:
- Given first open, when onboarding runs, then the privacy notice and consent screen show before any logging, with a link to the privacy policy.
- Given the consent screen, when the user has not ticked the group-sharing checkbox, then they cannot continue.
- Given the AI toggle, when shown, then it names the AI provider (TBD) and states its data terms; it is off unless the user turns it on (default TBD); it can be changed later in Profile.

**US-03 — Log in under 10 seconds**
> As a Player, I want to log a poop in a few taps so that tracking never feels like work.

Acceptance Criteria:
- Given the log screen, when the user picks type, ease, color and saves with defaults, then the log saves in under 10 s (manual timing).
- Given a time in the future or more than 24 h back, when saved, then it is rejected.
- Given an existing log, when the user edits or deletes it, then XP, rating, tip, red flag and scores are recalculated; posted bot messages stay.

**US-04 — Earn fair XP**
> As a Player, I want XP calculated by the server so that the scoreboard is fair.

Acceptance Criteria:
- Given a type 4, easy log within 60 min of yesterday's log time, when saved, then XP = 15.
- Given 3 logs already today (Asia/Manila, by logged time), when a 4th is saved, then XP = 0 and no bot exchange runs.
- Given a client that sends an XP value, when saved, then the server ignores it.

**US-05 — See my result**
> As a Player, I want a rating and one tip after each log so that I learn something.

Acceptance Criteria:
- Given a saved log with no problems and no red flag, when the result shows, then rating = Excellent.
- Given a log with two problems, when the result shows, then rating = Ok (two levels below Excellent).
- Given any red flag, when the result shows, then rating = Bad.
- Given any log, when the result shows, then exactly one tip shows, targeting the biggest problem, and no emoji appear.

**US-06 — Gentle doctor nudge**
> As a Player, I want a gentle card when something looks off so that I know to check with a doctor.

Acceptance Criteria:
- Given blood, pain, black or red stool, when the log saves, then the doctor card shows to the owner only.
- Given ≥5 logs in the last 7 Manila days all type 1–2 (or all 6–7), when a log saves, then the card shows.
- Given the card, when read, then it contains no "treat", "cure", or "diagnose".

**US-07 — Log without signal**
> As a Player, I want logs saved offline so that I never lose one.

Acceptance Criteria:
- Given no connection, when the user saves a log, then it shows "waiting to send".
- Given signal returns, when the app is running, then queued logs send automatically and get server XP.

**US-08 — See my history**
> As a Player, I want a calendar and chart so that I see my own pattern.

Acceptance Criteria:
- Given logs exist, when History opens, then a calendar and chart of own logs show.
- Given no logs, when History opens, then an empty state shows.

**US-09 — Add friends**
> As a Player, I want to find friends by username so that we can compete.

Acceptance Criteria:
- Given a username search, when user A sends a request and B accepts, then both appear on each other's scoreboard.
- Given a friendship, when either removes it, then both disappear from each other's scoreboard.

**US-10 — Weekly scoreboard**
> As a Player, I want a live weekly ranking so that the game feels alive.

Acceptance Criteria:
- Given friends log, when their XP changes, then my scoreboard updates in real time while the app is open.
- Given Monday 00:00 Asia/Manila, when the board loads, then only logs from the new week count; nothing is deleted.
- Given my profile, when opened, then all-time stats show.

**US-11 — Group chat**
> As a Player, I want one barkada group so that our bots can banter.

Acceptance Criteria:
- Given I have no group, when I create one from my friends and invitees accept, then the group has ≤10 members.
- Given I am already in a group, when invited to another, then I cannot join a second group.
- Given the chat, when I try to type, then there is no text input; I can only react with the 4–5 reaction icons.
- Given only one member left, when the chat opens, then it shows "Group chat is closed because there are no members left aside from you." and no bot posts.

**US-12 — My bot**
> As a Player, I want to pick, rename and switch my bot so that it feels like mine.

Acceptance Criteria:
- Given onboarding (from M5), when I pick one of 5 characters, then it is saved to my profile.
- Given Profile, when I rename or switch my bot, then future lines use the new name/character; past messages stay.

**US-13 — Bot banter**
> As a Player, I want bots to tease about my log in Taglish so that logging is fun.

Acceptance Criteria:
- Given an XP-earning log, an active group with ≥2 members, and my AI consent on, when it saves, then one exchange of ≤6 lines posts, shown a few seconds apart with typing dots.
- Given a red-flag log, when it saves, then my bot posts one kind neutral line naming no detail and no other bot replies.
- Given an AI error, refusal, or a line failing validation, when the exchange runs, then one system note "The bots are being fixed. They'll be back soon." posts and that log is never retried.
- Given a member without AI consent, when an exchange runs, then their data is excluded from the prompt and their logs trigger no exchange.

**US-14 — Stay safe**
> As a Player, I want to report and block so that I control who I see.

Acceptance Criteria:
- Given a bot message, when I report it, then a report is stored for Donita to review and I see a confirmation.
- Given I block a user, when done, then friendship ends, re-requests are blocked, they leave my shared group, and neither sees the other's scores or messages.
- Given the app, when I look for help, then a contact email is visible.

**US-15 — Get nudged**
> As a Player, I want useful notifications so that I don't miss the game.

Acceptance Criteria:
- Given a friend request, a group exchange/reaction (not muted), or a friend passing me, when it happens, then I get a push with no health details.
- Given a reminder time set, when it arrives, then a local notification fires (no server).
- Given group mute on, when an exchange posts, then no group push is sent.

**US-16 — Widget**
> As a Player, I want a home-screen widget so that I see the race at a glance.

Acceptance Criteria:
- Given the widget is added, when the app opens, a log saves, or a foreground score event arrives, then the widget data refreshes.
- Given the widget, when shown, then it has my weekly rank, top 5 friends with weekly XP, "updated X min ago", and no health data.

**US-17 — Delete my account**
> As a Player, I want to delete my account in the app so that my data is gone.

Acceptance Criteria:
- Given Profile, when I confirm delete, then every row for me is deleted and my Apple token is revoked (if signed in with Apple).
- Given no stored Apple token, when I delete, then data is deleted anyway and I am told how to revoke manually.

---

## 5. App Flow & UX Intent

**Design reference:** see [DSD.md](DSD.md)

### 5.1 Screen Inventory

Navigation shell (tabs vs other): TBD by designers; every screen below must be reachable.

| Screen | Purpose | Entry points | States to design |
|--------|---------|--------------|------------------|
| S1 Sign-in | Apple / Google sign-in | Cold launch, signed out | loading / error / success |
| S2 Age gate | Block under 18 | After first sign-in | error (blocked) / success |
| S3 Privacy & consent | Notice, group-sharing checkbox, AI toggle | After S2; Profile (AI toggle) | loading / error / success |
| S4 Username | Pick unique username | After S3 | error (taken / filtered) / loading / success |
| S5 Bot pick | Pick 1 of 5 characters | After S4 (from M5); Profile (switch) | loading / error / success |
| S6 Log | New or edit log | Home, History (edit) | empty (defaults) / loading / error / offline "waiting to send" / success |
| S7 Result | XP, rating, tip | After S6 save | loading / error / success |
| S8 Doctor card | Red-flag nudge | Over S7 when red flag | success only |
| S9 History | Calendar + chart | Nav | empty / loading / error / success |
| S10 Friends | Search, requests, list, remove, block | Nav, push | empty / loading / error / success |
| S11 Scoreboard | Weekly ranking | Nav, push, widget tap | empty (no friends) / loading / error / success |
| S12 Group chat | Bot exchanges, reactions, invites, members, leave, report | Nav, push | empty (no group) / closed (one member) / loading / error / success |
| S13 Profile & settings | All-time stats, bot rename/switch, AI toggle, group mute, reminder time, contact email, delete account | Nav | loading / error / success |
| S14 Widget (iOS medium) | Rank + top 5 | Home screen | empty (no friends) / stale ("updated X min ago") / success |

### 5.2 App Flow

**Legend:** `[Screen]` = a screen · `{Decision}` = a branch · `((Exit))` = terminal/leave · `-->|condition|` = conditional path.

**Linear (primary path — Player):**

`S1 Sign-in → S2 Age gate → S3 Consent → S4 Username → S5 Bot pick → S6 Log → S7 Result [| S8 Doctor card] → S11 Scoreboard / S12 Group chat`

**Branching (Mermaid — version-controlled):**

```mermaid
flowchart TD
    Start["App launch"] --> Auth{"Session valid?"}
    Auth -->|Yes| Home["S6 Log (home)"]
    Auth -->|No| Login["S1 Sign-in"]
    Login --> AuthResult{"Sign-in ok?"}
    AuthResult -->|No| Login
    AuthResult -->|Yes, new user| Age{"S2 Age 18+?"}
    AuthResult -->|Yes, returning| Home
    Age -->|No| Blocked(("Blocked, exit"))
    Age -->|Yes| Consent["S3 Privacy & consent"]
    Consent --> Username["S4 Username"]
    Username --> UOK{"Unique and passes filter?"}
    UOK -->|No| Username
    UOK -->|Yes| BotPick["S5 Bot pick"]
    BotPick --> Home

    Home --> Save{"Online?"}
    Save -->|No| Outbox["Waiting to send"] --> Home
    Save -->|Yes| Result["S7 Result"]
    Result --> RF{"Red flag?"}
    RF -->|Yes| Card["S8 Doctor card"] --> Home
    RF -->|No| Home

    Home --> History["S9 History"]
    Home --> Friends["S10 Friends"]
    Home --> Board["S11 Scoreboard"]
    Home --> Group["S12 Group chat"]
    Home --> Profile["S13 Profile & settings"]
    Group --> Members{"Active members >= 2?"}
    Members -->|No| Closed["Closed note, no bots"]
    Members -->|Yes| Chat["Bot lines + reactions"]
    Profile --> Delete{"Delete account?"}
    Delete -->|Yes| Gone(("Account deleted"))
    Widget["S14 Widget"] --> Board
```

**Flow annotations:**

| Flow concern | Detail |
|--------------|--------|
| Entry points | Cold launch; push (friend request → S10, group → S12, passed you → S11); widget tap → S11 (deep-link target TBD) |
| Decision branches | "Session valid?" / "18+?" / "Username ok?" / "Online?" / "Red flag?" / "≥2 active members?" |
| Dead ends | Under 18 = blocked exit. Failed sign-in loops to S1. Username rejected loops to S4. |
| Abandonment / exit | Onboarding resume point: TBD. Unsent logs persist in phone outbox. |
| Edge cases | Offline log → outbox. AI down → system note, logging unaffected. 4th+ log today → 0 XP, no exchange. Group before first invite accepted: TBD (treat as closed?). |

### 5.3 Onboarding Flow

- **Aha / first-value moment:** first log → XP + rating + tip (S7).
- **Time-to-first-value target:** TBD minutes (sign-in, age, consent, username, bot pick, first log).
- **Skippable / resumable:** Consent and age gate not skippable. Resume behavior TBD.
- **Friction budget:** No passwords. Log itself under 10 s.

### 5.4 UX Constraints

- iPhone first; native iPhone feel (native stack transitions, swipe-back). Android later.
- Screens in English; bots speak Taglish. Light/dark follow phone setting.
- Logging under 10 s; works offline. Scoreboard and chat need internet.
- No emoji in UI indicators and none on the after-log screen. No user photos anywhere.
- Notifications and widget never show health details (type, color, ease, blood, pain, notes).
- No medical wording; App Store category Entertainment; Apple age rating set manually to 18+.

### 5.5 Instrumentation & Event Taxonomy

No analytics SDK in v1 (handoff decision). Counts come from own database + App Store Connect stats. Success metrics: TBD (not defined in sources).

| Event name | Fires when | Key properties | Feeds metric |
|------------|-----------|----------------|--------------|
| — (DB row) `logs` insert | Log saved | `user_id, logged_at, xp` | TBD |
| — (DB row) `messages` insert, kind=system | AI failure note posted | `group_id, log_id` | AI failure rate (TBD target) |

**Analytics tool:** None (privacy; health data).

---

## 6. Out of Scope for This Release

- **Android app + widget (PRD-F18)** — same codebase, later; date TBD.
- **Payments / revenue (PRD-F19)** — Donita's marketing team decides.
- **Streaks, user photos, Apple Health, Apple Watch, web version, typing in group chat, more than one group per person, ads** — cut in handoff.
- **Pre-written / backup bot lines** — never; AI failure shows the system note only.
- **Parental consent flow (16–17)** — dropped with 18+ decision.
- **Legal check** — dropped (Donita's call, 2026-12-05).
- **Live widget updates (WidgetKit push)** — widget refreshes only when the app runs.
- **Analytics SDK, EAS Update, Detox/Maestro E2E, state-management or styling library** — left out deliberately.

---

## 7. AI / Agent Feature Specifications

**AI Component:** Bot exchange writer (PRD-F13).
**Platform:** TBD — Donita choosing the provider. Called only from ONE swappable AI-provider Supabase Edge Function (see [SDD.md](SDD.md) SDD-API7). Earlier candidates (Anthropic Haiku, Gemini API, OpenRouter :free) are reference only; none is final.
**Model(s):** TBD (one model, set by config).
**Reasoning:** Provider-agnostic contract so the provider can change without app changes.

**What the AI does:** writes one short Taglish exchange per XP-earning log: (1) owner's bot opens, bragging about its owner; (2) other consenting members' bots reply and tease; (3) a closing line ends it (closer speaker: TBD). Code, not AI, picks speakers and enforces ≤6 lines.

**Input → Output contract:**
- Input (allowed only): usernames, bot names/characters, XP, rating, weekly rank, Bristol type, ease, color only if not black/red. Research suggests pseudonyms ("Friend A") instead of usernames: TBD.
- Never sent: blood, pain, black/red color, notes, water, fiber, birth date/year, user IDs. Non-consenting members excluded entirely.
- Red-flag logs: "kind mode" only; one neutral owner-bot line, no detail.
- Output: structured lines (speaker slot + text), ≤6.
- Latency: TBD. Lines inserted at once; app staggers display with typing dots.

**Tone rules:** Taglish, short, no emoji, playful. Teasing only about poop and points; never looks, weight, body, family, gender, religion, money, or anything hurtful. Example of intended humor: "nahirapan ba sa pag-ire".

**Human-in-the-loop points:**
- 20-sample Taglish test: Donita judges before the provider/model is locked (M5).
- Bot characters (§7.1): Donita approves before art and prompts are final.
- Reports on bot messages: Donita reviews (Supabase dashboard); response routine TBD.

**Fallback behavior when AI fails or is unavailable:**
- Provider error after retries (retry policy TBD per provider), refusal, bad output, or any line failing validation → insert ONE system message: "The bots are being fixed. They'll be back soon." That log's exchange is skipped for good.
- Logging, XP, rating, tip keep working when AI is down. No silent failures. No pre-written bot lines.

**Token / cost budget per operation:** TBD (depends on provider). Volume cap: ≤3 exchanges per user per day. Prior estimate (Haiku, reference only): ~1,500 in + ~300 out tokens per exchange.

### 7.1 Bot characters — DRAFT, pending Donita's approval

> [!IMPORTANT]
> Drafts only. Names and personalities need Donita's yes. Sample lines are **illustrative tone guides for the prompt writer and designers only**: never shipped, never stored, never used as fallback. Runtime lines always come from the AI. Samples use only allowed fields.

| # | Draft name | Personality | Voice style notes | Illustrative tone sample (not a runtime line) |
|---|-----------|-------------|-------------------|-----------------------------------------------|
| 1 | Ate Ire | Bossy-caring big sister; proud, a bit nagging | Warm "ate" register, "ha", "ay naku" | "Ay naku, type 4 at easy? Proud si Ate sa'yo ha." |
| 2 | Pareng Plop | Chill tambay hype-man | "Pare", laid-back, slangy | "Pare, 15 XP agad? Ikaw na hari ng trono." |
| 3 | Bebe Bloop | Conyo Gen Z, dramatic kilig | English-heavy conyo Taglish, "like", "sana all" | "Wait, smooth and easy? Like, sana all talaga." |
| 4 | Lolo Labas | Old-school lolo, telenovela drama, proverbs | Formal-ish Tagalog, "apo", mock-wise | "Noong panahon ko walang XP-XP, apo. Pero saludo ako." |
| 5 | Coach Kabag | Sports commentator, scoreboard trash talk | Play-by-play, caps-free hype, rank talk | "Nahirapan ba sa pag-ire? Pero nasa top 3 pa rin, mga kaibigan!" |

---

## 8. Dependencies & Assumptions

**Dependencies:**
- **AI provider choice (Donita)** — hard dependency for PRD-F13 / M5. Consent toggle and privacy notice must name it.
- Donita's personal Apple Developer account (has it, individual).
- Accounts to create: Supabase (Singapore), Expo/EAS, AI provider (TBD), Sentry, GitHub (private code repo + public privacy-page repo), support Gmail (contact email).
- Privacy policy URL (GitHub Pages, public repo).
- NPC (PH National Privacy Commission) sworn declaration while under 1,000 users (government filing, kept per decisions). Registration vs declaration not legally confirmed (legal check dropped).
- Supabase Pro before public launch (backups, no pausing).

**Assumptions:**
- Beta testers on iPhone, adults.
- Apple may apply Guideline 5.1.1(ix) (sensitive data from individual developer); rejection possible. Mitigation: Entertainment, no medical wording.
- AI provider free/paid limits unknown until chosen.

**Open items (TBD):**
1. AI provider + model, retry policy, cost, consent/privacy wording (Donita).
2. Age gate input: birth year (handoff) vs full date of birth (research: year alone can't tell 17 from 18).
3. Rating thresholds: what counts as hard/watery type, strain, low water, low fiber, odd color; whether blank optional fields count; problem priority for the tip.
4. Tip list (~15 tips) wording.
5. Reaction set (4–5 icons) names and art.
6. Bot character approval (§7.1) and placeholder art.
7. Closing-line speaker in an exchange.
8. Group state before first invite accepted.
9. Pseudonyms vs usernames sent to AI.
10. AI toggle default (off assumed).
11. Report response routine for Donita.
12. Android date; public iOS launch date.
13. Success metrics.
14. Navigation shell / tab layout.

---

## 9. Implementation Plan

Milestone IDs match [BUILD.md](BUILD.md). Each milestone ends with Donita testing on her iPhone (dev build or TestFlight). Handoff order kept; M9 (public iOS) added from decisions; Android moved to M10.

| # | Phase / Milestone | Entry criteria | Exit criteria (Definition of Done) | Deliverable | Depends on | Owner (DRI) | Top risk |
|---|-------------------|----------------|-------------------------------------|-------------|------------|-------------|----------|
| M1 | Setup & onboarding | Docs approved | PRD-F1, PRD-F2 done; Apple refresh token stored server-side; QA-T1, QA-T2, QA-T19, QA-T20, QA-T32 pass | Dev build with sign-in, age gate, consent, username | — | Donita | Apple refresh token not exposed by native flow |
| M2 | Logging | M1 | PRD-F3–F7 done; QA-T3–T8, QA-T21–T24 pass | Log, XP, rating, tip, doctor card, outbox | M1 | Donita | Rating thresholds TBD |
| M3 | History | M2 | PRD-F8; QA-T9 pass | Calendar + chart | M2 | Donita | — |
| M4 | Friends & scoreboard | M3 | PRD-F9, PRD-F10, block part of PRD-F14; QA-T10, QA-T11, QA-T15, QA-T25 pass | Friends, live scoreboard, block | M3 | Donita | RLS join leaks |
| M5 | Group chat & bots | M4 + AI provider chosen | PRD-F11–F13, report part of PRD-F14; QA-T12–T14, QA-T26–T30, QA-T36, QA-T37 pass (QA-T37 = 20-sample test approved) | Groups, reactions, bot pick, AI exchanges | M4 | Donita | Provider undecided; Taglish quality |
| M6 | Notifications | M5 | PRD-F15; QA-T16, QA-T31 (push part), QA-T35 pass | Push + local reminder | M5 | Donita | — |
| M7 | Widget | M6 | PRD-F16; QA-T17, QA-T31 (widget part) pass | iOS medium widget | M6 | Donita | Staleness |
| M8 | Release prep & beta | M7 | PRD-F17; QA-T18, QA-T33, QA-T34; [QAD.md](QAD.md) §8 met; TestFlight to 4 testers | Private TestFlight beta | M7 | Donita | RLS bug leaking logs |
| M9 | Public iOS release | Beta feedback in | Supabase Pro; AI limits fit scale; App Review passed | Public App Store release | M8 | Donita | 5.1.1(ix) rejection |
| M10 | Android (later, out of v1) | M9 | TBD | Android app + widget | M9 | Donita | 12-tester / 14-day Play closed test |

**Rollout strategy:** `phased` — private TestFlight (Donita + 3 friends), then public iOS, then Android later.

**Rollback plan:**
- *Trigger criteria:* any RLS leak of `logs` (P0); harmful bot output reported; AI cost/limit breach.
- *Revert mechanism:* AI: disable the AI-provider Edge Function (config) → every exchange becomes the system note; app keeps working. App: previous TestFlight/App Store build. Migrations backward-compatible for one release. Feature-flag name: TBD.

---

## Self-Check

- [x] Every Must-Have feature in Section 3 has at least one user story in Section 4 (`PRD-F#` → `US-##`)
- [x] Acceptance criteria are testable (Given/When/Then format)
- [x] Section 5.1: every interactive screen defines states
- [x] Section 5.2: app flow diagram covers every screen in 5.1
- [x] Section 5.2: entry, exit, and edge cases annotated
- [ ] Section 5.5: success metrics — TBD (not in sources)
- [x] Section 6 explicitly names things that were discussed but cut
- [x] Section 7 is filled — provider TBD by design, contract, HITL, fallbacks; cost TBD
- [x] Section 8 calls out the AI provider choice as a hard dependency
- [x] Section 9 covers all phases, with risks, a rollback trigger, and a revert mechanism
- [x] Milestone IDs match [BUILD.md](BUILD.md)
- [x] This document answers *what* to build (architecture in [SDD.md](SDD.md))
- [x] No invented facts; unknowns are marked `TBD`

## References

[^1]: /home/box/shared/research/outputs/bowel-monster/product.md (Poop Map incumbent; Apple 1.2, 1.4.1, 5.1.1, 5.1.2 findings).
