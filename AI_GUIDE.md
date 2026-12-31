# ShardGenerator Configuration & AI Assistant Guide

**ShardGenerator** is an official commercial addon for **ShardMarket** (`1.8.8` – `26.1.x` across Spigot, Paper, Purpur, and Folia). It strictly requires **ShardMarket** and lets players place upgradeable passive Shard Generators with unlimited dynamic tiers, floating holograms, a 100% in-game visual admin editor, and 3 ways to expand generator limits.

---

## Commands & Permissions

### Player Commands
| Command | Aliases | Permission | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/shardgen` | `/sgen`, `/sg`, `/shardgenerator` | `shardgenerator.use` | `true` | Open your Shard Generators hub GUI (remote collect, teleport, `+1 Slot` upgrade). |
| `/shardgen slots [buy]` | `/sgen slots` | `shardgenerator.use` | `true` | Check placement limits or buy `+1 Permanent Generator Slot` with Shards. |
| `/shardgen info` / `help` | `/sgen info` | `shardgenerator.use` | `true` | Show plugin status and command directory. |

### Admin Commands (`shardgenerator.admin`, default `op`)
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/shardgenadmin editor` | `/sgenadmin editor`, `/sgadmin` | Open the 100% In-Game Visual Editor GUI (create/edit/delete unlimited tiers, swap blocks, edit prices/rates/limits, get instant test items). |
| `/shardgenadmin manage` | `/sgenadmin manage` | Open the All Placed Generators Manager GUI (inspect every generator server-wide, open in Admin Mode, teleport, or permanently delete). |
| `/shardgenadmin limits` | `/sgenadmin limits` | Open the Player Limits & Owners GUI (edit any player's bonus slots or wipe all their generators). |
| `/shardgenadmin hologram <builtin\|decentholograms\|fancyholograms>` | `/sgenadmin holo` | Live-switch the hologram provider between Built-in (default), DecentHolograms, or FancyHolograms. |
| `/shardgenadmin deleteall <player>` | `/sgenadmin wipe` | Permanently delete all placed generators belonging to a player. |
| `/shardgenadmin give <player> <tier> [amount]` | `/sgenadmin give` | Give a player verified Tier `1..N` generator item(s). |
| `/shardgenadmin givevoucher <player> <slots> [amount]` | `/sgenadmin givevoucher` | Give tradeable physical `+N Generator Slot` voucher item(s) (great for Tebex or `/bm`!). |
| `/shardgenadmin setlimit <player> <bonusSlots>` | `/sgenadmin setlimit` | Set a player's exact permanent bonus generator slots. |
| `/shardgenadmin list` | `/sgenadmin list` | List all configured generator tiers and stats. |
| `/shardgenadmin info` | `/sgenadmin info` | View runtime diagnostics, storage, hologram renderer, and input adapter. |
| `/shardgenadmin reload` | `/sgenadmin reload` | Reload `config.yml`, `messages.yml`, tiers, and hologram settings. |

### Placement Limit Permissions
- `shardgenerator.limit.<amount>` — Sets the player's base generator limit (e.g. `shardgenerator.limit.5` for VIP, `shardgenerator.limit.10` for MVP).
- **Total Player Limit** = `basePermissionLimit + purchasedBonusSlots`.

---

## PlaceholderAPI Placeholders

| Placeholder | Example | Description |
| :--- | :--- | :--- |
| `%shardgenerator_placed%` | `3` | Number of generators the player currently has placed. |
| `%shardgenerator_limit%` | `8` | Total placement limit (`base + bonus`). |
| `%shardgenerator_bonus_slots%` | `5` | Permanent bonus slots unlocked via Shard upgrades or Slot Vouchers. |
| `%shardgenerator_stored_total%` | `1450` | Total uncollected Shards currently stored across all the player's generators. |

---

## `config.yml` Reference

- `storage.type`: `SQLITE` (default WAL mode) or `MYSQL`.
- `limits.default-base-limit`: Default base generator limit (`3`).
- `limits.max-bonus-slots`: Cap on bonus slots from Shard upgrades and vouchers (`25`).
- `limits.slot-upgrade`: `{ enabled: true, base-price: 1000, price-multiplier: 1.5 }`.
- `generation.use-shardmarket-multiplier`: Scales online players' passive output with `ShardMarketAPI.getMultiplier(player)`.
- `holograms`: `{ enabled: true, view-distance-blocks: 24, offset-y: 1.65, scale: 0.72 }`. Uses PacketEvents virtual holograms when installed, or a lightweight built-in fallback without PacketEvents.
- `tiers.<id>`: Unlimited dynamic tiers (`1..N`) with `material`, `display-name`, `shards-per-interval`, `interval-seconds`, `max-storage`, and `upgrade-cost` (`0` = max tier).
