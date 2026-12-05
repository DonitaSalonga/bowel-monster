# Design System Document (DSD)

**Project:** Bowel Monster — fun social poop tracker with Taglish AI bots (iPhone first)
**Date:** 2026-12-05
**Version:** 0.1
**Owner:** Donita Salonga
**Status:** Draft
**Last reconciled:** 2026-12-05 — screens from PRD §5.1; draft palette from [tools/contrast-check.py](tools/contrast-check.py) (all pairs pass)
**Index:** [INDEX.md](INDEX.md)
**PRD:** [PRD.md](PRD.md)
**SDD:** [SDD.md](SDD.md)

---

## 0. Designer Handoff Guide

### 0.1 The app in 30 seconds

- Fun poop tracker for Filipino Gen Z / millennials, 18+. Not medical; App Store category Entertainment.
- iPhone first (Android later, same code). Native iPhone feel. Light + dark follow the phone.
- Built with Expo (React Native) + Supabase backend. Styling is plain React Native `StyleSheet` (no CSS, no web).
- Log in under 10 s: Bristol type (7 icons), ease, color (7 swatches), optional extras.
- Server gives XP, a rating (Bad / Ok / Fine / Excellent) and one tip. Gentle doctor card on red flags.
- Friends + weekly scoreboard (live). One react-only group chat (max 10): humans react, AI bots talk in Taglish.
- 5 bot characters (drafts in [PRD.md](PRD.md) §7.1). Medium iOS home-screen widget.
- Screens in English. No emoji as UI. No user photos. No health details in notifications or widget.

### 0.2 Read first

> [!IMPORTANT]
> **Designers' agent: read [PRD.md](PRD.md) and [SDD.md](SDD.md) carefully before designing.** PRD = what the app does, its screens (§5.1), flow (§5.2), and rules. SDD = how it is built: data model (§4), contracts (§5), what each screen can get from the backend. Follow them. Do not add screens, fields, or features that are not in the PRD. If a design needs data the SDD does not have, flag it; do not assume.

### 0.3 How designs plug in

- Use the token names in §2 exactly (camelCase; match `src/theme/tokens.ts` and [tools/contrast-check.py](tools/contrast-check.py)). New color = add a token + re-run the contrast check.
- Every component has an ID (`DSD-C#`) and must show empty / loading / error / success (or N/A).
- Every screen shows only the data in §0.5. Field names = SDD §4 columns.

### 0.4 Asset & export specs

| Asset | Count | Format | Notes | File name |
|-------|-------|--------|-------|-----------|
| Bristol type icons | 7 | SVG (rendered with `react-native-svg`) | Illustrated, no photos; light + dark legible | `bristol-type-1.svg` … `bristol-type-7.svg` |
| Color swatches | 7 | SVG or token fill | brown, dark brown, yellow, green, pale/clay, black, red. 2 pt `borderStrong` outline where fill < 3:1 | `color-brown.svg`, `color-dark-brown.svg`, `color-yellow.svg`, `color-green.svg`, `color-pale-clay.svg`, `color-black.svg`, `color-red.svg` |
| Reaction icons | 4–5 | SVG | Illustrated, not emoji. Set + names TBD | `reaction-<name>.svg` |
| Bot avatars | 5 | PNG @1x/@2x/@3x or SVG (TBD) | Placeholder art OK for beta; characters pending approval | `bot-<slug>.png` (e.g. `bot-ate-ire`) |
| App icon | 1 | PNG 1024×1024, no transparency (App Store) | Light; dark/tinted variants TBD | `app-icon.png` |
| Widget (medium) | 1 layout | Built in code (`expo-widgets`, SwiftUI components) | Design light + dark, empty, stale | — |
| Empty-state art | TBD | SVG | Optional | `empty-<screen>.svg` |

Rules: no emoji, no photos, no text baked into images (localization + Dynamic Type). Export at the sizes above; vector preferred.

### 0.5 Data each screen shows

