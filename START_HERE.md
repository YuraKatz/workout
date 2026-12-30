# START HERE — workout continuity

**Repository:** `YuraKatz/workout`. This is the persistent source of truth for ChatGPT training sessions, not an app.

## START A NEW CHAT
Say: **«Открой GitHub YuraKatz/workout/START_HERE.md. Продолжи по актуальной программе и записывай каждый подход в GitHub».**

## REQUIRED READ ORDER (do not rely on chat memory alone)
1. `AGENTS.md` — operational contract.
2. `data/sessions.json` — all actual sets and session statuses (authoritative for completed work).
3. `data/state.json` — checkpoint only; may be out of sync.
4. `data/program.json` — **active A/B/C: coach-original A and C (21 sets each), **adapted B 3.0** (13 mandatory + 2 optional), effective 2026-12-30.
5. `data/exercises.json`, `data/equipment.json` — canonical IDs and confirmed gym inventory.
6. `data/trainer_proposals/2026-12-11.json` — original trainer proposal, reference; do not confuse its old 'not activated' metadata with today's active status.
7. `data/program_archive/` — historical programs, NEVER automatically active.

## Session lifecycle
- Search for `in_progress` first. If one exists **from an earlier date**, reconcile whether it was completed before starting a new session. Do not assume a past date is today's workout.
- The 2026-12-28 A session has **18 attributed working sets plus 3 user-reported sets at 38 kg ×12 that were not explicitly attributed to an exercise**. Confirm their exercise identity, then complete A if appropriate.
- After an actual completed A, next is B, then C; follow actual sessions, not just calendar.
- Each user-reported set must be saved to GitHub immediately using fetch latest SHA → update, and success verified. Avoid invented sets or weights.
- After workout completion mark session `completed`, then update `data/state.json`.
- Never say a write succeeded without confirmation.

## Privacy
This repository is public. No diagnoses, medications, personal identifiers, private photos, or other sensitive data.
