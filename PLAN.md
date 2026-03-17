# Board Game Sale Tracker - Architecture Plan

## Overview

A Cloudflare Workers service (TypeScript) that periodically scrapes board game sale listings from multiple sources, matches them against a personal watchlist, and sends Telegram notifications when matches are found.

## Tech Stack

- **Runtime**: Cloudflare Workers (free tier)
- **Language**: TypeScript
- **Database**: Cloudflare D1 (SQLite)
- **Scheduling**: Cloudflare Cron Triggers (every 15 minutes)
- **Notifications**: Telegram Bot API
- **Build**: Wrangler CLI

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Cloudflare Worker                      │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                   │
│  │ Telegram Bot │    │ Cron Trigger │                   │
│  │  Webhook     │    │ (every 15m)  │                   │
│  └──────┬───────┘    └──────┬───────┘                   │
│         │                   │                           │
│         ▼                   ▼                           │
│  ┌──────────────┐    ┌──────────────┐                   │
│  │  Command     │    │   Scraper    │                   │
│  │  Handler     │    │  Orchestrator│                   │
│  │              │    │              │                   │
│  │ /add         │    │ ┌──────────┐ │                   │
│  │ /remove      │    │ │   BGG    │ │                   │
│  │ /list        │    │ │ Scraper  │ │                   │
│  │ /help        │    │ ├──────────┤ │                   │
│  └──────┬───────┘    │ │ Source N │ │                   │
│         │            │ │ Scraper  │ │                   │
│         │            │ └──────────┘ │                   │
│         │            └──────┬───────┘                   │
│         │                   │                           │
│         ▼                   ▼                           │
│  ┌──────────────────────────────────┐                   │
│  │           Cloudflare D1          │                   │
│  │                                  │                   │
│  │  games (watchlist)               │                   │
│  │  seen_listings (deduplication)   │                   │
│  └──────────────────────────────────┘                   │
│         │                                               │
│         ▼                                               │
│  ┌──────────────┐                                       │
│  │  Telegram    │                                       │
│  │  Notifier    │                                       │
│  └──────────────┘                                       │
└─────────────────────────────────────────────────────────┘
```

## Database Schema (D1)

### `games` table
```sql
CREATE TABLE games (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL UNIQUE,
  max_price REAL,           -- NULL means no price limit
  created_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

### `seen_listings` table
```sql
CREATE TABLE seen_listings (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  source TEXT NOT NULL,          -- e.g., 'bgg', 'custom-source-name'
  listing_id TEXT NOT NULL,      -- unique ID within the source
  game_id INTEGER NOT NULL,
  url TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  UNIQUE(source, listing_id),
  FOREIGN KEY (game_id) REFERENCES games(id) ON DELETE CASCADE
);
```

## Project Structure

```
boardgame-shopper/
├── src/
│   ├── index.ts                 # Worker entry point (fetch + scheduled handlers)
│   ├── types.ts                 # Shared type definitions
│   ├── telegram/
│   │   ├── bot.ts               # Telegram webhook handler & command router
│   │   ├── commands.ts          # Command implementations (/add, /remove, /list, /help)
│   │   └── notifier.ts         # Send notification messages
│   ├── scrapers/
│   │   ├── types.ts             # Scraper interface definition
│   │   ├── registry.ts          # Scraper registry (pluggable system)
│   │   ├── bgg.ts               # BoardGameGeek scraper
│   │   └── README.md            # How to add a new scraper
│   ├── matcher/
│   │   └── index.ts             # Fuzzy/substring matching logic
│   ├── db/
│   │   └── index.ts             # D1 database operations
│   └── scheduler/
│       └── index.ts             # Cron job orchestrator
├── schema.sql                   # D1 database migration
├── wrangler.toml                # Cloudflare Workers config
├── tsconfig.json
├── package.json
└── .gitignore
```

## Component Details

### 1. Worker Entry Point (`src/index.ts`)

Two handlers:
- **`fetch`**: Handles incoming HTTP requests (Telegram webhook)
- **`scheduled`**: Handles cron trigger (every 15 minutes) - runs scrapers, matches, notifies

### 2. Scraper Interface (`src/scrapers/types.ts`)

```typescript
interface Listing {
  id: string;            // Unique ID within the source
  title: string;         // Listing title
  price: number | null;  // Price if available (null if not listed)
  currency: string | null;
  url: string;           // Direct link to the listing
  source: string;        // Source identifier
}

interface Scraper {
  name: string;          // Source identifier (e.g., 'bgg')
  scrape(): Promise<Listing[]>;  // Fetch recent listings
}
```

Each scraper implements this interface. New sources are added by:
1. Creating a new file in `src/scrapers/`
2. Implementing the `Scraper` interface
3. Registering it in `src/scrapers/registry.ts`

### 3. BGG Scraper (`src/scrapers/bgg.ts`)

Scrapes BoardGameGeek's GeekMarket for sale listings. Uses BGG's public pages/API to fetch recent for-sale listings.

### 4. Matcher (`src/matcher/index.ts`)

Substring/fuzzy matching:
- Case-insensitive substring match of watchlist game names against listing titles
- Handles common variations (e.g., ignoring punctuation, articles)
- Returns matched game(s) for each listing

### 5. Telegram Bot Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/add <name> [max_price]` | Add a game to watchlist | `/add Catan 30` |
| `/remove <name>` | Remove a game from watchlist | `/remove Catan` |
| `/list` | Show all watched games | `/list` |
| `/help` | Show available commands | `/help` |

### 6. Notification Format

When a match is found, Telegram message:
```
🎲 Game found: Catan
💰 Price: $25.00
📍 Source: BoardGameGeek
🔗 https://boardgamegeek.com/market/...
```

### 7. Deduplication

- Each listing is identified by `(source, listing_id)` pair
- Before notifying, check if listing was already seen in `seen_listings` table
- Old entries (>30 days) are cleaned up during each cron run to keep D1 usage low

## Cloudflare Workers Configuration (`wrangler.toml`)

```toml
name = "boardgame-shopper"
main = "src/index.ts"
compatibility_date = "2024-01-01"

[triggers]
crons = ["*/15 * * * *"]

[[d1_databases]]
binding = "DB"
database_name = "boardgame-shopper"
database_id = "<generated-on-create>"

[vars]
TELEGRAM_BOT_TOKEN = ""    # Set via wrangler secret
TELEGRAM_CHAT_ID = ""      # Set via wrangler secret
```

Secrets (set via `wrangler secret put`):
- `TELEGRAM_BOT_TOKEN` - From BotFather
- `TELEGRAM_CHAT_ID` - Your personal chat ID

## Cron Job Flow (every 15 minutes)

1. Load watchlist from D1
2. For each registered scraper:
   a. Fetch recent listings
   b. For each listing, run matcher against watchlist
   c. For matches, check `seen_listings` for deduplication
   d. Send Telegram notification for new matches
   e. Store in `seen_listings`
3. Clean up old `seen_listings` entries (>30 days)

## Free Tier Constraints & Considerations

| Resource | Free Tier Limit | Expected Usage |
|----------|----------------|----------------|
| Worker requests | 100,000/day | ~96 cron + webhook calls |
| Worker CPU time | 10ms per invocation | Scraping may need optimization |
| D1 reads | 5M/day | Well within limits |
| D1 writes | 100K/day | Well within limits |
| D1 storage | 5GB | Minimal |
| Subrequests | 50 per invocation | ~2-5 per scraper source |

**CPU time concern**: Cloudflare Workers free tier has a 10ms CPU time limit per invocation. HTML parsing/scraping within 10ms is tight. Mitigations:
- Use lightweight parsing (regex or simple string matching instead of full DOM parsing)
- If BGG has a JSON/XML API endpoint, prefer that over HTML scraping
- Keep the number of sources per cron run manageable
- If needed, split scraping across multiple cron invocations (rotate sources)

## Implementation Order

1. Project scaffold (wrangler, tsconfig, package.json)
2. D1 schema and database helper functions
3. Scraper interface + BGG scraper
4. Matcher logic
5. Telegram notifier
6. Telegram bot webhook + commands (add/remove/list/help)
7. Cron scheduler (orchestrate scrape → match → notify)
8. Worker entry point (wire everything together)
9. Testing and deployment docs
