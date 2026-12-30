# Discord Manager Web

Local web interface to analyze, export, back up and manage Discord data from several accounts configured on your machine.

> Sensitive project: run it only on a machine you trust. Never publish your `.env`, SQLite database, exports, logs, tokens or screenshots that are not anonymized.

## Preview

### Dashboard

![Dashboard](docs/screenshots/dashboard.png)

### Server analysis

![Server analysis](docs/screenshots/server-analysis.png)

### Direct messages

![Direct message conversation](docs/screenshots/dm-detail.png)

### Tools and logs

![Tools and monitoring](docs/screenshots/tools-overview.png)

### Account backup

![Account backup](docs/screenshots/account-backup.png)

The screenshots use made-up data.

## Features

- Local management of several Discord profiles.
- Server analysis in one click, listing the channels that contain messages from the account.
- Direct message analysis with the matching messages.
- Search, pagination and selection by channel or conversation.
- ZIP export of direct messages without deleting them.
- Optional ZIP export before deletion for servers and direct messages.
- Deletion progress with messages found, deleted and failed.
- OPSEC mode to hide names, IDs, avatars and sensitive fields.
- Home dashboard: upcoming bumps and backups on a 24-hour dial, active runs, logs, and messages found over 7 or 30 days.
- Dark interface with flat panels, round corners and a light violet accent.
- Auto Bump per account, server and channel.
- Account backup with friends, servers and available invites.
- Scheduled account backups.
- Mutual Guild Finder and Message Scraper with progress tracking.
- Selfbot suite organized in tabs: account, spy, messages, server backups and runs.
- Data management page to delete locally collected data.
- Chronological service log in a scrollable area.
- PM2 scripts to start, restart and stop the app and read its logs.

## Security

This app handles Discord tokens and can perform irreversible actions.

Keep out of Git:

- `.env`
- `discord_manager.db`
- `exports/`
- `logs/`
- `.venv/`
- real JSON/ZIP backup files
- screenshots with usernames, IDs, tokens, channels or servers that are not anonymized

The project's `.gitignore` already excludes sensitive runtime files. Tokens are stored in plain text in the local SQLite database, so never share the database.

## Requirements

- Python 3.10 or newer.
- Git to clone the project.
- Node.js and PM2 only if you want to run the app with PM2.

## Installation on Linux/macOS

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

## Installation on Windows PowerShell

From PowerShell, in the project folder:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

If PowerShell blocks the venv activation:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
.\.venv\Scripts\Activate.ps1
```

Edit `.env` if needed. The default values run the app locally on `127.0.0.1:5000`.

## Run locally on Linux/macOS

```bash
./run.sh
```

Then open:

```text
http://127.0.0.1:5000
```

## Run locally on Windows

```powershell
.\run.ps1
```

Without the script:

```powershell
.\.venv\Scripts\python.exe app.py
```

Then open:

```text
http://127.0.0.1:5000
```

## Run with PM2 on Linux/macOS

Start or update the process:

```bash
./pm2-start.sh
```

Restart:

```bash
./pm2-restart.sh
```

View the logs:

```bash
./pm2-logs.sh
```

Check the status:

```bash
pm2 status discord-manager-web
```

Stop:

```bash
./pm2-stop.sh
```

Delete the PM2 process:

```bash
./pm2-delete.sh
```

## Run with PM2 on Windows

Install PM2 if needed:

```powershell
npm install -g pm2
```

Start or update the process:

```powershell
.\pm2-start.ps1
```

Useful commands:

```powershell
pm2 status discord-manager-web
pm2 logs discord-manager-web
pm2 restart discord-manager-web --update-env
pm2 stop discord-manager-web
pm2 delete discord-manager-web
```

To start again after a Windows reboot, save the PM2 list:

```powershell
pm2 save
```

Then create a task in the Windows Task Scheduler that runs `pm2 resurrect` at logon.

## Configuration

Useful variables:

```bash
HOST=127.0.0.1
PORT=5000
FLASK_DEBUG=0
FLASK_SECRET_KEY=change-this-local-secret
DISCORD_API_BASE_URL=https://discord.com/api/v9
DISCORD_REQUEST_TIMEOUT=10
DISCORD_MAX_RETRIES=3
DISCORD_REQUEST_SPACING=0.25
DISCORD_SEARCH_MAX_PAGES=0
DISCORD_SEARCH_INDEX_RETRIES=3
CHANNEL_MESSAGE_PAGE_SIZE=20
TASK_MESSAGE_LOG_LIMIT=1000
DM_EXPORT_MAX_PAGES=0
DM_EXPORT_ASSET_TIMEOUT=20
DM_EXPORT_MAX_ASSET_BYTES=26214400
AUTOBUMPER_ENABLED=1
ACCOUNT_BACKUP_SCHEDULER_ENABLED=1
SELFBOT_TOOLS_WORKER_ENABLED=1
```

`ecosystem.config.cjs` contains the PM2 values. If you use `.env`, copy the important values into the PM2 config or export them before starting.

## Server workflow

1. Add a local profile.
2. Open `Servers`.
3. Choose the account, then click a server.
4. The analysis starts automatically.
5. Channels without messages from the account are hidden.
6. Open a channel's messages, search, then select the relevant channels.
7. Delete, with an optional ZIP export.

## Direct message workflow

1. Open `DM`.
2. Choose the account, then the conversation.
3. Check the matching messages.
4. Export the conversation as ZIP without deleting if needed.
5. Delete, with an optional ZIP export.

## Backups

The account backup collects the local information needed to restore a context:

- relationships available through the Discord endpoint;
- servers the account can access;
- permanent invites that exist or are created when permissions allow it;
- a result you can download as JSON or ZIP.

On the settings page you choose which accounts to back up and how often.

## Local data

Results of scans, backups, runs and scrapes are stored in `discord_manager.db`. The `Data management` page deletes this data locally without touching Discord messages.

## Rate limits

Discord calls go through a process-wide lock. The app:

- spaces requests with `DISCORD_REQUEST_SPACING`;
- reads `X-RateLimit-Remaining` and `X-RateLimit-Reset-After` when Discord returns them;
- respects `Retry-After` and `retry_after` on HTTP 429;
- limits scan loops through configuration;
- keeps collected results locally to avoid repeating the same requests.

This lowers the risk of rate limits but does not remove it. Discord also applies per-route, per-resource and global limits.

## Structure

```text
app.py                      Flask backend, Discord API, SQLite, workers
templates/                  Jinja templates
static/css/app.css          Interface structure
static/css/theme.css        Dark theme and home page
static/fonts/               Outfit and Syncopate (licenses included)
static/js/app.js            Interactions, OPSEC, polling
static/favicon.svg          Favicon
docs/screenshots/           Anonymized screenshots for the documentation
requirements.txt            Python dependencies
run.sh                      Local start
run.ps1                     Local start on Windows
ecosystem.config.cjs        PM2 configuration
pm2-*.sh                    PM2 scripts
pm2-start.ps1               PM2 script for Windows
```

## Known limits

- Tokens are stored in plain text in the local SQLite database.
- Some Discord endpoints used here are not officially documented.
- Search results depend on the Discord index and can be temporarily incomplete.
- A task interrupted by a PM2 restart does not resume at the exact message.
- The app is designed for local use, not for public hosting.
