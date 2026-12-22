# Changelog

All notable player- and server-owner-visible changes to **RaySteal** are documented here.

## 2.0 (Beta) — 2026-12-22

RaySteal 2.0 adds support for Minecraft 1.21 through 26.4.1 on Paper and Folia, plus expanded menus, storage options, and anti-farm protections.

### Added
- Support for Minecraft `1.21` through `26.4.1` (excluding `1.21.2` and `26.1`) and Folia servers.
- Optional SQLite and MySQL storage backends alongside the default YAML storage, with automatic backups.
- Elimination modes: Ghost (default), Ban (timed or permanent, auto-unban on revive), and Spectator.
- Paginated Revive menu with player status, elimination time, and an optional confirmation screen.
- Visual 3x3 crafting grid menu for viewing active Heart, Revival Totem, and tiered heart recipes.
- Admin dashboard menu (`/rs admin`) and paginated leaderboard menu (`/rs top gui`).
- Player statistics (`/rs stats`) and leaderboards (`/rs top [hearts|kills|stolen|revives]`).
- Direct heart transfers between online players (`/rs pay <player> <amount>`).
- Optional tiered heart items (`greater` and `mythic`), off by default.
- Optional heart bounties (`/rs bounty`), combat-log protection, newbie grace period, and Revive Beacon ritual (all off by default).
- Anti-farm protection with pair cooldown, hourly kill cap, and same-IP blocking.
- Indirect kill attribution for void, lava, fall, and projectile kills.
- Disabled worlds list, optional non-PvP death heart loss, and half-heart precision support.
- New admin commands: `giverevive`, `addhearts`, `removehearts`, `eliminate`, `reviveall confirm`, `reset <player> confirm`, `eliminated`, `cleardeathloc`, and `backup`.
- Granular permissions for player commands, admin actions, and bypass nodes.
- Full permission-aware tab completion.
- MiniMessage and hex color support in messages and items, plus built-in English and Spanish language files.
- Optional integrations for PlaceholderAPI, Vault economy, and WorldGuard regions.
- Optional kill action modes: `GAIN_HEARTS`, `DROP_HEART`, and `NONE`.

### Changed
- `/rs withdraw` now checks inventory space before deducting hearts by default so items are not lost when an inventory is full.
- Ghost mode now supports configurable blindness, invisibility, slowness, damage immunity, mob ignore, blocked commands, and rate-limited deny feedback.
- `/rs reload` validates config and language files before applying changes and keeps the previous settings if an error is found.
- Existing `1.0.1` config, messages, and eliminated player files automatically migrate on first start while keeping custom values.
- Heart items with `custom-model-data: 0` no longer apply custom model data tags.

### Fixed
- Fixed an item duplication issue in the Revive menu.
- Fixed an issue where hearts could be lost silently when withdrawing with a full inventory.
- Fixed an issue where players revived while offline did not receive their configured revive hearts on join.
- Fixed an issue where legitimate blindness effects were cleared on player join.
- Fixed an issue where invalid numeric inputs could corrupt player heart counts.
- Fixed an issue where hearts in the offhand failed to consume or triggered unintentionally when clicking chests and doors.
- Fixed an issue where eliminated players could trigger repeated elimination messages on death.
- Fixed sound and max-health compatibility issues on Minecraft `1.21.3` and newer.
- Fixed inventory drop counts when a killer is already at maximum hearts.

### Version notes
- Minecraft `1.21` through `1.21.11` require **Java 21**.
- Minecraft `26.1.1` through `26.4.1` require **Java 25**.
- Minecraft `1.21.2` and `26.1` are not listed because PaperMC does not provide builds for those versions.

### Upgrade notes
- Back up your `plugins/RaySteal/` folder before updating from `1.0.1`.
- Your existing `config.yml`, `messages.yml`, and `eliminated_players.yml` migrate automatically on startup and are backed up to `plugins/RaySteal/backups/`.
- Destructive admin commands now require `confirm` (`/rs reviveall confirm`, `/rs reset <player> confirm`).
