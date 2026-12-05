# GameTime Privacy Policy

Last updated: December 4, 2026

GameTime lets you post when you're playing a game and see when your friends are. This page explains what the app keeps, where it keeps it, and who can see it. It covers the iPhone app listed on the App Store as "GameTime: Game Session Planner" (called GameTime below).

## The short version

- There are no accounts, no ads, no analytics and no tracking.
- Your data lives in your own iCloud. I can't read it.
- Only friends you invite can see your sessions.
- The one thing I can read is a report you send about someone.
- I don't sell or share your personal information.
- You can erase everything from Settings > Delete my data.

## What is stored in your iCloud

GameTime uses CloudKit, Apple's iCloud storage for apps. Everything below is saved in your private iCloud database, under your Apple Account. I (the developer) have no access to it.

- Your profile: display name, emoji, color, and any ring or effect you picked. When you say you're free tonight, that and the note you chose are saved on your profile too.
- Sessions you host, who is on each one, and your copies of past sessions.
- Your all-time Hosted and Joined totals.
- Reactions and quick replies you leave on a session. They are picked from a fixed list, so you never type them.
- Settings that follow your account: Hide my stats, My games, new session defaults, the clock, and your notification switches.
- Your nicknames for friends, your muted and blocked lists, and your friend groups (each group's name and who is in it). These are never shared.

## What your friends can see

When you accept someone's invite link, or they accept yours, you each share a read-only copy of your sessions and profile with the other, and a place where friends can add themselves to a session. Friends can see:

- Your profile, including whether you're free tonight and your note, and your sessions.
- Reactions and quick replies on a session. They are saved with the session's signups, so the people on that session can see them.
- Who is on each session.
- Your Hosted and Joined totals, unless you turn on Hide my stats.

If you post a session to a friend group, only the friends in that group can see it. They can't see the group's name. People who aren't your friends can't see your sessions or profile. Anyone with your invite link can become your friend, so share it carefully. You can remove or block a friend from their profile at any time, and that ends their access.

When a friend's session changes, the app leaves a short notice (a title, a message and the session's ID) in the other person's iCloud so their device can show a notification. These notices are deleted after 24 hours.

A friend's app keeps its own copy of a session once it has ended. That copy can include the names of people who were on it, and it stays on their side. If you later remove or block that friend, your name is taken off their kept copies of sessions you shared.

## Reports

If you report a profile or session, the report is saved to a public CloudKit database that only I can read. A report contains:

- The reason you picked and the optional note you wrote.
- Your iCloud user ID and the reported person's iCloud user ID.
- The reported person's display name.
- For a session report: the session's ID and game title.
- The app version.

I use reports only to keep GameTime safe, which is my reason for keeping them. I can't remove anyone's content or account, because it lives in their own iCloud. What I can do is change the lists that names, games, reactions, quick replies and notes are picked from, so if something on them is being misused, I remove it. I can change the game list at any time. The other lists are built into the app, so changing them takes an app update.

I delete a report once I've dealt with it, and no later than 12 months after it was sent. Delete my data does not remove reports. To have a report removed sooner, email me at the address below.

## The game list (GitHub)

The games you pick from come from a file in this repository, `gametime.json`. The file also says whether GameTime is still running and the oldest app version allowed to run. Name words, avatar emoji, reactions, quick replies and "Free tonight" notes are built into the app. About every two days the app downloads the file from `raw.githubusercontent.com`, and you can also check for a new one in Settings. The request carries nothing about you or your account, but like any web request it reveals your IP address to GitHub. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) for how GitHub handles that. I don't see those requests.

## Recap cards

When a session you were on ends, you can share a recap card: a picture made on your device. It shows the game, the date and length, the names of the people who were on it, and, unless you turn on Hide my stats, how many times you've played that game and your Hosted and Joined totals. It uses each person's display name, never your nicknames for them.

The picture goes where you send it, using the iOS share sheet. I don't receive it, and once it's sent I can't take it back or control who sees it. Share it only with people you're comfortable showing those names to.

## What stays on your device

Calendar events, reminders, Live Activities and the widget are made on your device from your sessions. They aren't sent anywhere else. Calendar and notification access are optional, and you can turn them off in Settings or in your device's settings.

## Purchases

GameTime Pro and the Supporter Pack are coming in a later version of GameTime. When they arrive, Apple handles them. I never see your payment details.

## Delete my data

Settings > Delete my data erases your profile, sessions, friends and history from iCloud, and the settings and calendar events saved on your device. Upcoming sessions you host are cancelled, and your friends are told. Then the app starts you fresh with a new random profile. Your purchases aren't affected.

It can't remove:

- Your name on past sessions that friends kept their own copies of.
- Reports you sent or that were sent about you (email me to have one removed).

Deleting the app doesn't delete your iCloud data. Use Delete my data first.

## Where your data is stored

Your iCloud data is stored by Apple, and the game list by GitHub. Both may keep it on servers outside your country. See [Apple's privacy policy](https://www.apple.com/legal/privacy/) for how Apple protects iCloud data.

## Your rights

Depending on where you live, you may have the right to see the personal data I hold about you, correct it, have it deleted, or object to how I use it. The only personal data I hold is in reports, so email me and I'll tell you whether there's a report you sent or one about you, and delete it if you ask. I won't tell anyone who reported them. Everything else is in your own iCloud, where Delete my data erases it.

If you're in the EU or UK and unhappy with how I've handled your data, you can complain to your local data protection authority.

## Age

GameTime is for adults 18 and older. Where the law requires it, the app asks Apple for your age range and won't open for people under 18. Apple shares only the range, never your birthday, and it stays on your device. I never see it. If you believe someone under 18 has sent a report, email me and I'll delete it.

## Changes

If this policy changes, the date at the top changes with it, and the history is in this repository.

## Contact

Questions, or a request to remove a report: coledev67@gmail.com
