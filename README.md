<div align="center">

# ValorFN HUB

**All-in-one Fortnite companion for Windows.**

Item shop with prices and history · Player stats · Locker preview · News ·
Friends and chat · Leaderboard · Compare · Tools · Battle Royale map

[![Download the latest release](https://img.shields.io/badge/Download-Latest-8b5cf6?style=for-the-badge)](https://github.com/ValorsHub/ValorFN-HUB/releases/latest)

</div>

## Download and run

1. Open the [latest release](https://github.com/ValorsHub/ValorFN-HUB/releases/latest).
2. Download `ValorFN-HUB-1.4.0.exe`.
3. Put the exe in its own folder and double-click it. No install is needed.
4. Add a `.env` file next to the exe (see below), or paste the keys in Settings → APIs & keys after launch.

The app runs on Windows 10 and Windows 11, 64-bit.

## API keys

ValorFN HUB uses two free developer keys. The app reads them only in its
Electron main process. Keys never go into the page, the exe or this repo.

Create `.env` next to `ValorFN-HUB-1.4.0.exe`, or paste them in Settings →
APIs & keys. The app saves them to `%APPDATA%/ValorFN HUB/.env`:

```env
ITEMSHOP_API_KEY=your_itemshop_gg_key
FORTNITE_API_KEY=your_fortnite_api_key
```

- [itemshop.gg developers](https://itemshop.gg/developers) for `ITEMSHOP_API_KEY`.
- [fortnite-api.com dashboard](https://dash.fortnite-api.com/) for `FORTNITE_API_KEY`.

Settings → **APIs & keys** shows whether each key is ready.

## What you get

- **New shell** — title bar, inset glass sidebar, eight accent themes, a calm
  starfield and a hyperspace streak when you change tab.
- **Item Shop** — live itemshop.gg shop with prices, rarity, bundles, search,
  filters, full item history and a wishlist.
- **Player Stats** — lifetime and season stats for Epic, PlayStation and Xbox:
  wins, kills, deaths, K/D, win rate, top placements, score, time played and
  Battle Pass level. Keyboard, gamepad and touch splits.
- **Locker preview** — real shop art, saved slots, cosmetic search and wishlist.
- **Map** — the real Battle Royale map with zoom, pan, place cards, labels and
  saved pins. Open it from Tools or Settings.
- **News** — Battle Royale and Save the World messages with a reader view.
- **Friends & Chat** — Supabase accounts, friend requests, direct messages,
  unread counts, presence and realtime delivery.
- **Squad tracking** — pin players, keep snapshots, rank them and compare up to
  four players.
- **Settings** — profile, colour presets, card borders, starfield controls,
  motion, window options, local backup and import, API keys and cloud setup.
- **Command palette** — `Ctrl+K` to jump anywhere or search players, cosmetics
  and pages.

## Cloud chat

The app connects to a Supabase project and the tables are ready. If they are
missing, create them once:

1. Open **Settings → Cloud & chat**.
2. Click **Copy setup SQL**.
3. Click **Open SQL editor**, paste the SQL and run it.
4. Return to the app and click **Re-check**.
5. Create an account, then add friends by username.

The SQL is in the app and in the `supabase/schema.sql` file inside the source zip.

## Build

The full source is in the `-source.zip` asset on the latest release. Download
and extract it, then run:

```bash
npm install
npm run build
npx electron-builder --win portable --config.directories.output=build-release
```

The portable file is written to `build-release/ValorFN-HUB-<version>.exe`.

## Data sources

- [itemshop.gg](https://itemshop.gg/developers) — shop, rotations, history and art.
- [fortnite-api.com](https://fortnite-api.com/) — news, cosmetics, map, build, Battle Pass and Battle Royale stats.
- [Osirion API](https://dev.fnapi.osirion.gg/) — season pass details and linked platforms.
- [Supabase](https://supabase.com/) — accounts, friends, messages and presence.

ValorFN HUB shows a visible **Data from itemshop.gg** link wherever its data
appears.

## Releases

Only the newest release stays online. A GitHub Actions workflow deletes older
releases and tags when a new release is published. See [RELEASES.md](RELEASES.md).

## Honest limits

- No public API publishes item sales, chest counts or spawn rates. The app shows
  shop returns, last appearance and prices instead.
- Country, V-Bucks balance, owned items and equipped items are not public from
  Epic. The app says **not published** and does not invent them.
- Reading your own Epic locker needs an unofficial Epic login. ValorFN HUB does
  not log in to Epic and does not pretend to read another player's locker.
- Stats follow Epic's privacy setting. A private account returns a clear error.

## Disclaimer

ValorFN HUB is a fan project. It is not affiliated with or endorsed by Epic
Games. Fortnite and all related art are trademarks of Epic Games. Shop data is
credited to itemshop.gg where it appears.
