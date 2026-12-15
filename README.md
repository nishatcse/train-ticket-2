# Train Ticket Watcher

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white)
![Playwright](https://img.shields.io/badge/Browser-Playwright-2EAD33?logo=playwright&logoColor=white)
![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)

A lightweight Bangladesh Railway ticket **availability watcher**. It polls the booking site's search
API for a configured train/class and sends a **Telegram** alert when seats appear. It is
**read-only** — it never reserves, holds or buys a ticket; you book by hand on the official site.

This is a single-machine, single-route sibling of the broader
[`train-watcher`](https://github.com/epsilonnotpstu/train-watcher) project, tuned to run comfortably
on a Raspberry Pi 3.

## Overview

- Checks availability through the search API — no browser is needed for the regular polling loop, so
  it is light enough for a Pi 3 (1 GB RAM).
- A browser (Chromium + Xvfb) only runs during **re-login**, for roughly 30 seconds, a few times a
  day when the session token expires.
- The default parser targets `TURNA (742)` / `S_CHAIR`, but the train, class, date and destinations
  are all configurable through `.env`.

## How it works

- Each cycle checks the configured destinations and waits between requests, staying well under the
  booking site's rate limit.
- A Telegram notification is sent when availability becomes positive, or when the seat count changes
  while still positive. Prior state is kept in `state/availability-state.json` so restarts don't
  re-fire alerts.
- The OAuth/session token expires about every 12 hours. The watcher renews it automatically shortly
  before expiry (opening headless Chromium via Xvfb on a Pi). If auto re-login fails, it sends a
  Telegram alert so you can re-login manually.

## Tech stack

- **Node.js** (CommonJS, 20+)
- **Playwright** to drive Chrome/Chromium for the login flow
- **dotenv** for configuration
- **Telegram Bot API** for alerts

## Getting started

### Prerequisites

- Node.js 20+
- A Chrome/Chromium binary (used only for login)
- A Telegram bot token and chat ID
- A Bangladesh Railway account

### Installation

```bash
git clone https://github.com/epsilonnotpstu/train-ticket-2.git
cd train-ticket-2
PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 npm install
cp .env.example .env     # then fill it in
```

### Configuration

Set values in `.env` (see [`.env.example`](.env.example)):

| Variable | Meaning |
|---|---|
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Where alerts are sent |
| `JOURNEY_DATE`, `FROM_CITY`, `TO_CITIES`, `TRAIN_NAME`, `SEAT_CLASS` | What to watch (names exactly as the site shows them, not URL-encoded) |
| `POLL_INTERVAL_SECONDS` | Seconds between cycles (default 25) |
| `REQUEST_SPACING_SECONDS` | Spacing between destination requests (default 8) |
| `BROWSER_EXECUTABLE_PATH` | Path to Chrome/Chromium (`/usr/bin/chromium-browser` on a Pi) |
| `RAILWAY_USERNAME` / `RAILWAY_PASSWORD` | Account used for automatic re-login |

`RAILWAY_SESSION_COOKIES=` is left blank and filled automatically by `npm run relogin`.

### Running

| Command | Purpose |
|---|---|
| `npm run relogin` | Log in once (opens Chrome, saves the session) |
| `npm run check-once` | Run a single availability check and exit |
| `npm run watch` | Keep checking in a loop |
| `npm run test-telegram` | Send a Telegram test message |

First-time flow:

```bash
npm install
npm run relogin        # log in to the railway site in the browser that opens
npm run watch          # start watching
```

## Raspberry Pi deployment

See **[README-pi.md](README-pi.md)** for a full Raspberry Pi 3 setup (Node install, Chromium + Xvfb,
systemd service, and headless auto re-login).

## Project structure

```
train-ticket-2/
├── src/
│   ├── index.js         watcher loop (entry point)
│   ├── checker.js       per-route availability check + notification
│   ├── api-client.js    search API calls
│   ├── session.js       session blob read/write, token expiry
│   ├── relogin.js       browser-based re-login
│   ├── telegram.js      Telegram Bot API
│   └── config.js        .env loading
├── deploy/train-watcher.service   systemd unit
├── .env.example
└── README-pi.md
```

## Notes

- The seat parser is written specifically for the configured train and class; watching a different
  train may require adjusting the parser.
- Intended for personal use with your own account. Keep request volume modest.

## License

Released under the ISC License (see `package.json`).

## Author

**Md. Afridi Alom Pranto** — Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
