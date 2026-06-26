# Ignition — "Aggressive Accountability" Edition
**Project spec & architecture — single source of truth for Claude Code + Antigravity**

Last updated: 2026-06-26
Status: 🟡 Pre-build — spec finalized, no code written yet

---

## 0. How to use this file (read this first, both agents)

This file is the **contract**. If Claude Code starts the React Native app and
Antigravity later picks up the bot/backend (or vice versa), both should:

1. Read `PROGRESS.md` first — it's the live state tracker, updated after every
   work session.
2. Read this file (`PROJECT_SPEC.md`) for "what are we building and why."
3. Never silently change scope. If something here is wrong or outdated, edit
   this file and say so in `PROGRESS.md`'s changelog, don't just diverge.
4. Keep `PROGRESS.md` and this file in the repo root so both tools see them
   without being told where to look.

---

## 1. What this actually is

You already have **Ignition** scoped: an Expo/React Native app for the
"I-know-what-to-do-but-can't-start" problem — forced 5-minute start timer,
streaks, freemium.

The "AAA" concept (this document's origin) is the same core problem with a
much more aggressive personality and a chat-bot delivery model instead of an
app-first model. Rather than building two separate products, **this spec
merges them**: Ignition is the app. The "Aggressive Accountability Agent"
personality, roast/praise logic, proof-of-work verification, and WhatsApp/
Telegram bridge become **Ignition's v2 feature set ("Hardcore Mode")**,
layered onto the MVP you already scoped.

Why merge instead of fork:
- Both solve the same problem for the same person (you).
- Splitting attention across two products is the exact "lazy/distracted"
  pattern this app exists to fix — don't let the build become the procrastination.
- The AAA's "Proof of Work" + roast personality is a genuinely good
  differentiator that the plain timer MVP lacks. It's worth keeping — just
  not worth blocking v1 launch on.

**If you disagree with this merge call and actually want AAA as a separate
app**, that's a legitimate choice — just say so explicitly and update Section
1 here, don't let it happen by drift.

---

## 2. Phased roadmap

### Phase 1 — Ignition MVP (the 8-week build you already scoped)
Ship this first. No bot, no roasting, no proof-of-work yet.

- Forced 5-minute start timer (can't skip, can't speed up)
- Streak mechanics
- Task list (simple, 3 tasks/day cap to force prioritization)
- Freemium gate (1 active habit free, paid tier unlocks more)
- Local notifications
- iOS + Android via single Expo/React Native codebase

### Phase 2 — Hardcore Mode (the AAA layer, from this document)
Bolt onto the working MVP once it's live and you're actually using it daily.

- Personality system: Roast vs Praise tone, set during onboarding
- Daily Standup: forced "top 3 tasks, no fluff" morning check-in
- Nightly Retrospective + Focus Score (0–100)
- Memory of excuses ("you said tired yesterday too")
- Level system (Sloth → Disciplined Monk) tied to consistency score

### Phase 3 — Proof of Work + Messaging Bridge
The highest-effort, highest-risk part. Do this last, and see Section 6 for
hard constraints on the "verification" mechanics.

- Photo/GPS submission for task completion
- Vision API check (e.g., "is this actually a work screen")
- WhatsApp/Telegram bridge so pings land outside the app
- Active Interception pings (random mid-day check-ins)

### Phase 4 — Monetization expansion (optional, evaluate after Phase 1 traction)
- Accountability Bet (stake money, lose a cut on failure)
- B2B "Scrum Master AI" angle for small teams/founders

---

## 3. Tech stack (locked in)

| Layer | Choice | Why |
|---|---|---|
| Mobile app | React Native + Expo (managed workflow) | One codebase → iOS + Android, matches what you already started |
| Navigation | Expo Router (file-based) | Less boilerplate, plays well with Expo |
| State | Zustand | Lighter than Redux, fine for this scope |
| Local persistence | `expo-sqlite` or `WatermelonDB` | Need offline-first task/streak data; decide in Phase 1 setup, see open questions |
| Backend (Phase 1) | None required — local-only is fine for MVP | Don't build a server before you have users |
| Backend (Phase 2+) | FastAPI (matches your existing stack/expertise) | Needed once there's a bot, AI personality calls, or cross-device sync |
| AI / NLP (Phase 2+) | GPT-4o or Claude API for excuse-detection + roast generation | Document originally specced GPT-4o; either works, your call |
| Vision (Phase 3) | Vision-capable LLM API for proof-of-work photo checks | Don't build a custom CV model — not worth it at this stage |
| Messaging bridge (Phase 3) | WhatsApp Business API or Telegram Bot API | Telegram is far easier to get approved and iterate on; recommend starting there even if WhatsApp is the eventual goal |
| Push notifications (Phase 1) | `expo-notifications` | Standard for Expo |

---

## 4. Project structure (target)

```
ignition/
├── PROJECT_SPEC.md          ← this file
├── PROGRESS.md              ← live status, update every session
├── app/                      ← Expo Router screens
│   ├── (onboarding)/
│   ├── (tabs)/
│   │   ├── today.tsx
│   │   ├── habits.tsx
│   │   └── stats.tsx
│   └── _layout.tsx
├── src/
│   ├── components/
│   ├── store/                ← Zustand stores
│   ├── db/                   ← local persistence layer
│   ├── lib/                  ← timer logic, streak calc, etc.
│   └── theme/                ← design tokens, see Section 5
├── server/                   ← Phase 2+ only, FastAPI backend
│   ├── main.py
│   ├── personality/           ← roast/praise prompt templates
│   └── bridge/                ← Telegram/WhatsApp webhook handlers
└── assets/
```

---

## 5. UI/UX direction

You asked for the UI to be genuinely good — not a default Expo template
look. Some concrete direction so Claude Code/Antigravity don't default to
generic Material/iOS boilerplate:

- **Tone**: the app's personality is "intense but not childish." Avoid
  cutesy gamification visuals (no cartoon mascots). Think more like a
  minimal fitness-tracker aesthetic — dark mode first, sharp typography,
  confident color blocks for streak states.
- **The 5-minute timer screen is the hero screen.** It should feel
  unskippable and a little uncomfortable to back out of — full-screen,
  large countdown, no easy exit button (require a long-press or confirm
  dialog to abandon).
- **Streak visualization**: avoid a generic calendar grid if possible; a
  flame/bar/momentum-style visual that decays visibly when you break streak
  hits harder than a checkbox grid.
- Use a consistent design token file (`src/theme/`) from day one — colors,
  spacing, type scale — so Phase 2's new screens (standup, retrospective,
  roast chat) don't visually drift from Phase 1.