| Screen | Shows (source) | Never shows |
|--------|----------------|-------------|
| S1 Sign-in | Apple + Google buttons | — |
| S2 Age gate | Age input (birth year vs full date: TBD) | — |
| S3 Privacy & consent | Notice text, group-sharing checkbox (type, normal colors, ease visible via bots), AI toggle naming provider **TBD**, privacy policy link | — |
| S4 Username | `profiles.username` input, taken/filtered error | — |
| S5 Bot pick | 5 characters: name, avatar, one-line personality (PRD §7.1) | Sample lines (tone guide only) |
| S6 Log | `logged_at`, `bristol_type`, `ease`, `color`, `blood`, `pain`, `note`, `water_glasses`, `fiber`; outbox state | — |
| S7 Result | `xp`, `rating`, `tip` (from trigger) | emoji |
| S8 Doctor card | Fixed copy (PRD-F6) | which flag triggered it to others |
| S9 History | Own `logs` over time (calendar + chart) | — |
| S10 Friends | usernames, request status, remove, block | friends' logs |
| S11 Scoreboard | weekly rank, username, bot name, weekly XP (`scores` week sum) | rating detail beyond `scores` (TBD if rating shown) |
| S12 Group chat | `messages` (bot_name, bot_character, text, created_at, kind), `reactions`, members, invite state, closed note | typing input |
| S13 Profile | all-time stats (TBD which), bot name/character, AI toggle, group mute, reminder time, contact email, delete account | — |
| S14 Widget | my weekly rank + XP, top 5 friends (name, rank, weekly XP), "updated X min ago" | any health data |

### 0.6 Naming

- Tokens: camelCase (`surfaceBase`, `textPrimary`, `botTint1`).
- Components: `DSD-C#` + PascalCase name (e.g. `DSD-C7 ChatBubble`).
- Screens: `S#` + name from PRD §5.1.
- Assets: kebab-case, see §0.4. Bot slugs = draft names until approved.
- Design files: frame names `S#-ScreenName-state-theme` (e.g. `S7-Result-success-dark`).

---

## 1. Design Philosophy & Intent

Bowel Monster balances playful barkada humor with native iPhone calm: a **"cheeky but clean"** look (name proposed). Avoid medical/clinical looks and avoid emoji clutter. Purple primary + warm amber accent on warm off-white (light) or deep purple-black (dark).

**Core Principles:**
1. **Fast:** logging fits one screen; ≤10 s.
2. **Not medical:** no clinical icons, no diagnosis language; doctor card gentle.
3. **Private by default:** health details only on the owner's own screens.
4. **Honest states:** offline, stale widget, AI down all visible in plain words.
5. **Native feel:** iOS patterns, system font, swipe-back, haptics on XP.

---

## 2. Core Tokens

### 2.1 Colors

