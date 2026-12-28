# Fork changelog (papamobi)

## 2026/12

### Changed

- **No privileged intents**: the bot no longer requests Server Members, Presence or Message Content, so it needs no Discord intent review. `limits.ts` role checks work from the member's roles instead of the member cache.
- **`!` chat commands retired**: all commands are slash commands. Without Message Content the bot can't read ordinary messages, but `@GameStatus <command>` still works as a chat fallback (Discord delivers messages that mention the app).
- **Help text uses slash syntax everywhere**: `/help` lists `/…` commands (hides commands without a slash version), and every command's help and usage message shows real option names, e.g. `/statusmod set status-id:0 setting:title value:…`. Presence now reads `/status · /help`.
- **Logging**: the bot no longer runs with `--verbose` (gamedig packet dumps); `--debug` command logs are kept and the `--support` link is passed again.
- **Dependencies**: `npm audit fix` for `ws` (Discord gateway), `cross-spawn`, `http-cache-semantics` and `semver`. Remaining advisories are in gamedig 4's cheerio chain and need the gamedig 5 migration.

### Added

- **Status notice line**: `STATUS_NOTICE` shows a short notice in small text above every status embed until `STATUS_NOTICE_UNTIL`. Used to announce the move to slash commands.

### Fixed

- **`/statusexport` script**: lines now start with the bot's mention so they run without Message Content; `statusmod` lines use the chat syntax (`statusmod <id> key value`, previously `statusmod set …`, which failed); `dots` are space-separated; `showPlayers`, `buttonLabel` and `buttonContent` are exported.
- **Chat `statusmod` turns `\n` into line breaks**, the same as the slash version.
- **`/help` listed itself** because of an operator-precedence bug in its filter.

## 2026/11

### Added

- Country flag next to each player in enriched Quake Live rosters, resolved by the `tr1ckhouse_roster` plugin (IP → country code via ip-api.com; only the two-letter code is published, IPs never leave the game server). Unknown players (bots, LAN) show `TR1CKHOUSE_EMOJI_NOFLAG`.
- Enriched roster layout: k/d and damage in one chip, damage of 10k or more shown without a decimal, names truncated by estimated width so rows don't wrap, and header labels that follow the column widths.

- "Connect" link button on statuses for Steam-connectable games (GoldSrc/Source titles and Quake Live). Opens `CONNECT_REDIRECT_URL`, which launches Steam's connect dialog. Hidden while the server is offline. Icon is configurable with `CONNECT_BUTTON_EMOJI` (default 🎮).

### Fixed

- Race rosters sorted fastest first; players without a time are listed last.
- **Empty map names**: servers that report no map (e.g. Arma 3 between missions) show "unknown map" instead of breaking the description's bold markup.
- **Q3 colour codes**: `^^` is kept as a literal `^` instead of being stripped as a colour code.
- **QL roster names** (tr1ckhouse branch): only `^0`–`^7` are stripped, so names like `^VaNeK` keep their visible `^`.
- **Roster name truncation** (tr1ckhouse branch): the ellipsis is measured at its real width, so cut names no longer wrap; capitals count wider, and instagib names get the right budget.
- **Race header** (tr1ckhouse branch): players without a time show `-:--.---`, the same width as a real time, so the column and header stay aligned.

### Changed

- **Adaptive player columns**: the standard player list now uses 1, 2 or 3 columns depending on player count (≤5, ≤14, 15+). Statuses with `columns` set explicitly keep their setting; `/statusmod reset <id> columns` switches back to adaptive.

## 2026/10

### Changed

- **Aligned roster columns** (tr1ckhouse branch): k/d and dmg chips now sit side by side with the player name last, so columns line up regardless of name width. Name limit raised to 16; FFA/race header gets 👥.
- **Steam connect links limited to supported games**: the `CONNECT_REDIRECT_URL` link is now only applied to GoldSrc/Source games and Quake Live. Other Steam-protocol games (Arma 3, DayZ, Valheim, etc.) failed in Steam with "app id specified by server is invalid" and now show a plain IP instead.
- **IP shown under offline embed description**: offline statuses now display their IP as a small subscript line (`-# IP: {connect}`) below "Server is offline" for easier identification. Statuses with a custom `offlineDescription` keep their value.
- **Container restart policy**: bot and scheduler now use `restart: unless-stopped`, so they come back up after a host reboot (previously `on-failure`, which only restarted after crashes).

