# Multi-user Telegram Hosting Bot — v6.2 (Backblaze B2)

Python 3.10+ recommended.

## Setup
1. Install: `pip install -r bot/requirements.txt`
2. Copy `bot/.env.example` to `bot/.env` and fill Telegram bot settings and B2 bucket-scoped credentials.
3. Run from project root: `python bot/app.py`

## Admin quota commands
- `/limits`
- `/setlimit free upload_mb 25`
- `/setlimit premium upload_mb 2048`
- `/setlimit free files 5`
- `/setlimit premium files 100`
- `/setlimit free running 2`
- `/setlimit premium running 10`

See `B2_SETUP_TAMIL.md` for setup instructions and `TEST_REPORT.md` for test scope.

## Security model (v6.3)
- Default (`SANDBOX_MODE=off`): scripts run on the host with BOT_TOKEN and all B2_/AWS_ variables removed from their environment. This does NOT stop a script from reading `bot/.env` from disk; use only with trusted users, or set `SANDBOX_MODE=docker`.
- Optional hardened mode (`SANDBOX_MODE=docker`):
- Every hosted script runs in its own Docker container (`bot/sandbox.py`): only that user's folder is mounted, nothing from the host environment is passed, all capabilities dropped, read-only root fs, memory/CPU/PID limits by plan, unique uid per user.
- Host `.env`, `app.py`, database, B2 keys and other users' files are never visible to hosted code.
- Install Docker on the host and run the bot as a user allowed to use it. Do not mount the Docker socket anywhere.
- Hosted scripts have internet (needed for Telegram bots). Block container access to the host/cloud-metadata with firewall rules (e.g. `iptables -I DOCKER-USER -d 169.254.169.254 -j DROP`), or set `SANDBOX_NETWORK=none`.
- B2 objects: `users/<telegram_id>/files/<file_id>/<filename>`.
- Remote B2 is backup/restore, not complete local disk offloading.

## Render deployment files

This archive includes a `render.yaml` blueprint and `bot/.env.example`. Import the repository into Render and set secret environment variables in the dashboard. Do not upload `.env` or commit tokens/keys. **Render Free web services do not provide Docker for this bot's per-user Docker sandbox**, so script execution is not safe/functional there as configured; use a host that supports Docker isolation or disable script-execution features before deploying.