Draft palette from [tools/contrast-check.py](tools/contrast-check.py) (existing project file, author not recorded; designers may change, then re-run the script). All listed pairs pass WCAG (checked 2026-12-05).

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `surfaceBase` | `#FFF8EE` | `#14101D` | App background |
| `surfaceCard` | `#FFFFFF` | `#211A31` | Cards, sheets |
| `surfaceSunken` | `#F4EADB` | `#0E0B15` | Inputs, wells |
| `border` | `#E3D6C3` | `#3A3050` | Dividers |
| `borderStrong` | `#8A7D6B` | `#8B7FA3` | Input borders, toggle off, swatch outline |
| `textPrimary` | `#231A33` | `#F5F0FF` | Body text |
| `textMuted` | `#655A75` | `#B5AAC9` | Secondary text, timestamps |
| `textOnPrimary` | `#FFFFFF` | `#1A1030` | Label on primary |
| `textOnAccent` | `#231A33` | `#231A33` | Label on accent |
| `primary` | `#6B3FD4` | `#A98BFF` | Primary actions, links, focus |
| `primaryPressed` | `#5530B3` | `#C0A8FF` | Pressed primary |
| `primarySoft` | `#EFE8FF` | `#2F2352` | Selected chip, "you" row |
| `onPrimarySoft` | `#4A24A8` | `#D8C9FF` | Text on primarySoft |
| `accent` | `#FFB020` | `#FFC24D` | XP pop |
| `accentSoft` | `#FFF1D0` | `#4A3A12` | Accent background |
| `danger` | `#C42B3A` | `#FF7A87` | Destructive, errors, rating Bad |
| `dangerSoft` | `#FDE8EA` | `#4A1F28` | Bad chip bg |
| `textOnDanger` | `#FFFFFF` | `#1A1030` | Label on danger |
| `warning` | `#8F5400` | `#FFB84D` | Rating Ok, doctor card accent |
| `warningSoft` | `#FFF0D6` | `#46330F` | Doctor card bg |
| `success` | `#17795A` | `#4FD1A1` | Rating Excellent |
| `successSoft` | `#E1F5EC` | `#173A2F` | Excellent chip bg |
| `info` | `#12707D` | `#5CC8D6` | Rating Fine |
| `infoSoft` | `#DDF2F5` | `#143940` | Fine chip bg |
| `swBrown` … `swRed` | see script | same | Stool color swatches (fixed both themes) |
| `botTint1`–`botTint5` | `#EFE8FF` `#FFF1D0` `#E1F5EC` `#FFE4EC` `#DFF1FA` | `#2F2352` `#4A3A12` `#173A2F` `#4A2234` `#173448` | Bubble per bot character 1–5 |

### 2.2 Typography

System font for native feel (proposed; designers confirm). Support Dynamic Type.

| Role | Font Family | Weight | Usage |
|------|-------------|--------|-------|
| **Display/Headings** | System (SF Pro on iOS) | TBD | Titles, XP number |
| **Body/UI** | System (SF Pro on iOS) | TBD | Text, buttons |
| **Monospace/Data** | N/A | — | Not needed |

Type scale: TBD.

### 2.3 Spacing & Layout

- **Base unit:** TBD (designers).
- **Border radius:** TBD. Full = 9999.
- **Borders:** 1 pt `border`; inputs `borderStrong`.
- **Shadows:** TBD (iOS-subtle).
- **Touch target:** ≥ 44×44 pt.

---

## 3. Component Specifications

### 3.1 Buttons & Actions (`DSD-C1`)

| State | Visual | Notes |
|-------|--------|-------|
| **Primary** | `primary` fill, `textOnPrimary` | Save log, continue |
| **Secondary** | `borderStrong` outline, `textPrimary` | Alternatives |
| **Danger** | `danger` fill, `textOnDanger` | Delete account, block |
| **Ghost/Tertiary** | `primary` text | Links (privacy policy, contact email) |
| **Loading** | Inline spinner, label kept, disabled | Prevent double submit |
| **Sign-in** | Apple + Google per their brand rules | S1 |

### 3.2 Log Screen (`DSD-C2`, PRD-F3)

Primary UI: one screen, no scrolling target for required fields (TBD if achievable).
- **Time:** defaults "Now"; picker limited to last 24 h, no future.
- **Bristol picker:** 7 illustrated icons, single select, label "Type 1–7".
- **Ease:** 3-way segmented (easy / some strain / difficult).
- **Color:** 7 swatches, single select, outlined where needed.
- **Optional (collapsed):** blood toggle, pain toggle, note, water counter 0–15, fiber Low/Some/High.
- **States:** empty = defaults; loading = save spinner; error = inline plain message; offline = `DSD-C14` "waiting to send"; success → S7.

### 3.3 Result Card (`DSD-C3`, PRD-F4, PRD-F5)

- XP earned (`accent` pop + haptic; "0 XP" for 4th+ log, copy TBD), rating chip (`DSD-C4`), one tip. No emoji.
- **Loading:** skeleton while trigger returns. **Error:** "Saved. Couldn't load your result." (copy TBD). **Success:** XP + rating + tip.

