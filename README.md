# discord-gamestatus

A open-source discord bot that actively monitors your game server and updates a discord message with the
current status.

- [Invite link](https://discord.com/oauth2/authorize?client_id=1278673992634470463&permissions=126144&scope=bot%20applications.commands)
- [Command documentation](https://gamestatus.douile.com/docs/user)
- [Self-hosting documentation (WIP)](https://gamestatus.douile.com/docs/admin)
- [Terms of usage (for public bot)](https://tr1ckhouse.net/gamestatus/terms.html)
- [Privacy policy (for public bot)](https://tr1ckhouse.net/gamestatus/privacy.html)

## Quick Start

1. Invite [GameStatus](https://discord.com/oauth2/authorize?client_id=1278673992634470463&permissions=126144&scope=bot%20applications.commands) to your guild, or self-host — read self-hosting documentation above for more information.
2. SELF-HOST ONLY - Copy `.env.example` to `.env`, fill in `DISCORD_API_KEY` and `DATABASE_PASS`.
3. SELF-HOST ONLY - Register slash commands with Discord:

   ```bash
   cd discord-gamestatus
   docker-compose run --rm bot --register-commands
   ```

4. Run `/status game:<game> ip:<ip>` in Discord to create a status message. `/help` lists all commands.

Chat commands with the `!` prefix are retired: the bot uses no privileged intents, so it can't read ordinary messages. Commands still work as a chat message if you @mention the bot, e.g. `@GameStatus statusmod list`.

**For QL server owners — get your server rendered in GameStatus embeds:**

1. Install the [tr1ckhouse_roster plugin](https://github.com/papamobi/tr1ckhouse-minqlx-plugins/tree/main/tr1ckhouse_roster) on your QL server.
2. Add two cvars to `server.cfg`:

   ```
   set qlx_tr1ckhouseUrl "https://tr1ckhouse.net/roster"
   set qlx_tr1ckhouseKey "<API_Key>"
   ```

3. Request the API key — DM `f.mobile` on Discord, or join the [GameStatus Support Discord](https://discord.gg/VMySf6wtaS).
4. `!load tr1ckhouse_roster` — your server's data now shows in GameStatus embeds (K/D, damage, team scores, spectators, player country flags). Flags are optional: `set qlx_tr1ckhouseCountry "0"` turns them off.

**Or self-host your own bot instance:**

1. `git clone -b tr1ckhouse https://github.com/papamobi/discord-gamestatus`
2. Copy `.env.example` to `.env`, fill in required values.
3. Choose one of the three integration modes documented in [Tr1ckHouse roster integration](#tr1ckhouse-roster-integration).
4. `docker-compose up -d`. (Read self-hosting documentation at the top of this page for more information.)

## Fork notes

This is a fork maintained by [papamobi](https://github.com/papamobi). It
differs from upstream in the following ways:

- **Slash command registration fixed** for discord.js v13 (also submitted
  upstream as [PR #119](https://github.com/discord-gamestatus/discord-gamestatus/pull/119))
- **Fixed `/gamelist` pagination**: slash command now shows all matching games across multiple embeds (was truncated to first embed only).
- **`/status` game autocomplete**: slash command suggests matching games from gamedig's 321 supported protocols as you type.
- **Autocomplete for boolean values** in `/statusmod set`.
- **Country flag in embeds**: `{flag}` placeholder resolves to the server's country flag emoji via IP geolocation.
- **Game name in embed footer**: standard embeds show the game name (e.g. "Team Fortress 2") next to the tick dot.
- **Player list embed rewrite** in `UpdateEmbed.ts`: players sorted alphabetically, Q3 color codes stripped, dynamic name-length scaling by column count (30/24/22 chars for 1/2/3 columns), subtle "👥 Players" field-name header for consistent look on desktop and mobile.
- **OpenArena protocol support**: decodes personal score from gamedig's
  packed `raw.frags` field and strips the name prefix
- **`/statusmoveup` / `/statusmovedown`**: reorder statuses within a Discord channel. Adds a `position` column and reposts affected messages in order.
- **`/statuscheck`**: one-shot server query, no status saved. Available to all users, ephemeral.
- **`\n` escape support in `/statusmod set`**: type `\n` in slash-command values for line breaks (workaround for Discord's single-line option fields).
- **Compact status style**: `showPlayers=false` hides the player list for high-density server-list channels.
- **`{qlstats}` link for Quake Live statuses**: subtle ［📈］ link to qlstats.net/server/<ip:port>.
- **Bot built locally** from this fork rather than pulling the upstream
  prebuilt image
- **Pinned dependencies** via `npm ci` + `bot/package-lock.json` for
  reproducible builds
- **Updated base images**: `node:22-alpine` (upstream was `node:18-alpine`,
  EOL April 2025) and `rust:1-alpine` for the scheduler
- **Auto-cleanup of dead statuses**: any status offline continuously for 30 days is removed automatically (with a notification message posted in the channel first).
- **Ephemeral info button**: attach an optional grey button under any status with configurable content shown ephemerally on click.
- **Steam "Connect" button**: link button under statuses of Steam-connectable games (GoldSrc/Source titles and Quake Live) that opens `CONNECT_REDIRECT_URL` and launches Steam's connect dialog. Hidden while the server is offline.
- **No privileged gateway intents**: the bot needs none of Server Members, Presence or Message Content. Commands are slash commands; `@GameStatus <command>` works as a chat fallback.
- **Status notice line**: optional short announcement shown above every status embed until a set date (`STATUS_NOTICE`).
- **`/statusexport` script** uses `@GameStatus` mention commands, so it can be pasted back line by line.

### Tr1ckHouse roster integration

The `tr1ckhouse` branch adds enriched embed rendering (per-team scores,
K/D, damage, per-player country flags, map thumbnails) using a central
roster registry at `tr1ckhouse.net`. Player IPs never reach the registry
or the bot: the plugin looks them up on ip-api.com, and only the
two-letter country code is published.

Three ways to use it:

1. **Publish data only** — install the [tr1ckhouse_roster plugin](https://github.com/papamobi/tr1ckhouse-minqlx-plugins/tree/main/tr1ckhouse_roster)
   on your QL server and request a key from mobi. Your server's data
   shows up in the GameStatus embeds. No bot deployment needed.

2. **Read from central registry** — deploy this branch, set
   `TR1CKHOUSE_ROSTER_API_URL=https://tr1ckhouse.net/rosters` and use a
   key from mobi. Your bot renders enriched embeds for any server
   publishing to the registry.

3. **Run your own registry** — deploy this branch plus your own copy of
   [tr1ckhouse-registry](https://github.com/papamobi/tr1ckhouse-registry).
   Point QL servers at your endpoint. Fully independent setup.

### Env vars added by this fork

- `CONNECT_REDIRECT_URL` — optional HTTPS URL wrapped around the `{connect}`
  embed placeholder on supported Steam games (GoldSrc/Source titles and Quake Live). Discord no longer
  renders `steam://` schemes as clickable in embeds, so those links have
  been effectively dead. The bot appends `?ip=<ip>&port=<port>` to this
  URL and renders `{connect}` as a clickable `[ip:port](url)` link. The
  page at the URL is expected to handle the query params however it
  likes — typically by emitting a `steam://connect/...` launch. Setting it
  also adds the "Connect" button to those statuses. If unset, falls back to
  plain `ip:port` text and no button.

  The public bot uses a small redirect page at
  [tr1ckhouse.net/steam](https://tr1ckhouse.net/steam/). Self-hosters can use
  anything that turns `?ip=<ip>&port=<port>` into a `steam://connect/ip:port`
  redirect, for example [GModJoiner](https://github.com/SetCr4/GModJoiner) by
  [SetCr4](https://github.com/SetCr4): drop it under your web root and point
  `CONNECT_REDIRECT_URL` at it.

- `CONNECT_BUTTON_EMOJI` — optional emoji on the "Connect" button. Unicode
  or a custom emoji like `<:steam:123456789012345678>`; use an application
  emoji (Developer Portal → your app → Emojis) so it renders in every guild.
  Default: 🎮.

- `STATUS_NOTICE` / `STATUS_NOTICE_UNTIL` — optional one-line notice shown
  in small text above every status embed (e.g. to announce command changes),
  until the given date (`YYYY-MM-DD`). Leave `STATUS_NOTICE_UNTIL` empty to show
  it indefinitely. Only replaces the blank placeholder above the embed, never
  player connect/disconnect messages.

The `tr1ckhouse` branch adds a few more env vars for QL-specific features
(`TR1CKHOUSE_ROSTER_API_URL`, `TR1CKHOUSE_ROSTER_API_KEY`,
`TR1CKHOUSE_EMOJI_RED`, `TR1CKHOUSE_EMOJI_BLUE`, `TR1CKHOUSE_EMOJI_SPEC`,
`TR1CKHOUSE_EMOJI_NOFLAG`, `TR1CKHOUSE_MAPSHOT_URL`) — see `.env.example`.

Upstream `master` is at https://github.com/discord-gamestatus/discord-gamestatus.

## Changelog
See [CHANGELOG](./CHANGELOG.md)

## Contributing
If you would like to request a new feature, report a bug, or even fix or improve our code we welcome your contribution.
Open an issue to make a request, or a PR to submit your code for review.

Before contributing please read [CONTRIBUTING](./CONTRIBUTING.md)

## LICENSE
[Licensed under GPL-3.0](./LICENSE)
