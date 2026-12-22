<p align="center">
  <img src="docs/assets/banner.png" alt="RaySteal Banner" width="100%" />
</p>

<p align="center">
  <img src="docs/assets/icon.png" alt="RaySteal Icon" width="76" height="76" />
</p>

<h1 align="center">RaySteal</h1>

<p align="center">
  Configurable Lifesteal plugin for Paper and Folia servers on Minecraft <strong>1.21–26.4.1</strong>.
</p>

<p align="center">
  <a href="https://rayastra.github.io/RaySteal/"><strong>Documentation</strong></a> ·
  <a href="https://github.com/RayAstra/RaySteal/releases"><strong>Releases</strong></a> ·
  <a href="https://github.com/RayAstra/RaySteal/issues"><strong>Issues</strong></a> ·
  <a href="https://github.com/RayAstra/RaySteal/discussions"><strong>Discussions</strong></a>
</p>

> **Public Documentation Repository** — This repository hosts RaySteal's official documentation, GitHub Pages site, issue tracker, discussions, and releases. Source code is not published here (**All Rights Reserved**).

## Features

- **Heart Stealing & Limits** — Configurable gain/loss per kill, `GAIN_HEARTS`, `DROP_HEART`, or `NONE` kill modes, half-heart precision, indirect kill credit (void, lava, fall, projectiles), optional non-PvP loss, and heart drops when a killer is at max health.
- **Elimination Modes** — `GHOST` (default), `BAN` (timed or permanent with auto-unban on revive), or `SPECTATOR`.
- **Revive System** — Paginated Revive menu with player status and optional confirmation screen, offline revive heart restoration, optional cooldown, and optional Revive Beacon ritual.
- **Custom & Tiered Hearts** — Editable Heart and Revival Totem items with MiniMessage/hex colors, optional glow, and optional custom model data. Includes optional `greater` (`+2`) and `mythic` (`+5`) heart tiers.
- **Visual 3x3 Recipe Menu** — Browse enabled shaped crafting recipes in-game via `/rs recipe`.
- **Admin & Leaderboard Menus** — `/rs admin` dashboard and paginated `/rs top gui` leaderboards (hearts, kills, stolen, revives).
- **Anti-Farm & Fair Play** — Pair cooldown, hourly kill cap, and same-IP blocking enabled by default. Optional combat-log punishment, new-player grace period, heart bounties, and disabled worlds.
- **Storage & Backups** — YAML (default) with atomic writes, automatic backups, and optional SQLite or MySQL storage.
- **Multi-Language** — Built-in English (`en`) and Spanish (`es`) with MiniMessage and legacy color support.
- **Optional Integrations** — Soft support for PlaceholderAPI, Vault economy, and WorldGuard regions (no hard dependencies).

## Supported Versions

| Minecraft Version | Java Required | Verified Software |
|---|---|---|
| `1.21`, `1.21.1`, `1.21.3` – `1.21.10` | Java 21 | Paper |
| `1.21.11` | Java 21 | Paper, Folia |
| `26.1.1`, `26.1.2`, `26.2`, `26.4`, `26.4.1` | Java 25 | Paper |
| `26.3` | Java 25 | Paper, Folia |

*Note: `1.21.2` and `26.1` are excluded because PaperMC does not provide builds for those versions.*

## Quick Setup

1. Download the latest JAR from [Releases](https://github.com/RayAstra/RaySteal/releases).
2. Place `RaySteal-2.0+mc1.21-26.4.1.jar` inside your server's `plugins/` folder.
3. Start the server to generate `config.yml`, `lang/en.yml`, and `lang/es.yml`.
4. Edit settings as needed and apply changes with `/rs reload`.

Upgrading from `1.0.1`? Back up `plugins/RaySteal/` first. Existing configs, messages, and eliminated player files migrate automatically.

## Commands & Permissions

Aliases: `/raysteal`, `/rs`, `/lifesteal`

| Command | Description | Permission | Default |
|---|---|---|---|
| `/rs help` | Show available commands | `raysteal.use` | Everyone |
| `/rs hearts [player]` | Check hearts | `raysteal.hearts` / `.others` | Everyone |
| `/rs withdraw <amount>` | Withdraw hearts as items | `raysteal.withdraw` | Everyone |
| `/rs recipe` | Open the 3x3 recipe menu | `raysteal.recipe` | Everyone |
| `/rs stats [player]` | View Lifesteal statistics | `raysteal.stats` | Everyone |
| `/rs top [hearts\|kills\|stolen\|revives\|gui]` | View leaderboards | `raysteal.top` | Everyone |
| `/rs pay <player> <amount>` | Send hearts to an online player | `raysteal.pay` | Everyone |
| `/rs bounty [list\|set\|cancel]` | Manage heart bounties | `raysteal.bounty` | Everyone |
| `/rs grace [status\|off]` | Check or waive grace period | `raysteal.grace` | Everyone |
| `/rs version` | Show plugin and platform info | `raysteal.use` | Everyone |
| `/rs admin` | Open the admin dashboard | `raysteal.admin.gui` | OP |
| `/rs reload` | Validate and reload configs | `raysteal.admin.reload` | OP |
| `/rs giveheart <player> <amt> [tier]` | Give heart items | `raysteal.admin.giveheart` | OP |
| `/rs giverevive <player> <amt>` | Give Revival Totems | `raysteal.admin.giverevive` | OP |
| `/rs sethearts / addhearts / removehearts` | Manage player hearts | `raysteal.admin.*` | OP |
| `/rs revive <player>` | Revive an eliminated player | `raysteal.admin.revive` | OP |
| `/rs reviveall confirm` | Revive all eliminated players | `raysteal.admin.reviveall` | OP |
| `/rs eliminate <player> [reason]` | Manually eliminate a player | `raysteal.admin.eliminate` | OP |
| `/rs reset <player> confirm` | Reset hearts and stats | `raysteal.admin.reset` | OP |
| `/rs eliminated [page]` | List eliminated players | `raysteal.admin.eliminated` | OP |
| `/rs setdeathloc` / `cleardeathloc` | Set or clear death location | `raysteal.admin.setdeathloc` | OP |
| `/rs backup` | Create a manual backup | `raysteal.admin.backup` | OP |

## License

Copyright (c) 2026 Ray (RayAstra). **All Rights Reserved.** See [LICENSE](LICENSE).
