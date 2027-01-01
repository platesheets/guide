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
- Weight is `lb` or `kg`. For a barbell, give the total with the bar; for dumbbells, the weight of one. If you don't know the weight, leave it out and say in `note` how to choose. That goes for warmup sets too. For bodyweight exercises add `"bodyweight": true`.
- Reps: a fixed number is `reps`. A range is `reps_min` and `reps_max`, and the user taps the number they did (up to 6 choices). One-sided exercises count reps per side; say “each side” in `note`.
- Anything timed, cardio included, uses `sec` instead of reps. For one-sided holds, `sec` is per side; add `"each_side": true` to the exercise and the stopwatch times both sides.
- `rest` is seconds after each set, warmups included. `0` means none. The user can skip it.
- `superset`: the same short name (such as `"s1"`) on the exercises done in turns. The app goes from one to the next without a rest, and rests after the last.
- Exercises with only warmup sets go first. The app groups them.
- `bar`: the weight of the bar, in the same unit as the sets, such as `45`. The app then shows which plates go on each side. Use `0` for plates with no bar weight to count, such as a leg press. Without it, the app assumes a 45 lb or 20 kg bar when the name says barbell, and shows nothing for a Smith machine. The user can change the bar in the app.
- `alt_of`: the `id` of the exercise this one can replace. Put it right after that exercise. The user gets a Swap button. If nothing fits, don't add one. It is a full exercise with its own `sets`: `{"id": "leg_press", "name": "Leg Press", "alt_of": "goblet_squat", "sets": [...]}`.
- `"on": "watch"`: done on a watch. The app shows it without sets. Add `watch` (below) to send it to Apple Watch.
- `note` is 60 characters or fewer in Chinese, about 100 in English.

## Cardio and other workouts without sets

Set `exercises` to `[]`. The user sees `notes` in large text, then `cues` under “What to Expect”, a box for a note, photo buttons, and Mark as Done.

```json
{"format": 1, "session": "Z2", "date": "2026-12-30", "title": "Easy Cardio", "notes": "40 min, heart rate 137–150. Exercise bike, level 10. Elliptical if it’s taken.",
 "cues": ["Start easy: heart rate takes 5–10 minutes to climb into the range", "You can still speak in full sentences", "If it drifts above 150 near the end, lower the resistance and keep moving", "On your watch, start Indoor Cycle yourself"], "exercises": []}
```

- `notes`: the target in one or two short sentences, such as time and heart rate.
- `cues`: 3 to 5 lines on setting up the machine, how it should feel and what to do when it doesn't.
- Name the machine and how to set it up (level, seat, speed).
- `options`: other ways to do this workout, such as another machine or another set of intervals. The user gets a Swap button next to the title and picks one without asking you. The page and the workout on the watch both change, for that day only.

```json
"note": "Outdoors",
"options": [
 {"id": "treadmill", "title": "4×8 Treadmill", "note": "Raining or icy", "notes": "6.8 mph, incline 1%", "watch": {"activity": "run", "indoor": true, "steps": [ … ]}},
 {"id": "elliptical", "title": "4×4 Elliptical", "note": "Easy on the knees", "notes": "Push and pull the handles", "watch": {"activity": "elliptical", "steps": [ … ]}}]
```

- Each option is a full workout of its own: `id` and `title`, then `notes`, `cues` and `watch` as needed. Nothing is copied from the plan, so an option without `watch` has no steps. `note` is a few words on when to pick it; `note` on the plan does the same for the original.
- `options` work only in a workout without sets. For one exercise in a gym session, use `alt_of`. An app that hasn't been updated shows the original only.

## Apple Watch workouts

For a run, ride or row where the watch should time each part, such as intervals. `notes` and `cues` work as above. The user taps Send to Apple Watch and starts it from the Workout app on the watch. Without `watch` there is no such button. The watch counts down each step, taps them at every change and warns them when they leave the target.

```json
{"format": 1, "session": "Run", "date": "2026-12-28", "title": "4×4", "notes": "Hard but even. Slow down if the last one falls apart",
 "watch": {"activity": "run", "indoor": false, "steps": [
  {"kind": "warmup", "sec": 600},
  {"times": 4, "steps": [{"kind": "work", "name": "Hard", "sec": 240, "pace_min": 330, "pace_max": 340}, {"kind": "recovery", "sec": 180, "hr_min": 110, "hr_max": 150}]},
  {"kind": "cooldown", "sec": 300}]}}
```

- Strength sessions need no `watch`. If the user turned on Sync to Watch Automatically, they appear on the watch by themselves, without steps, to record heart rate and calories.
- `watch` on the plan is a whole workout, and `exercises` can be left out. `watch` on an exercise with `"on": "watch"` is one part of a gym session, such as a finisher.
- `activity`: `run`, `walk`, `cycle`, `row`, `elliptical` or `stairs`. `indoor` is for treadmills and gym bikes.
- Each step has `sec` or `m` (meters). With neither, the user ends it on the watch. `times` repeats the steps inside it.
- A step can have one alert: heart rate (`hr_min`, `hr_max`) or pace in seconds per km (`pace_min` is the faster one). Leave pace out on a treadmill.
- Give most steps a target: pace or heart rate on the hard ones, and heart rate on the recoveries (such as 110–150), so the user hears when they are back down and ready to go again.

## Logs

`log/2026-12-29-B.json`, written by the app:

