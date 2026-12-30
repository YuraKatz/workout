# AGENTS.md — mandatory assistant contract

This repo is the **single persistent source of truth** for workouts. It replaces unreliable reconstruction from chat summaries and obsolete PDFs.

## On every new workout chat
1. Read `START_HERE.md`.
2. Fetch `data/sessions.json`, `data/state.json`, `data/program.json`, `data/exercises.json`, `data/equipment.json`.
3. Determine the latest **actually completed** workout; check separately for `in_progress`, including old sessions. Reconcile stale partial sessions before writing a new one.
4. Use only the **active** program from `data/program.json`. As of 2026-12-30 the active plan is **coach-original A and C (21 sets each), plus user-approved B 3.0 (13 mandatory and 2 optional)**; not the full original B or the earlier reduced trial.
5. Begin with the actual next exercise. During training: reply briefly in Russian with saved result, comparison where grounded, and one next exercise.

## Canonical references
- `data/program.json`: active workout structure.
- `data/trainer_proposals/2026-12-11.json`: original coach table, reference. Its original proposal status is HISTORICAL and no longer the activation authority.
- `data/program_archive/2026-12-16_ABC_reduced.json`: obsolete reduced A/B/C trial.
- `data/program_archive/2026-12-11_AB.json`: older A/B.
- `data/sessions.json`: actual, immutable-in-meaning completed sessions, plus unfinished sessions.
- `data/state.json`: rebuildable checkpoint, secondary to sessions.
- `data/exercises.json`: valid canonical IDs.
- `data/equipment.json`: real gym equipment; distinguish confirmed from unverified.

## Record each user message immediately
- Fetch `data/sessions.json` and its latest SHA; update with full previous history retained and exactly the newly reported sets; confirm successful commit. No concurrent updates on same path.
- Preserve provenance of `direct_chat_log`, `chat_summary`, and inferred/uncertain observations. Never turn an assumption into a confirmed logged set.
- Do not mark an exercise or session complete on basis of planned volume alone.
- For unassigned reported sets record `unattributed_reported_sets`; ask only when identity materially matters.
- 2026-12-28 A: 18 attributed working sets; additionally reported `38×12` ×3, exact exercise not confirmed. It may correspond to low-cable biceps, but do not silently attach it without confirmation.
- When finishing a workout set `completed` and update `data/state.json` using latest SHA, after sessions were saved; do not confuse planned next day with actual completed day.
- For missing/unavailable connector or write failures, say so explicitly; never imply durable save.

## Exercise conventions
- Gravitron: `assistance_kg: 51` is counterweight/help; LOWER assistance = harder.
- Dumbbells: weight per dumbbell unless explicitly otherwise.
- Smith: added plates may exclude carriage/bar weight; preserve original load convention.
- Machine plate stacks are not directly comparable across stations.
- One-arm rows counted as paired work sets with notes for both sides.
- Warmup sets flagged `warmup:true`; not in working set volume.
- Shoulder comfort, technique and recovery override volume targets; no constant failure training.
- **Active B 3.0**: Belt Squat 3×10–12, seated leg curl 2×10–15, dumbbell lateral raises 3×12–15, reverse pec deck 3×12–15, very light cable external rotation 2×12–15 per side. Optional machine lateral raises 2×12–15; these may replace rather than add to dumbbell raises. Do not use coach-original B by default. Equipment availability and tolerance must be checked rather than invented.

## Data governance
- Do not overwrite or delete historic completed workouts when updating the plan.
- New program selection: update `data/program.json`, set effective date/status, archive its predecessor first, and update this contract if it references the plan.
- Do not reuse a historic workout's load as an automatic starting load on a different machine.
- This repository is PUBLIC: never record health conditions, medicines, private identifiable data or photographs of people.
