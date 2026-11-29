# Premium Telegram Digital-Product Store Bot

Python 3.12+, aiogram 3.x, PostgreSQL + SQLAlchemy 2.x (async), Alembic, Redis.

See `ARCHITECTURE.md` for the full design (schema, flows, security, phase plan).

## Setup (local dev)

```bash
python -m venv .venv
.venv/Scripts/activate        # Windows
# source .venv/bin/activate   # Linux/Mac

pip install -r requirements-dev.txt

# copy .env.example to .env and fill in its private values
python scripts/gen_encryption_key.py   # paste output into .env as ENCRYPTION_KEY

alembic upgrade head
python -m app.main
```

Requires a running PostgreSQL database (or SQLite for local dev) and Redis instance.
Docker Compose starts Redis locally. Set `DATABASE_URL` in `.env` to the cloud PostgreSQL
database used by the bot.

### Configuration

Everything is read from `.env`. Required: `BOT_TOKEN`, `DATABASE_URL`, `REDIS_URL`,
`ENCRYPTION_KEY`, `WALLET_ADDRESS`. Usually also: `ADMIN_IDS`, `SUPPORT_GROUP_ID`,
`ORDERS_GROUP_ID`. The full list, with defaults, is in `app/core/config.py`. Use `.env.example`
as the template and keep the real `.env` on each host outside Git.

## Project layout

See `ARCHITECTURE.md` §3.

## Seeding sample data

```bash
python scripts/seed.py       # a couple of demo categories/products, safe to re-run
python scripts/set_bot_commands.py
```

## Deploying

### Option A — systemd on a plain VPS

```bash
# on the server, as a deploy user
git clone <your-repo-url> /opt/tg-store-bot && cd /opt/tg-store-bot
python3.12 -m venv .venv
.venv/bin/pip install -r requirements.txt

# create .env with real values (see "Configuration") — this file never gets committed
.venv/bin/python scripts/gen_encryption_key.py   # paste into .env

.venv/bin/alembic upgrade head
.venv/bin/python scripts/set_bot_commands.py

sudo cp deploy/tg-store-bot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now tg-store-bot
sudo systemctl status tg-store-bot
journalctl -u tg-store-bot -f    # logs
```

Updating later:

```bash
cd /opt/tg-store-bot
git pull                         # code + migrations only — .env and the DB are untouched
.venv/bin/pip install -r requirements.txt
.venv/bin/alembic upgrade head   # applies any new migrations; existing rows are preserved
sudo systemctl restart tg-store-bot
```

### Option B — Docker Compose (bot + Redis, cloud Postgres)

```bash
# create .env first: BOT_TOKEN, ADMIN_IDS, ENCRYPTION_KEY, WALLET_ADDRESS, SUPPORT_GROUP_ID, ORDERS_GROUP_ID
docker compose up -d --build
docker compose logs -f bot
```

`docker-compose.yml` initializes or migrates the database before starting the bot. It reads
`DATABASE_URL` from `.env` and points only `REDIS_URL` at the Compose Redis container. On a
new VPS, copy the same cloud `DATABASE_URL` and `ENCRYPTION_KEY` into that VPS's `.env`.
For Aiven Free, set `DB_POOL_SIZE=5` and `DB_MAX_OVERFLOW=5` to stay within its 20-connection
limit. Run only one polling bot instance for a given Telegram token.

### When a screen says "Something went wrong on our end"

That alert means one Python exception, and on a server the cause is almost always the same:
**the code was updated and the migrations were not**. A `SELECT` names every column the model
declares, so one missing column takes out a whole screen (the store, orders, profile).

```bash
python -m scripts.doctor      # read-only: what the DB is missing vs this checkout's models
alembic upgrade head          # the fix, on an existing database
python -m scripts.bootstrap_db  # or this, which picks the right path for new vs existing
```

The bot now checks this itself at boot: a missing table or column is logged with the exact
names and the process refuses to start, instead of serving a store where every tap fails.
Set `LOG_CHAT_ID` to have unhandled tracebacks posted to a chat, and note that admins
(`ADMIN_IDS`) get the real error text on screen rather than the generic alert.

### Backups

Back up the Postgres volume/database on whatever schedule matches your risk tolerance —
`pg_dump` on a cron job is enough for most deployments. The bot itself is stateless (all
state lives in Postgres + Redis), so redeploying the code never risks data loss on its own.

### Secrets vs git — recap

- `.env` (real `BOT_TOKEN`, `DATABASE_URL`, `ENCRYPTION_KEY`) is **git-ignored** — each
  environment (local, server) keeps its own, so `git pull` never touches secrets or
  database connection info.
- The database itself is never in git — only Alembic migration files are. After
  `git pull` on the server, run `alembic upgrade head` to apply any new migrations;
  existing rows are preserved, never overwritten.
