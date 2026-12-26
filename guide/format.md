# File formats

Keep files as plain `.json`, `.html` and `.md`. Don't turn them into documents of another kind.

File names are `<session>.<date>.json`, such as `plans/A.2026-01-05.json`. `<session>` uses only letters, digits, `-` and `_`; short names such as `A`, `B`, `C` work best.

Which file the app shows:

- You can write several dates ahead for one session, such as `A.2026-01-05` and `A.2026-01-12`. The app shows the earliest one the user hasn't done yet.
- To change a session that is already written, add a letter: `A.2026-01-05b.json` replaces `A.2026-01-05.json`.

## Plans

```json
{"format": 1, "session": "B", "date": "2026-12-29", "title": "Hinge Day", "notes": "One or two sentences on the point of this workout",
 "exercises": [
  {"id": "goblet_squat", "name": "Goblet Squat", "rest": 90, "note": "All sets at 10 reps: add 5 lb", "cues": ["Hold it at your chest", "Knees follow your toes"],
   "sets": [{"type": "warmup", "lb": 20, "reps": 8}, {"type": "normal", "lb": 35, "reps_min": 8, "reps_max": 10}]},
  {"id": "plank", "name": "Plank", "rest": 45, "bodyweight": true, "note": "Keep your lower back flat", "sets": [{"type": "normal", "sec": 30}]}]}
```

- Every plan needs `session`, `date`, `title` and `exercises`. Every exercise needs `id`, `name` and `sets`. The rest is optional.
- `id`: letters, digits and `_`. Use the same `id` for the same exercise every time, so logs line up.
- `type`: `warmup`, `normal`, `failure` or `dropset`.
- Weight is `lb` or `kg`. For dumbbells, give the weight of one. If you don't know the weight, leave it out and say in `note` how to choose. That goes for warmup sets too. For bodyweight exercises add `"bodyweight": true`.
- Reps: a fixed number is `reps`. A range is `reps_min` and `reps_max`, and the user taps the number they did (up to 6 choices). One-sided exercises count reps per side; say “each side” in `note`.
- Anything timed, cardio included, uses `sec` instead of reps. For one-sided holds, `sec` is per side.
- `rest` is seconds between sets. `0` means none.
- Exercises with only warmup sets go first. The app groups them.
- `alt_of`: the `id` of the exercise this one can replace. Put it right after that exercise. The user gets a Swap button. If nothing fits, don't add one. It is a full exercise with its own `sets`: `{"id": "leg_press", "name": "Leg Press", "alt_of": "goblet_squat", "sets": [...]}`.
- `"on": "watch"`: done on a watch. The app shows it without sets.
- `note` is 60 characters or fewer in Chinese, about 100 in English. Say only how much, how heavy, when to add weight, and one safety line. Reasons belong in the chat.

## Logs

`log/2026-12-29-B.json`, written by the app:

```json
{"format": 1, "session": "B", "plan": "2026-12-29", "start": "2026-12-29T07:10:00-07:00", "end": "2026-12-29T08:02:00-07:00",
 "sets": [{"exercise": "dl_bb", "n": 4, "type": "normal", "lb": 240, "reps": 5, "rpe": 8, "at": "2026-12-29T07:31:00-07:00"}],
 "answers": {"back": "A little"},
 "swaps": {"dl_bb": "dl_smith"}, "rests": {"ohp_db": 0}, "order": ["s-barbell", "ohp_db", "dl_bb"],
 "feedback": [{"at": "2026-12-29T07:33:00-07:00", "page": "B", "exercise": "dl_smith", "after": "dl_smith.4", "text": "Grip gave out first on set two"}]}
```

- A second workout of the same session on the same day is `2026-12-29-B.2.json`. Notes written outside a workout are in `2026-12-29-feedback.json`.
- `plan` is the date of the plan that was done. `page` is there only when you wrote the page yourself.
- `swaps`: slot → what was done instead; its sets are logged under the new `id`. `rests`: rest the user changed (`0` = off, often a superset). `order`: the order after dragging. All three last for that workout only.
- If the user keeps changing the same rest, swap or order, change the plan to match.
- `rpe` is there only when the user filled it in. Don't chase it. No `end` means they didn't tap Finish, not that they stopped early.
- In `feedback`, `exercise` is the exercise the note was written on. `after` is the last set logged before it.
