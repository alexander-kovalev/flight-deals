# ✈️ Flight Deal Finder

A webhook-based Telegram bot that monitors flight prices and pushes instant deal alerts when fares drop below your configurable thresholds. Powered by the [Aviasales/Travelpayouts API](https://www.travelpayouts.com/) and built on Python asyncio.

Provided by [Misha](https://aboutmisha.com/)

## Overview

Flight Deal Finder runs as a persistent async server that:

1. **Monitors flights hourly** — a background asyncio task fetches prices from Aviasales every hour for every approved user, across their configured search window (up to 90 days ahead).
2. **Filters by price vs. duration** — instead of a flat price cap, the bot uses a sliding threshold: short flights get a tight budget, longer ones get proportionally more (configurable via `base_price_eur`, `base_duration_minutes`, `price_increment_eur`, `increment_minutes`).
3. **Deduplicates alerts** — each deal is hashed and stored per user so you never receive the same alert twice.
4. **Supports one-way and round-trip** — leave `destination` empty for open-destination one-way deals, or set an IATA code to get outbound + return combinations under your combined price limit.
5. **Multi-user with admin approval** — new users go through a referral-question onboarding flow; the admin approves, rejects, or revokes access via Telegram commands.
6. **Webhook-based** — uses Telegram webhooks (via aiohttp) for instant command processing with no polling overhead.

### Architecture

```
Telegram ──webhook──▶ aiohttp HTTP server ──▶ process_single_update()
                                                    │
                                                    ├─ user commands (/origin, /destination, /days, …)
                                                    ├─ admin commands (/approve, /reject, /revoke, /users)
                                                    └─ onboarding flow (referral question → admin notification)

asyncio background loop (hourly)
    └─ for each approved user:
           fetch_flights() [Aviasales API, month-level batching]
           filter_deals()  [price-vs-duration threshold]
           send_tg()       [new deals only, deduplicated]
           save_state()    [JSON file persistence]
```

### State & Persistence

All user data (settings, sent-deal hashes, approval status) is stored in a JSON file at `/app/data/state.json`. The file is written after every hourly sweep, so the bot survives restarts without re-sending old deals or losing user configuration.


## Setup

### 1. Get Aviasales API token

1. Register at [Travelpayouts](https://www.travelpayouts.com/)
2. Join the Aviasales program
3. Go to **Profile → API token** and copy your token

### 2. Create a Telegram bot

1. Open [@BotFather](https://t.me/BotFather) in Telegram
2. Send `/newbot`, follow the prompts
3. Copy the **bot token** (e.g. `123456:ABC-DEF...`)
4. Start a chat with your new bot (send `/start`)
5. Get your **chat ID**: open `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in a browser after sending a message to the bot — look for `"chat":{"id":123456789}`

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure

Edit `config.json`:

```json
{
    "origin": "BUD",
    "days_ahead": 3,
    "base_price_eur": 20,
    "base_duration_minutes": 90,
    "price_increment_eur": 10,
    "increment_minutes": 30,
    "currency": "eur",
    "market": "hu",
    "limit": 100,
    "direct_only": false,
    "aviasales_token": "YOUR_TOKEN_HERE",
    "telegram_bot_token": "YOUR_BOT_TOKEN",
    "telegram_chat_id": "YOUR_CHAT_ID"
}
```

Or use environment variables (takes priority):

```bash
export AVIASALES_TOKEN=your_token
export TELEGRAM_BOT_TOKEN=your_bot_token
export TELEGRAM_CHAT_ID=your_chat_id
```

### 5. Run

```bash
python main.py
```

## Config parameters

| Parameter | Default | Description |
|---|---|---|
| `origin` | `BUD` | IATA code of departure airport |
| `days_ahead` | `3` | How many days ahead to search |
| `base_price_eur` | `20` | Max price for short flights (€) |
| `base_duration_minutes` | `90` | Duration threshold for base price (min) |
| `price_increment_eur` | `10` | Additional € per extra time block |
| `increment_minutes` | `30` | Size of extra time block (min) |
| `currency` | `eur` | Price currency |
| `market` | `hu` | Aviasales market (affects cached data) |
| `direct_only` | `false` | Only show non-stop flights |

## Price threshold logic

```
duration ≤ 1h30m  →  max €20
duration ≤ 2h00m  →  max €30
duration ≤ 2h30m  →  max €40
duration ≤ 3h00m  →  max €50
...
```

## GitHub Actions (run every hour for free)

Create `.github/workflows/check-flights.yml` in a repo:

```yaml
name: Check Flights
on:
  schedule:
    - cron: '0 * * * *'   # every hour
  workflow_dispatch:        # manual trigger

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install -r requirements.txt
      - run: python main.py
        env:
          AVIASALES_TOKEN: ${{ secrets.AVIASALES_TOKEN }}
          TELEGRAM_BOT_TOKEN: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          TELEGRAM_CHAT_ID: ${{ secrets.TELEGRAM_CHAT_ID }}
```

Then add your tokens as **Repository Secrets** in GitHub Settings → Secrets.