```json
{"format": 1, "session": "B", "plan": "2026-12-29", "start": "2026-12-29T07:10:00-07:00", "end": "2026-12-29T08:02:00-07:00",
 "sets": [{"exercise": "dl_bb", "n": 4, "type": "normal", "lb": 240, "reps": 5, "rpe": 8, "at": "2026-12-29T07:31:00-07:00"}],
 "answers": {"back": "A little"},
 "swaps": {"dl_bb": "dl_smith"}, "rests": {"ohp_db": 0}, "counts": {"ohp_db": 4}, "removed": ["dl_bb.2"], "order": ["s-barbell", "ohp_db", "dl_bb"],
 "feedback": [{"at": "2026-12-29T07:33:00-07:00", "page": "B", "exercise": "dl_smith", "after": "dl_smith.4", "text": "Grip gave out first on set two", "photos": ["photos/2026-12-29-073310.jpg"]}]}
```

- A second workout of the same session on the same day is `2026-12-29-B.2.json`. Notes written outside a workout are in `2026-12-29-feedback.json`.
- One logged set is enough for a session to count as done, with or without `end`. A workout without sets has `"done": true` once the user marks it; `start` and `end` are then only when they tapped, not how long it took. `plan` is the date of the plan that was done, without the extra letter. `page` is there only when you wrote the page yourself.
- `option`: the `id` from `options` the user switched to in a workout without sets. Not there means the original, or that they did something else without telling the app: `activity` in `watch` shows what it was.
- `swaps`: slot → what was done instead; its sets are logged under the new `id`. `rests`: rest the user changed (`0` = off, often a superset). `order`: the order after dragging. `counts`: how many sets the exercise had after the user added some, warmups included. `removed`: sets the user took out; the others keep their `n`. All five last for that workout only.
- The user can delete a workout. Its file is then gone; don't write it again, and plan as if it never happened.
- The user can switch an exercise between lb and kg, so a log can be in the other unit. Write the next plan in the unit they logged.
- Timed sets have `sec` instead of `reps`; `sec2` is the second side. `rpe` and `end` are there only if the user filled them in or tapped Finish.
- In `feedback`, `exercise` is the exercise the note was written on. `after` is the last set logged before it. `photos` are files in `log/`, so the one above is `log/photos/2026-12-29-073310.jpg`. The app makes them small. Read only, like the rest of `log/`.
- `watch`: workouts read from Apple Health, if the user turned on Save Workout Data. In a strength session, an entry with `"activity": "strength"` has the heart rate and calories of the whole session. No entry means the user didn't record it on a watch.

```json
"watch": [{"id": "…", "activity": "run", "indoor": false, "start": "2026-12-28T07:02:10-07:00", "end": "2026-12-28T07:46:00-07:00",
  "sec": 2580, "m": 7420, "kcal": 560, "hr": 158, "hr_max": 181, "matched": "plan", "source": "Apple Watch",
  "splits": [{"name": "Hard 1", "sec": 240, "m": 720, "hr": 163, "hr_max": 172}],
  "series": {"every": 10, "hr": [98,104,null,111], "m": [25,28,28,29]}}]
```

  - `sec` leaves out pauses, `m` is meters. Indoor distance is the watch’s estimate. `splits` are the steps as they ran on the watch, so a step that was skipped or cut short shows its real length; `planned` is then the seconds in the plan. If the watch kept no steps, the app cuts `splits` by the times in the plan, or uses the laps on the watch. A split without a `name` could not be matched to the plan.
  - `series` runs from start to end, pauses included, with one value every `every` seconds: average heart rate, and meters covered in those seconds if there is a distance. `null` means no reading. Use it for time in a zone, drift, or the last minute of an interval.
  - Outdoors, if the user turned on Save Routes: `gps` is the distance measured along the route, for the workout and for each split. **Use it for pace instead of `m`**, which is the watch's own estimate and can be a few percent off. `km` has one entry per kilometer along the route, `up` is meters climbed, `top` in a split is the fastest speed in meters per second.
  - `watts` in a split of a run is the average running power, from the watch.
  - `route` is a file in `log/`, such as `log/routes/2026-12-28-070210.json`: `t` (seconds from the start), `lat`, `lon` and `alt`, about one point a second. It is long, so read it with a script and only when you need it. It can show where the user lives. Never copy it anywhere.
  - `exercise` says which part of the session it was. `matched` says how the app found the session: `plan` (started from the workout on the watch), `time` (it overlapped the session) or `date` (the only one planned that day, maybe on another machine, so check it).
  - A workout that fits no plan gets its own file, such as `2026-12-28-watch-0702.json`.

## Sleep

If the user turned on Save Sleep Data, `log/sleep/2026-12-29.json` has the sleep that ended on that day, from Apple Health:

```json
{"format": 1, "date": "2026-12-29", "first_steps": "2026-12-29T07:12:00-08:00",
 "sleep": [{"start": "2026-12-28T23:40:00-08:00", "end": "2026-12-29T06:30:00-08:00", "min": 390, "source": "Apple Watch"}]}
```

- `sleep`: one entry for each stretch of sleep, naps too. Being awake for less than an hour doesn't split it. `min` is minutes asleep, without the time awake.
- `first_steps`: the first time the user walked after the night’s last stretch, naps not counted. Watches often stop recording sleep too early, so the real wake-up time is between that `end` and `first_steps`.
- The file can still change for three days. No file means nothing was recorded, not that the user didn't sleep.

## `history.json`: lifts from before PlateSheets

The app shows what the user did last time on each exercise card, and every time before that when they tap it. It finds this in `log/` by exercise `id`, so **keep the same `id` for the same exercise in every plan**. If the user has a log from another app, put it here once:

```json
{"format": 1, "exercises": {"dl_bb": [{"date": "2026-10-19", "sets": [{"lb": 225, "reps": 5}, {"lb": 235, "reps": 3, "rpe": 8.5}]}]}}
```

- The keys are the `id`s in your plans. `sets` take `lb` or `kg`, `reps` or `sec`, and `rpe` and `type` if known. Warmups are not shown.
- Leave out days that are already in `log/`. Don't guess missing numbers.
