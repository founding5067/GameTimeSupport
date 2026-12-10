# GameTimeSupport

## Git

**Never commit or push without the user's explicit approval.** Approval for one commit or push doesn't carry over to the next.

Don't add a `Co-Authored-By` line to commit messages, and don't add a "Generated with Claude Code" line (or any other AI attribution) to commits, pull requests or comments.

## What this is

The public support repo for the GameTime app. There is no code here. It holds:

- `gametime.json`, the data file the app checks every 2 days for its game list and its `isAppActive` and `minimumVersion` switches. The other pick lists are built into the app. The app reads it from `raw.githubusercontent.com/founding5067/GameTimeSupport/main/gametime.json`, so only what's on `main` reaches users.
- `PRIVACY.md` and `TERMS.md`, the Privacy Policy and Terms of Use, linked from the app's Settings. The app links to the `main` branch.
- `README.md`, the field reference for `gametime.json`.
- `.github/`, with `CODEOWNERS` and the issue forms for requesting new games and other data changes.

## Editing `gametime.json`

The rules are in `README.md` under "Editing the data". The short version:

- Keep `games` alphabetical with no duplicates.
- Keep entries family-friendly.
- Raise `minimumVersion` only once the build it names is live on the App Store. `"isAppActive": false` shuts the app down after the age check. A file the app can't fetch or read keeps its last answer, but still never push a `gametime.json` that doesn't parse. Bump `version` whenever the data changes.
- Check it still parses: `python3 -m json.tool gametime.json > /dev/null`
- Update the entry counts in the `README.md` table when they change.

## Policy documents

- Write `PRIVACY.md` and `TERMS.md` in plain first person, in short sections, and change "Last updated" when they change.
- Don't promise what the developer can't do. People's content lives in their own iCloud, so the developer can't remove it or ban anyone. The only things readable are `Report` records in the public CloudKit database.
- Keep the two documents consistent with each other and with how the app behaves.

## Other

- Game titles are only a plain list of names. Keep the disclaimer in `README.md`.
- `.github/CODEOWNERS` makes `@founding5067` the owner of every file.
