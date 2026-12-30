# Workout — persistent ChatGPT training journal

**Current active plan:** coach-original **A and C** (21 sets each), plus **adapted B 3.0** (13 mandatory sets, 2 optional). Monday/Wednesday/Friday is the intended schedule; actual rotation follows completed sessions.

## New chat? [START_HERE.md](START_HERE.md)
Prompt: **«Открой GitHub `YuraKatz/workout/START_HERE.md` и продолжи тренировку. Записывай подходы в GitHub».**

### Source of truth
| Path | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Assistant instructions and write protocol |
| [data/sessions.json](data/sessions.json) | **Actual sessions and reported sets; highest priority** |
| [data/state.json](data/state.json) | Last/active/next checkpoint (rebuildable) |
| [data/program.json](data/program.json) | **Active A/C coach-original + adapted B 3.0** |
| [data/trainer_proposals/2026-12-11.json](data/trainer_proposals/2026-12-11.json) | Trainer's original exercise list, preserved as evidence |
| [data/exercises.json](data/exercises.json) | Canonical exercise IDs |
| [data/equipment.json](data/equipment.json) | Confirmed/unverified gym equipment |
| [data/program_archive/](data/program_archive/) | Outdated versions; never automatically active |
| [data/legacy_attendance.json](data/legacy_attendance.json) | Earlier dates with no detailed set log |

### Continuity rules
Read real sessions **before** proposing a workout. If an earlier session is still marked `in_progress`, reconcile before creating a new one. Save after every reported set, not only at session end. On completion update the checkpoint. Do not invent unreported weights, reps, completion or exercise identification.

### Current data-quality issue
The 2026-12-28 workout A has 18 attributed working sets and three additional reported `38×12` sets, not explicitly linked to an exercise. This requires confirmation before finalizing.

### Privacy
**Public repository.** Store training facts only, no sensitive health information, personal photos or private identifiers.