- Dark mode is the primary mode, not an afterthought toggle.

I can generate actual component code, color tokens, and even a visual
mockup of the timer/streak screens directly — just say so and I'll build
those as artifacts or files.

---

## 6. Hard constraints / things to push back on

Flagging these now so they don't get built by default and cause problems
later:

1. **"Social media shame penalty" and "send money to a charity you hate"**
   (Part 1, point 4 of the original doc) — fun as a pitch line, but this is
   the kind of feature that's easy to regret once it actually executes
   against you (or a user) at 2am. Recommend cutting this entirely or making
   it strictly opt-in and reversible within a grace window. Don't auto-post
   to social accounts without a real-time confirm step every single time.
2. **GPS location tracking for "proof of work"** — significant privacy/
   battery/App-Store-review surface area for a v1. If you keep this, scope
   it as opt-in per-habit, not global, and budget extra time for iOS/Android
   permission flows and store review questions.
3. **The "roast" personality** is the actual product differentiator and
   fine to build — but keep an eye on your own use of it. If the app starts
   making you feel worse rather than more activated, that's signal to dial
   it back, not push through it. Build a quick "tone intensity" slider early
   so this is adjustable rather than baked in.
4. **Vision-based "are you actually working" photo verification** — doable,
   but false positives/negatives will be common (a Claude/GPT-4o vision call
   can't reliably tell "open VS Code" from "open VS Code, alt-tabbed to
   YouTube 2 seconds before the photo"). Set expectations with yourself that
   this is a soft signal, not a hard gate, or it'll erode trust in the app
   fast.

---

## 7. Open questions to resolve before Phase 1 coding starts

- [ ] Local DB choice: plain SQLite via `expo-sqlite`, or WatermelonDB for
      future sync? (Recommend plain SQLite for MVP — simpler, sync isn't
      needed until Phase 2 backend exists.)
- [ ] Auth: Phase 1 can probably skip accounts entirely (single local user).
      Confirm before building — adding auth later is fine, but don't build
      it speculatively now.
- [ ] App name: ship as "Ignition" or introduce the "AAA" branding at Phase
      2? Recommend keeping one brand name throughout — pick now.
- [ ] Telegram vs WhatsApp first for Phase 3 — recommend Telegram (see
      Section 3).

---

## 8. Next concrete step

Whichever tool (Claude Code or Antigravity) picks this up first should:
1. Confirm the open questions in Section 7 (or pick sane defaults and note
   the choice in `PROGRESS.md`).
2. Scaffold the Expo project per Section 4's structure.
3. Build the Phase 1 timer + streak core loop first — that's the whole
   product until it's proven you'll actually use it daily.
4. Update `PROGRESS.md` after every session, no exceptions.