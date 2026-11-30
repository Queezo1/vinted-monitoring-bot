# Vinted Monitoring Bot

A Discord bot that watches saved Vinted search filters and posts every new listing to its own Discord channel, with photos, price, size, condition and a link. Built for personal use with Python and Claude Code.

**In numbers:** 5 filters, 11,000+ listings posted, 154 automated tests.

## What it does

- **Filters from a link.** Paste a Vinted search URL into `/filter add`; the bot maps it to the catalogue API and gives the filter its own channel.
- **Only new listings.** Each listing is posted once: SQLite keeps the IDs already seen, so restarts and overlapping filters never cause duplicates. After the PC was off, missed listings are posted on start (up to 10 per filter).
- **Rich posts.** The listing goes out immediately; up to three photos, the description, the seller's country and rating are loaded afterwards and the message is updated in place.
- **Country filter.** Vinted's catalogue is international and its own country parameter has no effect, so the bot looks up each new seller once (cached for 30 days) and filters by country itself.
- **Managed from Discord.** Slash commands to add, pause, resume, re-time and remove filters; `/status` gives an overview of the bot, its filters, whether Vinted is reachable and the current load. Only the owner can use them.

## Responsible by design

Vinted is polled slowly and openly, by choice:

- an honest user agent that says what the bot is,
- one global rate limiter for all filters, at most 20 requests per minute by default (never faster than one every 2 s),
- automatic back-off on HTTP 429/403 (spacing × 1.5, up to 10 s), recovering after 30 quiet minutes,
- no proxies, no fingerprint spoofing, no circumvention of any protection.

## How it is built

```
src/vinted_bot/
  vinted/       HTTP client (httpx), session bootstrap, URL → API mapping, rate limiter, item page parser
  core/         pollers, dispatcher, dedupe, request budget per filter priority, seller lookup and cache, enrichment
  storage/      SQLite schema and repository (aiosqlite)
  discord_bot/  bot, slash commands, embeds, channel management, status
```

Everything runs in one asyncio event loop. The rate limiter is the single gate to Vinted: pollers, seller lookups and enrichment requests all queue behind it, and the request budget is shared out by filter priority, so important filters stay fast when many are active.

Before writing any code I researched the current state of the API: Vinted had moved its catalogue endpoint weeks earlier, which broke most bots on GitHub. A short live probe (a handful of requests) confirmed the new endpoint, the session handshake and which fields the search response still contains. The design follows from that, e.g. photos and seller details need extra requests, so they are loaded after the post instead of delaying it.

## Quality

- 154 tests with pytest, pytest-asyncio and respx (mocked HTTP): URL parsing, API client, dedupe, rate limiter, budget, poller, enrichment, embeds, commands, storage and migrations.
- Ruff for linting and formatting; `pip-audit` against known vulnerabilities in the pinned dependencies.
- Secrets only in `.env` (never committed); the bot never pings anyone, defuses links in seller texts and only accepts Vinted item links.

## Tech

Python 3.14 · asyncio · discord.py · httpx · aiosqlite / SQLite · pytest · Ruff

## Running it

Setup and operation are documented in German in [docs/SETUP.de.md](docs/SETUP.de.md) (Windows, autostart at login, Discord app setup). The research and design notes are in [PLAN.md](PLAN.md).

---

More about the project: [paulpignitter.com/work/vinted-monitor](https://paulpignitter.com/work/vinted-monitor)