### 3.4 Rating Chip (`DSD-C4`, PRD-F5)

| Badge | Visual | Usage |
|-------|--------|-------|
| **Excellent** | `success` on `successSoft` | No problems |
| **Fine** | `info` on `infoSoft` | 1 problem |
| **Ok** | `warning` on `warningSoft` | 2 problems |
| **Bad** | `danger` on `dangerSoft` | 3+ problems or any red flag |

Text label always shown (never color alone).

### 3.5 Inputs & Forms (`DSD-C5`, PRD-F1, PRD-F2)

- Username, age input, consent checkbox, AI toggle, reminder time picker.
- Labels above fields; focus ring `primary`.
- **Validation:** on submit; `danger` text, plain words ("That username is taken" not "23505 unique violation").

### 3.6 Doctor Card (`DSD-C6`, PRD-F6)

- `warningSoft` bg, `textPrimary` body. Copy: "This is not medical advice. These signs are worth checking with a doctor." Dismiss button. Not alarming; no red siren styling. Owner only. Empty/loading/error: N/A.

### 3.7 Chat Bubble (`DSD-C7`, PRD-F11, PRD-F13)

- **Bot line:** avatar (`DSD-C9`), bot name, bubble in `botTint<character>`, `textPrimary`.
- **Typing dots:** shown between staged lines (a few seconds apart).
- **System note:** centered, `textMuted`, no bubble: "The bots are being fixed. They'll be back soon."
- **Closed state:** "Group chat is closed because there are no members left aside from you."
- **Empty (no group):** CTA to create group from friends. **Loading:** skeleton. **Error:** plain retry message.
- Long-press / menu: react (`DSD-C8`), report (`DSD-C15`). No text input anywhere.

### 3.8 Reaction Bar (`DSD-C8`, PRD-F11)

4–5 illustrated icons (set TBD), counts, own reaction highlighted `primarySoft`.

### 3.9 Bot Character Card (`DSD-C9`, PRD-F12)

Avatar, draft name, one-line personality, tint 1–5. Used in S5 pick, S13 switch, chat avatar. Rename field uses `DSD-C5`.

### 3.10 Scoreboard Row (`DSD-C10`, PRD-F10)

Rank, username, bot name, weekly XP. "You" row `primarySoft`. Empty: "Add friends to start the race" (copy TBD). Loading: skeleton rows. Error: retry.

### 3.11 Friend Row (`DSD-C11`, PRD-F9, PRD-F14)

Username + actions: request / accept / remove / block (block = `danger`, with confirm). Empty search: "No one with that username".

### 3.12 History Calendar & Chart (`DSD-C12`, PRD-F8)

Hand-drawn with `react-native-svg`. Calendar dots per day; chart of types over time (chart type TBD). Empty / loading / error states.

### 3.13 Widget (`DSD-C13`, PRD-F16)

Medium only. My rank + weekly XP, top 5 friends (name, rank, XP), "updated X min ago" in `textMuted`. Empty: "Add friends in Bowel Monster". Light + dark. No health data.

### 3.14 Outbox Pill (`DSD-C14`, PRD-F7)

"Waiting to send" on unsent logs; disappears when sent.

### 3.15 Report Sheet (`DSD-C15`, PRD-F14)

Confirm report of a bot message; reason options TBD; success "Thanks, we'll review it." (copy TBD).

---

## 4. Screens & UX States

