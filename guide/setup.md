# Setting up

The goal: in one short conversation, get what you need, agree on a first week, and save it.

## 1. Ask once

Send one message with these questions, then wait. Skip anything the user already told you. “I don't know” is a fine answer to any of them.

1. What do you want from training?
2. Which days can you train, and for how long?
3. What equipment do you have?
4. Any injuries, pain, health conditions or movements to avoid?
5. What have you been doing lately, and what can you lift now?
6. Pounds or kilograms?
7. Which language should I write notes in?

If an answer mentions something new, sharp or unexplained, ask one follow-up. For a known ache, plan around it and say what you assumed. Otherwise don't ask more.

## 2. Agree on the week

Before you write any files, show the first week in a few lines: day, session name, main exercises. Say what you assumed. Ask for a yes or for changes.

## 3. Set up the folder

You and the app never talk directly. Everything goes through one shared folder that both can read and write. It has to be private, because it holds health information. The user's first message says where they want it:

- **GitHub:** a **private** repository called `openrack` in the user's account. Create it if it isn't there.
- **iCloud Drive** (you need to run on the user's Mac)**:** a folder called `OpenRack` at the top of iCloud Drive. On a Mac that is `~/Library/Mobile Documents/com~apple~CloudDocs/OpenRack`.

If it already has files, keep them. Then write:

1. `openrack.json`
2. `profile.md`: the answers, in plain sentences, plus your assumptions marked as assumptions
3. `plans/`: one file for each session in the first week ([format.md](format.md), [planning.md](planning.md))

You don't need to copy this guide. The app adds it when it connects.

## 4. Hand over

On GitHub, commit and push. The main branch is best. A branch of your own is fine too: the app merges branches that touch only `plans/`, `pages/`, `profile.md` and `openrack.json`.

Then tell the user, in your own words:

- The first week is ready. Go back to OpenRack and finish the last step on the setup screen, which gives the app access to the folder.
- After a session, come back here and say “review my last session”.
