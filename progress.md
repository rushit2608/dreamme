# Ignition — Progress Tracker

**Rule for both agents (Claude Code + Antigravity): update this file at the
end of every work session. Don't let it go stale — it's the only thing that
tells the other tool where you left off.**

---

## Current status

🟡 **Pre-build.** Spec finalized (`PROJECT_SPEC.md`). No code scaffolded yet.

---

## Phase tracker

- [ ] **Phase 1 — Ignition MVP** (timer, streaks, freemium) — NOT STARTED
- [ ] **Phase 2 — Hardcore Mode** (personality, standup, retrospective) — NOT STARTED
- [ ] **Phase 3 — Proof of Work + messaging bridge** — NOT STARTED
- [ ] **Phase 4 — Monetization expansion** — NOT STARTED

---

## Open decisions still unresolved

(Copied from `PROJECT_SPEC.md` Section 7 — resolve and check off here, then
also update the spec file so they stay in sync.)

- [ ] Local DB: plain `expo-sqlite` vs WatermelonDB
- [ ] Auth in Phase 1: skip entirely vs build minimal local-user model
- [ ] Final app/brand name: "Ignition" vs "AAA" vs something else
- [ ] Telegram vs WhatsApp for the Phase 3 messaging bridge

---

## Session log

Add a new entry every time either agent works on this. Newest at top.

### 2026-06-26 — Spec created (Claude, chat)
- Reviewed the original "AAA" architecture doc.
- Decision: merge AAA into existing Ignition roadmap as "Hardcore Mode"
  (Phase 2) rather than building a separate app — see `PROJECT_SPEC.md`
  Section 1 for reasoning.
- Wrote full phased roadmap, tech stack, file structure, UI direction, and
  flagged 4 hard-constraint items in Section 6 that need a deliberate
  decision before building (social shame penalty, GPS tracking, roast
  intensity, vision-based proof reliability).
- No code written yet. Next session should start Phase 1 scaffolding once
  Section 7 open questions are resolved.

<!-- Next entry goes here -->