| Screen (from PRD) | Layout / shell | Components used | Empty | Loading | Error | Success |
|-------------------|----------------|-----------------|-------|---------|-------|---------|
| S1 Sign-in | Full screen | DSD-C1 | N/A | spinner on button | plain error, retry | → S2 / home |
| S2 Age gate | Onboarding stack | DSD-C5, C1 | N/A | button spinner | "You must be 18+ to use Bowel Monster" (copy TBD) | → S3 |
| S3 Privacy & consent | Onboarding stack | DSD-C5, C1 | N/A | button spinner | checkbox required | → S4 |
| S4 Username | Onboarding stack | DSD-C5, C1 | N/A | checking | taken / filtered | → S5 |
| S5 Bot pick | Onboarding / modal | DSD-C9, C1 | N/A | skeleton | retry | saved |
| S6 Log | Main | DSD-C2, C1, C14 | defaults | save spinner | inline | → S7 |
| S7 Result | Sheet/screen | DSD-C3, C4 | N/A | skeleton | DSD-C3 error | shown |
| S8 Doctor card | Over S7 | DSD-C6 | N/A | N/A | N/A | shown |
| S9 History | Main | DSD-C12 | no logs | skeleton | retry | calendar + chart |
| S10 Friends | Main | DSD-C11, C5 | no friends | skeleton | retry | list |
| S11 Scoreboard | Main | DSD-C10 | no friends | skeleton | retry | live list |
| S12 Group chat | Main | DSD-C7, C8, C9, C15 | no group / closed | skeleton | retry | messages |
| S13 Profile & settings | Main | DSD-C1, C5, C9 | N/A | skeleton | retry | saved |
| S14 Widget | Home screen | DSD-C13 | no friends | N/A | stale (updated X min ago) | shown |

---

## 5. Accessibility (a11y)

Consumer app on iOS; target WCAG 2.x AA (AA level chosen as default; confirm).

| Requirement | Implementation |
|-------------|----------------|
| **Color Contrast** | Text ≥ 4.5:1, UI/graphics ≥ 3:1. Verified by [tools/contrast-check.py](tools/contrast-check.py), 0 fails (e.g. `textPrimary` on `surfaceBase` 15.72:1 light / 16.75:1 dark; `primary` on `surfaceCard` 6.39:1 / 6.23:1). |
| **Screen Readers** | VoiceOver: `accessibilityLabel` on every icon (Bristol type names, colors, reactions). Chat region announces new lines politely. |
| **Keyboard Nav** | N/A on iPhone; support VoiceOver focus order. |
| **Reduced Motion** | Respect iOS Reduce Motion: no XP pop scale, no staggered typing animation (show lines directly). |
| **Target Sizes** | ≥ 44×44 pt; small icons padded. |
| **Text** | Dynamic Type; no text in images. |

---

## 6. Animation & Motion

- **Duration:** fast (TBD ms).
- **Easing:** ease-out entering; ease-in leaving.
- **XP pop:** scale/fade in + light haptic (Reanimated + `expo-haptics`).
- **State changes:** native stack transitions, swipe-back.
- **Bot lines:** staggered a few seconds apart with typing dots (exact delay TBD).

---

## 7. Implementation Notes

- **Styling:** React Native `StyleSheet`; tokens in `src/theme/tokens.ts` (keep in sync with §2.1 and the contrast script).
- **Icons:** custom illustrated SVGs via `react-native-svg`. Emoji never used as indicators.
- **Brand icons:** Apple / Google sign-in buttons follow their guidelines.
- **Persistent layouts:** Expo Router layouts; nav shell TBD.
- **Localized loading:** spinners in content; shell stays usable.
- **Theme support:** light + dark from v1, follows system.

---

## Self-Check

- [x] Defines the core visual philosophy
- [x] Includes hex codes; font family (system, proposed)
- [x] §2.1 tokens match [tools/contrast-check.py](tools/contrast-check.py)
- [x] Every component has a stable `DSD-C#` and cites a `PRD-F#` where it serves one
- [x] Every component and PRD screen in §4 defines states (or N/A)
- [x] Defines the primary UI pattern (`DSD-C2`) incl. offline state
- [x] Accessibility present (contrast verified, VoiceOver, reduced motion, targets)
- [x] Designer handoff guide (§0) present
- [x] No invented facts; unknowns are marked `TBD`
