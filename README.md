# Slack-to-Calendar
Simple, python program that allows me to automatically add my work schedule provided to me using Slack as work events on my Google Calendar. This program allows automation of a simple task, saving about 10 minutes of tedious scheduling each week. Runs once a day through a macOS launchd agent so that no new work events are missed, and catches up on a missed run when the Mac wakes from sleep.

# Pipeline
```
launchd triggers main.py:
  → main.py waits for a network connection (retries if the Mac just woke)
  → slack_client.py checks channel for new schedule file
  → downloads file if new
  → parser.py runs table extraction on file, extracts user's shifts
  → calendar_client.py creates Google Calendar events
  → logs result to sync.log
```

# Tech Stack
| Component         | Decision                                      |
|-------------------|-----------------------------------------------|
| Language          | Python                                        |
| Slack integration | Slack Web API (polling)                       |
| Table extraction  | pdfplumber                                    |
| Calendar          | Google Calendar API                           |
| Scheduling        | launchd agent, runs once daily                |
| State tracking    | Simple file storing last processed message ID |
| Logging           | Simple log file                               |
| Hosting           | Local machine                                 |

* see [notes.md](notes.md) for full decision-making rationale
* see [PRIVACY.md](PRIVACY.md) for what data the program accesses and how it is used

# Program Setup

1. Clone the repository. Do not clone it into ~/Documents, ~/Desktop, or ~/Downloads: macOS blocks background agents from reading those folders, and the scheduled runs will fail with "Operation not permitted". A folder like ~/Developer works. Run the following command in your terminal in a new empty folder:
    git clone https://github.com/Lsimoni1/Slack-to-Calendar.git

2. Install project dependencies. Run the following command in a terminal in your newly populated folder:
    pip3 install -r requirements.txt

3. Create a new file in your folder called config.py. In this file paste the following text:
```
SLACK_BOT_TOKEN = "your-slack-bot-token here"
SLACK_CHANNEL_ID = "your-slack-channel-id here"
MY_NAME = "your-name here"
TIMEZONE = "your-timezone here"
```
For MY_NAME, set its value exactly as your name appears on the Bloom Coffee Schedule PDF files. For TIMEZONE, set its value as your current timezone, e.g. "America/Los_Angeles".

4. Create a Slack app and obtain a bot token. Go to api.slack.com/apps and create a new app, enabling the channels:read, channels:history, and files:read bot token scopes. Install the app into the Bloom Coffee workspace. Copy the bot User OAuth Token, and add it to config.py as the value for SLACK_BOT_TOKEN. Invite the bot to the #schedules channel in the Bloom Coffee Slack.

5. Create a Google Cloud project. Go to console.cloud.google.com and create a new project, enable the Google Calendar API for that project. Go to APIs & Services -> Credentials, and create an OAuth 2.0 Client ID (application type: Desktop app). Download the credentials, and save it as credentials.json in the project folder.

6. Publish the Google app to Production. In the Google Auth Platform (OAuth consent screen), fill in the Branding page, using a link to PRIVACY.md as the privacy policy, then go to Audience and click "Publish app". This step matters: while the app is in Testing mode, Google expires the login after 7 days and the program stops being able to create events. You do not need to submit the app for verification, since you are its only user. On your first login Google will warn that the app is unverified; click Advanced and continue.

7. In your terminal, ensure you are still in the project folder and run:
    python3 main.py
This initial run will be necessary to grant the program access to your Google Calendar to make new events. This will also save your credentials (token.json) so that the program can run automatically moving forward.

8. Set up the launchd agent so the program runs daily. Create a file at ~/Library/LaunchAgents/com.yourname.slack-to-calendar.plist with the following contents, replacing /path/to/slack-to-calendar with the actual path to the project folder:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.yourname.slack-to-calendar</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/path/to/slack-to-calendar/main.py</string>
    </array>
    <key>WorkingDirectory</key>
    <string>/path/to/slack-to-calendar</string>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>10</integer>
        <key>Minute</key>
        <integer>5</integer>
    </dict>
    <key>RunAtLoad</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/path/to/slack-to-calendar/launchd.log</string>
    <key>StandardErrorPath</key>
    <string>/path/to/slack-to-calendar/launchd.log</string>
