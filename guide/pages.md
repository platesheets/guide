# Pages

Without files in `pages/`, the app draws every page itself. Write one only when the user wants a different look, or pictures of the exercises.

File names are `<page>.<date>.html`. A session page belongs to the plan with the same date. A plan with no page of its own gets the built-in look. `today` is the home page, `A` is session A, and `A-done` is the page after it.

## What the user sees

The user may send a screenshot or describe a part in their own words (“the big blue card”, “the circles on the right”).

**Home (`today`)**

| Part | What it looks like | Where it comes from |
|---|---|---|
| Next card | The large colored card at the top: date, big session letter, title, the PlateSheets mark, Open Session button | The next plan: `date`, `session`, `title` |
| Focus | One or two sentences on that card | `notes` in the plan |
| Up Next list | White list below: weekday and date on the left, session on the right | The other plans |

**Session**

| Part | What it looks like | Where it comes from |
|---|---|---|
| Page title | Session letter and title at the top, with a link back to Up Next | `session`, `title` |
| Today | White card above the exercises with a few lines for this workout | `notes` |
| Jump bar | Row of small rounded buttons that stays at the top | Exercise names |
| Warm-up list | One white card with several exercises, one round button each | Exercises whose sets are all `warmup` |
| Exercise card | One white card for each exercise | One entry in `exercises` |
| How-to | A round “?” on the card; tapping it opens short tips | `cues` |
| Target | Colored line under the name, such as “2 × 3–5 · 240 lb” | The working sets |
| Coach note | One or two lines of text under the target | `note` |
| Swap | A round button with two arrows, right of the exercise name | Another exercise with `alt_of` this one |
| Last time | One line above the tool row, such as “Last 235 × 5; 240 × 4 Dec 20”. Tapping it lists every time before | Built in, from `log/` and `history.json` |
| Tool row | Rest and Note side by side | `rest` |
| Edit sheet | Tap the weight. Weight, lb or kg, reps, set type, RPE, Add Set, Remove Set. Sets added or removed last for this workout only | Built in |
| Set row | One line for each set: number or W, weight in a box (tap to change it), buttons. The next set is tinted with a bar on the left | One entry in `sets` |
| Rep buttons | Numbered circles on the right. The user taps how many reps they did | `reps`, or `reps_min` to `reps_max` |
| Remove | Swipe a set to the left. For this workout only | Built in, on every `data-set` row |
| Discard Workout | Small text under Finish once a set is logged. It asks first, then deletes the log | Built in, after the last `app:finish` link |
| Stopwatch and empty circle | For timed sets: time it, or log it as planned | `sec` |

**A workout without sets** (cardio): a round Swap button right of the title if the plan has `options`, `notes` in a large colored box, `cues` as What to Expect, the steps and Send to Apple Watch if there is a `watch`, then a box to write in, two small buttons for photos, Save, and Mark as Done.

**After (`<session>-done`)**: a summary list of what was done.

First see what the request needs:

- **Different words or numbers:** change the plan. No page needed. But if `pages/` already has a page for that workout and date, the app shows that page, not your new plan: update the page too, or delete it and its `-done` page.
- **A different look or layout:** write a page (next section).
- **The app's own controls** can't be changed: the buttons at the bottom left (Notes or Workouts, Timer, Settings), the timer bars, the lock screen display, and sheets that slide up, such as Rest, Swap, RPE, Notes and Apple Watch. Say so.

**Going back:** if the user wants the standard look again, delete your files for that page in `pages/`. If only the last change was wrong, delete the newest one.

## Writing a page

A page is plain HTML and CSS for a phone held upright. `pages/style.css` has the default look; use it, change it or skip it. The app opens `today` first. On `today`, link every workout you list with `app:open`, and only list ones that have a plan.

**Not allowed:** scripts (`<script>`, `onclick`, `javascript:`), outside addresses, `<iframe>`. They won't run. Images go in `pages/img/`. Use fonts that come with iOS. Fold things with `<details>`; jump within a page with `#id`.

**Exercise pictures** are up to you and the user. The app has none of its own, and the pages it draws itself show none, so they need a page.

