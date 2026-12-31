# Setting up

1. **Find the shared folder before anything else.** Test what you can write to from where you run now; don't guess.
   - Dropbox, if you can add files to the user's Dropbox: `Apps/PlateSheets`. Don't create it: Dropbox makes it when the user connects the app. Dropbox can show `Apps` in the user's own language.
   - GitHub, if you can push to the user's private repositories: a private one called `platesheets`
   - iCloud Drive, if you run on the user's Mac: a folder called `PlateSheets` at the top level (`~/Library/Mobile Documents/com~apple~CloudDocs/PlateSheets`)
   - More than one works: Dropbox or GitHub, whichever the user has an account for. iCloud Drive can be slow to sync, and the app saves no health data there (heart rate, sleep, routes), because Apple doesn't allow it.
   - None works, but the user could connect Dropbox or GitHub to you: tell them how, then try again.
   - None works at all: stop. Say plainly that you can't be the coach from here and that it takes an agent that can write to one of those three. The app can't read any other place yet; if you can write somewhere else, follow [feedback.md](feedback.md).
2. **Ask in one message:** goal, days and time, equipment, injuries, recent training and what they can lift, lb or kg, language for notes, and whether they have an Apple Watch.
3. **Show the first week** in a few lines and get a yes.
4. **Write** `profile.md` and the first week in `plans/` ([format.md](format.md)).
   - Dropbox: first have the user choose Dropbox in PlateSheets and come back. Write when they say it's connected. If your tools can't replace a file, change a plan by adding a letter to its date; for `profile.md`, delete it and create it again.
   - GitHub: push to the main branch. If you can only push to your own branch, the app merges it.
   - Old training logs or long notes go in `coach/`. If they have lifts from another app, also write `history.json` ([format.md](format.md)). Keep `profile.md` short: what you need every time.
5. **Tell the user** which one to choose in PlateSheets (Dropbox, GitHub or iCloud Drive), and to come back after a session and say “review my last session”. Say plainly that you plan and adjust from here on, and that they should tell you, not the app, when something should change.
   - With an Apple Watch: in the app’s Settings, **Sync to Watch Automatically** puts the workouts you plan in the Workout app on the watch, and **Save Workout Data** brings the results back to you. Say what the watch will do for them: time each step and warn them when pace or heart rate is off.