</dict>
</plist>
```
What each part does:
* ProgramArguments: the Python interpreter and the script to run. Use the full path to the same python3 you installed the dependencies with (check with `which python3`).
* WorkingDirectory: the program reads and writes its files (config.py, token.json, sync.log, etc.) relative to this folder, so it must be the project folder.
* StartCalendarInterval: the daily run time, in 24-hour time. The example runs at 10:05 am. If the Mac is asleep at that time, the run happens as soon as it wakes.
* RunAtLoad: also runs the program whenever the agent is loaded, including at login.
* StandardOutPath / StandardErrorPath: where Python's own output and warnings go.

Check the file for mistakes, then load the agent:
```
plutil -lint ~/Library/LaunchAgents/com.yourname.slack-to-calendar.plist
launchctl load ~/Library/LaunchAgents/com.yourname.slack-to-calendar.plist
```
launchd does not notice edits to the plist on its own. After changing it, unload and load it again:
```
launchctl unload ~/Library/LaunchAgents/com.yourname.slack-to-calendar.plist
launchctl load ~/Library/LaunchAgents/com.yourname.slack-to-calendar.plist
```
Because of RunAtLoad, every load also starts a run right away.

# Checking That It Works
sync.log is the file to read. Every run starts with "Logging script started." and ends with "End of program run instance." A healthy run looks like one of these:
```
[INFO] Network connection established.
[INFO] No new schedules found.
```
```
[INFO] Network connection established.
[INFO] Schedule starting at December 21 processed successfully. 3 events created.
```
A "Network not connected" warning or two right after the Mac wakes is normal. Anything logged as ERROR needs a look. In particular, "Credentials need to be re-authenticated" means the Google login expired: delete token.json and run `python3 main.py` by hand to log in again.

To check the agent itself, run:
```
launchctl list | grep slack-to-calendar
```
The middle number is the exit code of the last run; 0 means it finished without crashing.

launchd.log only collects Python's warnings and print output. It has no timestamps, so use it for crash messages, not for seeing when runs happened.

# How It Tracks Schedules
latest_processed_file holds one line per schedule message: the Slack message timestamp and its status, PROCESSED or UNPROCESSED. New schedules are added as UNPROCESSED and switched to PROCESSED once their events are created, so a schedule that fails (for example, a network error mid-download) is retried on the next run. The file keeps the 5 most recent processed schedules.

To run a schedule again, change its line from PROCESSED to UNPROCESSED and run `python3 main.py`. Events that already exist are skipped (logged as "already exists. Skipping."), so re-running never creates duplicates.

# Known Limitations
* Only works with PDF schedules in the Bloom Coffee table format (a row of dates and a row per employee).
* Only runs while the Mac is on. Runs missed during sleep happen when it wakes; runs missed while it is shut down happen at the next login.
* Only looks at schedules posted in the last 90 days, and on the very first run picks up at most 10 of them.
* If the 1st of a month falls mid-week and is blank or OFF on the schedule, the shifts after it are dated in the old month instead of the new one (known bug, fix in progress).
* Runs on the macOS system Python 3.9, which is past end of life, so Google's libraries print warnings to launchd.log. These do not stop the program from working.

# File Structure
```
slack-to-calendar/
├── main.py                  # orchestrates everything
├── slack_client.py          # connects to Slack, finds and downloads schedule file
├── parser.py                # extract shifts from table information via pdfplumber
├── calendar_client.py       # creates Google Calendar events
├── requirements.txt
├── README.md
├── notes.md                 # design decisions and rationale
├── PRIVACY.md               # privacy policy (used for the Google app's Branding page)
│
│   created by you (gitignored):
├── config.py                # API keys, name, channel ID, etc.
├── credentials.json         # Google OAuth client credentials
│
│   created by the program (gitignored):
├── token.json               # saved Google login
├── latest_processed_file    # which schedules have been processed
├── current_schedule         # the most recently downloaded schedule PDF
├── sync.log                 # running log of every sync
└── launchd.log              # Python output and warnings from scheduled runs
```