- **Bumped to v2.5.0**: pg 8.23.1, @types/pg, @types/ws; `npm audit fix` for transitive advisories (undici, brace-expansion, js-yaml).

- **Plain connect addresses as inline code**: games without a Steam connect link now show `ip:port` as a monospace chip so it stands out in the description and is easy to copy.

- **Map thumbnails** (tr1ckhouse branch): Quake Live and Quake 3 statuses without a custom image show the current map (placeholder for unknown maps, darkened when offline). Configure with `TR1CKHOUSE_MAPSHOT_URL`.

## 2026/08

### Added

- **Configurable spectator team emoji** (tr1ckhouse branch): new `TR1CKHOUSE_EMOJI_SPEC` env var, same guild-scoped custom emoji pattern as RED/BLUE. Defaults to ⬜.
- **Race mode times** (tr1ckhouse branch): race score now renders as `m:ss.mmm` instead of raw milliseconds; players with no time show as "—". Header label changes from `_scr_` to `_time_` in race mode.
- **Wider tr1ckhouse enriched embed spacing**: doubled figure-space separators around column headers and between row columns for better readability at wider terminals.
- **Per-status ephemeral info button**: new `buttonLabel` and `buttonContent` options let each status show a grey button below its embed. Clicking sends the configured content as an ephemeral message (only the clicker sees it). Useful for proxy servers, connection instructions, or any per-status info that would clutter the description. Configure via `/statusmod set <id> buttonLabel "..."` and `/statusmod set <id> buttonContent "..."`. Schema v8.
- **Custom dots now work again**: Rust scheduler was dropping the `text[]` array columns, leaving dots as null on every push. Now handles `text[]` and `varchar[]` so custom dots set via `/statusmod set <id> dots ...` render properly.
- **`--register-commands` flag**: self-hosters can now register/update slash commands via `docker-compose run --rm bot --register-commands` instead of finding and running `setup-commands.js` directly.
- **Fixed `/gamelist` slash command**: previously only showed the first of three embeds; now paginates through all matching games via followUp messages. Also fixed the per-embed match counters that were undercounting.
- **Auto-delete inactive statuses**: statuses continuously offline for 30+ days are automatically removed. A weekly sweeper marks offline servers, clears the mark when they come back online, and deletes both the DB row and Discord message once the threshold is reached. Posts a `⚫ Status for X was removed after 30 days offline` notification in the channel before deletion. Schema v7 adds `first_offline_at` timestamp.
- **`showPlayers` boolean option**: hide the player list for a compact status embed (just title, description, footer). Set via `/statusmod set <id> showPlayers false`. Schema v6.
- **Value autocomplete for boolean settings** in `/statusmod set`: `connectUpdate`, `disconnectUpdate`, and `showPlayers` now suggest `true`/`false` when selected.
- **Bumped to v2.4.3**.

## 2026/07

### Added

