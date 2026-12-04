# Metcon — Optional Workout Days: Spec

*Status: draft for later discussion. Nothing here is implemented, and the four hardcoded routines are explicitly out of scope for change.*

## Purpose

Give Metcon a lighter second track for the days between real workouts: an optional day built from a walk plus a small number of TRX exercises. It exists for active recovery and for days when a full routine isn't in the cards — it is a bonus, never an obligation.

## Concept

Optional days live **beside** the hardcoded routines, not inside them:

- `ROUTINES` is untouched. No existing workout, view, or calculation changes behavior.
- A new, separate structure defines optional days, with its own lightweight session flow.
- The two tracks meet only at the history store and the calendar, where optional days are stored and displayed with a distinct `kind: 'optional'` flag.

## Components of an optional day

### 1. The walk

- Logged by minutes (optionally distance). No sets, reps, or timer machinery.
- Contributes to the calorie side as light exercise burn.
- A simple target (e.g. 20–40 minutes) is a preference, not a pass/fail test.

### 2. The TRX circuit

- At session start, the user chooses **how many** exercises (3, 4, or 5) via a stepper.
- The app deals that many exercises from a curated TRX pool (`TRX_POOL`), drawn from the existing Parkinson's-friendly set: Low Row, Chest Press, Y-Fly, TRX Squat, Standing Rollout, High Row.
- One or two rounds; body angle is the difficulty dial (per the TRX program's strap rules).
- A shuffle button re-deals the whole set; individual exercises can be swapped.

## Behavior rules

- **No analytics contamination.** Optional-day records are excluded from trend badges, density index, and rolling averages. Those numbers stay comparable across the four real routines only.
- **Skippable by design.** No streaks, no "missed day" state, no nagging. Skipping an optional day is a non-event.
- **Light logging.** An optional day should be finishable in a couple of taps: walk minutes + which TRX moves were dealt. If logging feels like paperwork, the feature has failed.
- **Visible but distinct.** Optional days appear in History and on the Calendar with a tag or different color so they never masquerade as a full workout.

## Data model

- History records: existing unified store (`workout_history`), with `kind: 'optional'` and a payload of `{ walkMinutes, exercises: [...], rounds }`. Records without a `kind` are treated as `'routine'` — no migration needed for old data.
- Preferences: one new localStorage key (e.g. `optional_day_prefs`) holding default exercise count and walk target.
- Backup: optional-day records and prefs ride along in the existing export/import backup automatically, since export already serializes the full history store (prefs key must be added to the export list).

## Implementation sketch

- One new array (`TRX_POOL`), one new template type, one small session view — roughly 150 lines, no surgery on existing code.
- The TRX portion reuses the existing set-logging and rest-timer components; the walk is a single number field.
- All new localStorage reads go through the existing `safeParse()` guard, consistent with the December fixes.

---

# ⚠️ DESIGN DECISIONS — OPEN, NEED ROBERT'S CALL ⚠️

> **D1. How are TRX exercises chosen?**
> **(a)** Dealt randomly from the pool, with shuffle/swap — zero decisions, built-in variety. *(Current recommendation.)*
> **(b)** Picked by hand each time — full control, more friction.
> **(c)** Random deal, but the pool itself is user-editable in settings.

> **D2. Default exercise count** — 3, 4, or 5 moves as the stepper's starting value? (Changeable per session either way.)

> **D3. Walk target** — tracked by minutes only, or minutes + optional distance? And does the walk have a default target at all, or is it purely "log what you did"?

> **D4. Rounds** — is the TRX circuit fixed at 1 round, fixed at 2, or chosen at session start alongside the exercise count?

> **D5. Calendar/History display** — tag ("Optional") or a distinct color, or both?

> **D6. Calorie credit** — should the walk add exercise burn to the day's calorie math, or be recorded for history only?

> **D7. Entry point** — a fifth card on the Workouts view ("Optional Day"), or a separate button/section so the four routines stay visually untouched?