- Save each file in `pages/img/` and use it as `<img src="img/pull_up.gif" alt="">`. GIF (it plays), JPG, PNG, WebP and SVG work, under 8 MB each. A page can't show a picture from the web, and some tools can only save text files, not pictures.
- In `pages/style.css`, `<span class="ph">` around a picture makes a small one, and `<div class="how">` inside the How-to makes a row of larger ones. Both turn pictures gray.
- Places to look. None has every exercise, and each has its own terms:
  - [free-exercise-animations](https://github.com/RobinJue/free-exercise-animations): moving pictures with the working muscles marked. New, about 150 exercises so far. CC BY 4.0
  - [free-exercise-db](https://github.com/yuhonas/free-exercise-db): start and end photos of more than 800 exercises. It says not to assume the photos are public domain
  - [wger](https://wger.de): pictures for some of its exercises, each with its own license

Put `data-session="B"` on the `<html>` of a session page.

### Actions: links that start with `app:`

| Link | What the app does |
|---|---|
| `app:log?session=B&exercise=dl_bb&n=4&lb=240&reps=5&type=normal&rest=180` | Logs a set and starts the rest timer if there is a `rest`. Logging the same set again changes it |
| `app:edit?session=B&exercise=dl_bb&n=4&lb=240&reps=5&type=normal&name=Deadlift` | Opens the edit sheet for weight, reps and type. Before the set is logged, saving only changes the row |
| `app:unit?session=B&exercise=dl_bb` | Switches the exercise between lb and kg |
| `app:unlog?session=B&exercise=dl_bb&n=4` | Marks a logged set as not done. The app offers Undo |
| `app:addset?session=B&exercise=dl_bb` | Adds a set to the exercise. The app copies your last `data-set` row, so a page needs nothing else |
| `app:removeset?session=B&exercise=dl_bb&n=2` | Removes that set, or the last one without `n`. The app hides the row, renumbers the ones you see and offers Undo. Swiping does the same, so a page doesn't need this link |
| `app:stopwatch?session=B&exercise=hollow_rock&n=1&target=30&type=normal` | Stopwatch. It signals at `target` and keeps counting. Stopping it logs the real seconds. With `each_side` in the plan it times both sides |
| `app:timer?sec=180` | Counts down, logs nothing |
| `app:history?session=B&exercise=dl_bb&name=Deadlift` | Lists what the user did on this exercise before |
| `app:choose?session=B&slot=dl_bb` | Opens a sheet with the exercises this slot can use, taken from the plan's `alt_of`. Without `slot`, the `options` of a workout without sets. Once the user picks one, the app shows its built-in page instead of yours |
| `app:swap?session=B&slot=dl_bb&to=dl_smith` | Swaps the exercise in this slot (see `data-slot`) |
| `app:rest?session=B&exercise=dl_bb&sec=180&name=Deadlift` | Opens the rest sheet. `sec` is the planned rest; the user's change lasts this workout only |
| `app:rpe?session=B&exercise=dl_bb&n=4&name=Deadlift` | Rates a logged set, RPE 6–10 |
| `app:note?session=B&exercise=dl_bb&name=Deadlift` | Opens a note tagged with the exercise and time. Leave out `exercise` for the whole workout. Photos are added there too. With `photo=camera` or `photo=library` it skips the note and adds a photo right away |
| `app:answer?session=B&id=back&value=A little` | Saves the answer to the question on the last page |
| `app:finish?session=B&then=B-done` | Ends the workout and opens `then`. If the plan has no sets, it marks the workout done |
| `app:discard?session=B` | Asks, then deletes this workout's log. The app adds this link by itself |
| `app:open?page=E&date=2027-01-01` | Opens another page. `date` picks the plan of that day when a session has several; always add it on `today` |
| `app:review?session=B` | Opens the log of that workout: what was done, the heart rate chart and the raw file |
| `app:watch?session=Run` or `app:watch?session=A&exercise=bike` | Sends that workout, or that part of it. The first time, it also explains what to do on the watch |

- `n` is the set number for that exercise, from 1, warmups included.
- Write `&` as `&amp;` in HTML.
- For a rep range (3–5), give each number its own link.

### State: the app fills it in, your CSS decides how it looks

| Attribute | What the app does |
|---|---|
| `data-set="dl_bb.4"` | Adds the class `is-done` once the set is logged, and `is-next` on the set to do next |
| `data-value="dl_bb.4.text"` | Becomes what was done, such as “240 × 5”. Also `lb`, `reps`, `sec`, `did` (“× 5”), `tag` (W / F / D) and `rpe` (“@8”). `load` and `unit` (“240”, “lb”) follow the user’s changes before the set is done too; so does `count`, the reps of a fixed set |
| `data-unit="dl_bb"` | Becomes “lb” or “kg”. If it has elements inside, they stay and only `data-now` changes to `lb` or `kg`, so you can show both and mark the one in use |
| `data-actual="dl_bb"` | All working sets of the exercise, such as “240 × 5, 4”. Empty if skipped |
| `<textarea data-write>` | A box the user writes in, right on the page of a workout without sets. The app saves it as they type, as the note on the whole workout. An empty `<span data-photos>` shows the photos on that note. `<button type="button" data-save hidden>` next to it reads “Save” while the user writes and “Saved ✓” once it is stored |
| `data-last="dl_bb"` | What the user did last time, such as “235 × 5; 240 × 4 · Dec 20”. Hidden if there is none. Without it, the app adds its own line above `.tools` |
| `data-hide-if-empty` | Hides the element while its `data-actual` is empty |
| `data-slot="dl_bb" data-option="dl_smith"` | One block for each exercise in a slot. The app shows the chosen one (default: same name as the slot). Write `hidden` on the others |
| `data-sort="dl_bb"` | This block can be dragged. Keep all of them under one parent. While dragging, `<html>` has `is-sorting` and the block has `is-dragging` |
| `data-sort-fixed="s-barbell"` | Can't be dragged but keeps a place, such as a section title |
| `data-sort-nav` | The `#id` links inside follow the new order |
| `data-day="2026-12-29"` | Becomes “Today” or “Tomorrow” on those days. On any other day your own text stays, such as “Next · Tue 12-29” |
| `data-plan="R48.2026-12-31.title"` | Becomes the title (or `notes`) of the option the user picked for that workout. Until then your own text stays. Use it on `today` for a workout with `options` |
| `data-rest="dl_bb"` | Becomes the user's rest time, such as “1:30” or “Off” |
| `data-note="dl_bb"` | Becomes the user's note for this exercise; hidden if there is none. `data-note=""` shows the notes on the whole workout |
| `data-answer="back=A little"` | Adds `is-done` when chosen |
| `is-finished` | A class on `<html>` once a workout without sets is done |
| `data-timer` | Time left. `<html>` has `is-timing` while it runs |
