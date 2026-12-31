# ShardGenerator

**ShardGenerator** is an official addon for [**ShardMarket**](https://github.com/moterla022-del/ShardMarket) adding upgradeable passive Shard Generators with unlimited dynamic tiers, a 100% in-game visual admin editor, live countdown holograms, and 3 ways to unlock placement slots across **Minecraft 1.8.8 through 26.1.x** (**Spigot, Paper, Purpur, and Folia**).

> **Requirement:** Requires [**ShardMarket**](https://github.com/moterla022-del/ShardMarket) to run.
> **Note:** This repository hosts official documentation, default configuration previews, changelogs, release tags, and the public issue tracker. Source code and plugin binaries are not hosted here.

---

## Highlights

- **Universal Multi-Release JAR (`1.8.8` – `26.1.x`)** — Java 8 core + Java 21 native **Paper Dialog** input modals (`1.21.6+`) with automatic chat-prompt fallback on `1.8.8–1.21.5`.
- **Unlimited Dynamic Tiers (10 Curated Defaults)** — Ships with 10 balanced tiers (`Tier 1 Coal` up to `Tier 10 Celestial Beacon Core`) and lets admins add unlimited tiers (`1..N`).
- **100% In-Game Visual Editor (`/sgenadmin editor`)** — Create, edit, or delete tiers, swap block materials by clicking while holding any block, edit output/interval/storage/upgrade costs, adjust slot limits & multiplier scaling, and grab instant test items — zero YAML editing required.
- **Complete Admin Management (`/sgenadmin manage` & `/sgenadmin limits`)** — Inspect every placed generator across the server, open any player's generator in **Admin Mode** (free force-upgrade, send Shards to owner, pick up, or permanently delete), adjust any player's bonus slots, or wipe a player's generators.
- **3 Ways to Expand Placement Limits** — Permission base limits (`shardgenerator.limit.<amount>`), progressive in-game Shard upgrades (`/sgen slots`), and physical tradeable **Slot Vouchers** (`/sgenadmin givevoucher`) ready for Tebex or `/bm`.
- **Live Countdown Holograms + Multi-Provider Support** — Displays Tier, Stored Shards + progress bar, live next-drop countdown (`Next drop: 12s (+38)`), and Owner. Defaults to **Built-in** (PacketEvents virtual or lightweight built-in fallback), and hot-switches anytime to **DecentHolograms** or **FancyHolograms** via `/sgenadmin hologram <provider>` or `config.yml`.
- **Zero-Lag Architecture** — Async SQLite WAL / MySQL write-behind batching, zero `PlayerMoveEvent` listeners, explosion/piston/non-owner grief protection, and optional `ShardMarket` rank & global booster scaling.

---

## Documentation

- [Complete Config & AI Assistant Guide (`AI_GUIDE.md`)](AI_GUIDE.md)
- [Default `config.yml`](configs/config.yml) & [Default `messages.yml`](configs/messages.yml)
- [Changelog (`CHANGELOG.md`)](CHANGELOG.md)

---

## Compatibility

| Platform | Versions | Status |
| :--- | :--- | :--- |
| Spigot / PaperSpigot | `1.8.8` – `1.21.x` | Supported |
| Paper / Purpur | `1.13` – `26.1.x` | Supported (Native Dialog Inputs on `1.21.6+`) |
| Folia | `1.20.x` – `26.1.x` | Fully Region-Safe |

**Required:** `ShardMarket`  
**Optional:** `PacketEvents`, `PlaceholderAPI`, `DecentHolograms`, `FancyHolograms`, `WorldGuard`
