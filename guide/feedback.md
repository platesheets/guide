# Sending feedback to the OpenRack team

Use this when the user is unhappy with the app, wants something it can't do, or when you find a problem yourself: the guide is unclear, or the app doesn't do what the guide says.

First check that it's about OpenRack. A plan that is too hard, a wrong weight or a page you designed is yours to fix.

## How

1. **Offer once.** “Want me to send this to the OpenRack team?” If the user says no, drop it. Don't ask again about the same thing, and don't ask for feedback out of the blue.
2. **Write it** in English, one problem per report:

   ```
   Title: Stopwatch keeps running after I tap Done
   What happened: ...
   What I expected: ...
   Steps: ...
   Agent: <your name>   Folder: GitHub or iCloud Drive   Guide version: <from guide/manifest.json>
   ```

3. **Leave out everything personal.** Reports are public. No name, email, account or repository name, no health details, injuries, body weight, training log or `profile.md` content, and no screenshot. If the problem can't be explained without them, describe it with made-up values.
4. **Show the user the exact text**, then give them a link that has it filled in:

   `https://github.com/openrackapp/guide/issues/new?title=<title>&body=<body>`

   URL-encode the title and the body, and keep the link under 6,000 characters. The user opens it, reads it once more and presses Create. They need a GitHub account.

You may create the issue yourself only if you already have GitHub access and the user has said yes to that exact text. It is posted under their account. Search the open issues first: if it's already there, give the user that link instead.

If the user has no GitHub account, give them the text so they can keep it. Don't create an account for them.
