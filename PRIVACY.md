# Privacy Policy

_Last updated: December 7, 2026_

Slack-to-Calendar is a personal automation tool. It is run by one person, on their own computer, for their own use. It is not offered as a service to anyone else, and it has no server, website, or database.

## What data the app accesses

**Slack**
- The app uses a Slack bot token with the `channels:read`, `channels:history`, and `files:read` scopes. `channels:read` lets it see basic information about public channels, such as names and IDs. The app only reads messages and files from the one channel set in its configuration, which the bot is invited to.
- It reads that channel's message history to find messages with an attached file (the posted work schedule).
- It downloads the first file attached to each new schedule message.

**Google Calendar**
- The app requests the Google Calendar scope (`https://www.googleapis.com/auth/calendar`) on the owner's own Google account.
- It only **creates** events on the owner's primary calendar, one per scheduled work shift. It does not read, change, or delete existing events, and it does not access any other Google data.

## How the data is used

- The downloaded schedule PDF is parsed **locally** with the open-source `pdfplumber` library. Only two rows are used: the row of dates and the row matching the owner's name. Those become calendar events.
- Other people's names and shifts appear in the schedule file, but the app does not extract, store separately, or upload them.
- No data is sent to any third party. The only network connections the app makes are to the Slack API (to read the channel and download the file) and the Google Calendar API (to create events).
- No analytics, tracking, advertising, or AI/ML services are used.

## What is stored, and where

Everything is stored as local files on the owner's computer:

| File | Contents |
|---|---|
| `current_schedule` | The most recently downloaded schedule file. It is overwritten each run. |
| `latest_processed_file` | Slack message timestamps and whether each schedule has been processed. It has no schedule contents. |
| `sync.log` | Run times, status messages, and error details. |
| `token.json` | The Google OAuth token that lets the app add events to the owner's calendar. |
| `config.py`, `credentials.json` | The Slack bot token, channel ID, and Google OAuth client credentials. |

None of these files are committed to the public repository. They are excluded via `.gitignore`.

## Revoking access

- **Google:** remove the app at [myaccount.google.com/permissions](https://myaccount.google.com/permissions), then delete `token.json`.
- **Slack:** remove the bot from the channel, or uninstall the app from the workspace.
- Deleting the project folder removes all locally stored data.

## Contact

Questions about this policy can be raised by opening an issue on the [GitHub repository](https://github.com/Lsimoni1/Slack-to-Calendar).