- **`👥 Players` header**: gamedig player list uses Discord field-name rendering for the header, giving consistent spacing on desktop and mobile.
- **`\n` escape support in `/statusmod set`**: slash command values can include literal `\n` which becomes a real newline (workaround for Discord's single-line option fields).
- **`{qlstats}` placeholder**: for Quake Live statuses, renders as clickable ［📈］ linking to the server's qlstats.net page. Added to the default description template; opt-in for existing custom templates.
- **`/statuscheck` command** (and `!statuscheck`): one-shot server query without persisting. Available to all users; slash reply is ephemeral.
- **`!statusmoveup` / `!statusmovedown` commands** (slash and message): reorder a status within its channel. Adds a `position` column to the `statuses` table (schema v5, backfilled from id) and reposts every message in the affected channel sequentially in the new order so Discord's visual order matches DB position. Includes a 60s per-channel refresh lock preventing scheduler-driven updates from racing with the repost.
- **`!statusrefresh` now reposts in position order**: previously reposted in parallel (arbitrary order); now sorts by `position` and reposts sequentially.
- **`{flag}` placeholder**: resolves to the server's country flag emoji via IP geolocation (ip-api.com, 24h cache).
- **Game name in embed footer**: standard renders show the game name (bundles 321-name mapping for gamedig 4.3.1 protocols).
- **`/status` game autocomplete**: slash command now suggests matching game IDs from gamedig's 321 supported protocols as the user types.
- **Tr1ckHouse roster integration** (tr1ckhouse branch): enriched embed rendering for participating QL servers with per-team scores, K/D, damage, gametype-aware layouts, and spectator lists. Fetched from a central HTTPS registry populated by the [tr1ckhouse_roster minqlx plugin](https://github.com/papamobi/tr1ckhouse-minqlx-plugins/tree/main/tr1ckhouse_roster).
- **Custom team emojis** (tr1ckhouse branch): configurable RED/BLUE team emojis via `TR1CKHOUSE_EMOJI_RED` and `TR1CKHOUSE_EMOJI_BLUE` env vars, with Unicode square fallback.
- **HTTPS `{connect}` redirector** support via `CONNECT_REDIRECT_URL` env var. Discord no longer renders `steam://` schemes as clickable in embeds; the bot now wraps `{connect}` as a `[ip:port](url)` link pointing at a redirector page.
- **`!statusexport` command**: dump status configs as a copy-pasteable script of `!status` + `!statusmod set` commands.
- **`!statusmove` message-command version**: previously a "todo" stub, now fully implemented for parity with the slash command.
- **Slash command registration fixed** for discord.js v13. Submitted upstream as [PR #119](https://github.com/discord-gamestatus/discord-gamestatus/pull/119).
- **OpenArena protocol support**: decodes personal score from gamedig's packed `raw.frags` field.
- **Privacy policy and terms** at [tr1ckhouse.net/gamestatus/](https://tr1ckhouse.net/gamestatus/privacy.html).

### Changed

- **Removed score column from gamedig player list**: server-reported scores are unreliable across many protocols — QL Valve packets misattribute frags to spectators via slot-based reporting, and other games have similar quirks. Player names now sort alphabetically. Column widths bumped to 30/24/22 chars for 1/2/3 columns since the score column no longer takes space. Original score handling preserved on `feature/gamedig-scores` branch for future revival.
- **Player list header** now uses Discord's field-name slot instead of prefixing content, eliminating column gaps on mobile.
- **Default embed title** simplified from `{name} server status` to just `{name}`.
- **Docker base images**: `node:22-alpine` (upstream was `node:18-alpine`, EOL April 2025) and `rust:1-alpine` for the scheduler.
- **Help text**: improved `!statusmove` docs with usage examples; added fork GitHub link alongside upstream docs in `!help`.

---

# Upstream changelog

# 2.X.Y - YYYY/MM/DD

## Changes

## Breaking changes

- Moved all bot code into the `bot` folder

# 2.3.0 - 2023/11/08

## Changes

- Added SQL linting/formatting
- Updated dependencies (including gamedig)
- Added CONTRIBUTING.md
- Added CHANGELOG.md
- Add local IP range blocklist (and CLI option to disable `--dont-block-local-addresses`)
- Use dotenv when starting to source environment variables
- Various SQL fixes
- Improve docker build and compose
- Fixed commands timing out while accessing database by deferring the response
- Prefixed imports from nodes standard library with `node:`
- Added issue templates

## Breaking changes:

- Add a scheduler that is needed to tell the bot when to update status messages
- `Renamed bin/discord-gamestatus` to `bin/discord-gamestatus.js`

# Older

For older changelogs see the [github releases](https://github.com/discord-gamestatus/discord-gamestatus/releases)
