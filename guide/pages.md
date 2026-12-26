# Pages and part names

Most users never need this. Without any files in `pages/`, the app draws every page itself. Write a page only when the user wants a different look, and say so in the chat when you change one.

File names are `<page>.<date>.html`. `today` is the home page, `A` is session A, and `A-done` is the page after it.

## Part names

The user can turn on Show Part Names in the app, see what each part is called, and tell you “change the Exercise Card to …”. In your own pages, mark parts with `data-name="Exercise Card"`. Keep these names, and name any new part you add.

| Page | Names |
|---|---|
| Home (`today`) | Next Card, Focus, Up Next List |
| Session | Page Title, Jump Bar, Section Title, Warm-up List, Exercise Card, How-To, Target, Coach Note, Tool Row (Rest / Swap / Note), Set Row, Rep Buttons |
| After (`<session>-done`) | Summary List, One Question |

To change a part's look, write a page (next section). Focus, Target, Coach Note and How-To take their text from the plan. The Notes and Settings buttons, the rest timer and pop-up sheets belong to the app and can't be changed.

## Writing a page

A page is plain HTML and CSS for a phone held upright. `pages/style.css` has the default look; use it, change it or skip it. The app opens `today` first.

**Not allowed:** scripts (`<script>`, `onclick`, `javascript:`), outside addresses, `<iframe>`. They won't run. Images go in `pages/img/`. Use fonts that come with iOS. Fold things with `<details>`; jump within a page with `#id`.

Put `data-session="B"` on the `<html>` of a session page.

### Actions: links that start with `app:`

| Link | What the app does |
|---|---|
| `app:log?session=B&exercise=dl_bb&n=4&lb=240&reps=5&type=normal&rest=180` | Logs a set and starts the rest timer if there is a `rest`. Logging the same set again changes it |
| `app:edit?session=B&exercise=dl_bb&n=4&lb=240&reps=5&type=normal&name=Deadlift` | Opens the edit sheet for weight, reps and type, or to delete the set |
| `app:unlog?session=B&exercise=dl_bb&n=4` | Marks a logged set as not done. The app offers Undo |
| `app:stopwatch?session=B&exercise=hollow_rock&n=1&target=30&type=normal` | Stopwatch. It signals at `target` and keeps counting. Stopping it logs the real seconds |
| `app:timer?sec=180` | Counts down, logs nothing |
| `app:choose?session=B&slot=dl_bb` | Opens a sheet with the exercises this slot can use, taken from the plan's `alt_of` |
| `app:swap?session=B&slot=dl_bb&to=dl_smith` | Swaps the exercise in this slot (see `data-slot`) |
| `app:rest?session=B&exercise=dl_bb&sec=180&name=Deadlift` | Opens the rest sheet. `sec` is the planned rest; the user's change lasts this workout only |
| `app:rpe?session=B&exercise=dl_bb&n=4&name=Deadlift` | Rates a logged set, RPE 6–10 |
| `app:note?session=B&exercise=dl_bb&name=Deadlift` | Opens a note tagged with the exercise and time |
| `app:answer?session=B&id=back&value=A little` | Saves the answer to the question on the last page |
| `app:finish?session=B&then=B-done` | Ends the workout and opens `then` |
| `app:open?page=E` | Opens another page |

- `n` is the set number for that exercise, from 1, warmups included.
- Write `&` as `&amp;` in HTML.
- For a rep range (3–5), give each number its own link.

### State: the app fills it in, your CSS decides how it looks

| Attribute | What the app does |
|---|---|
| `data-set="dl_bb.4"` | Adds the class `is-done` once the set is logged |
| `data-value="dl_bb.4.text"` | Becomes what was done, such as “240 × 5”. Also `lb`, `reps`, `sec`, `tag` (W / F / D) and `rpe` (“@8”) |
| `data-actual="dl_bb"` | All working sets of the exercise, such as “240 × 5, 4”. Empty if skipped |
| `data-hide-if-empty` | Hides the element while its `data-actual` is empty |
| `data-slot="dl_bb" data-option="dl_smith"` | One block for each exercise in a slot. The app shows the chosen one (default: same name as the slot). Write `hidden` on the others |
| `data-sort="dl_bb"` | This block can be dragged. Keep all of them under one parent. While dragging, `<html>` has `is-sorting` and the block has `is-dragging` |
| `data-sort-fixed="s-barbell"` | Can't be dragged but keeps a place, such as a section title |
| `data-sort-nav` | The `#id` links inside follow the new order |
| `data-rest="dl_bb"` | Becomes the user's rest time, such as “1:30” or “Off” |
| `data-note="dl_bb"` | Becomes the user's note for this exercise; hidden if there is none |
| `data-answer="back=A little"` | Adds `is-done` when chosen |
| `data-timer` | Time left. `<html>` has `is-timing` while it runs |
