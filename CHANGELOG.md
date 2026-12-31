# Changelog

## v1.0.0

Initial public release of **ShardGenerator** (Official ShardMarket Addon).

### Highlights
- **Universal Multi-Release JAR (`1.8.8` – `26.1.x`)**: Java 8 core + Java 21 Paper Native Dialog text-input module (`1.21.6+`), supporting Spigot, Paper, Purpur, and Folia.
- **Unlimited Dynamic Tiers**: 10 balanced default tiers (`Coal` through `Celestial Beacon Core`) with cross-version block material mapping and live hot-reloading.
- **100% In-Game Visual Editor (`/sgenadmin editor`)**: Create/edit/delete tiers, click-with-block material swaps, live limit/economy settings, and instant test items.
- **Admin Mode & Server-Wide Manager (`/sgenadmin manage`, `/sgenadmin limits`)**: Dedicated Admin Mode when OPs open another player's generator, plus server-wide placed-generator inspector, teleport, force-upgrade, bonus-slot editor, and deletion tools.
- **3-Way Limit Expansion**: Permission limits (`shardgenerator.limit.<amount>`), progressive Shard slot upgrades (`/sgen slots`), and cryptographically signed physical Slot Vouchers (`/sgenadmin givevoucher`).
- **Live Countdown Holograms & Multi-Provider Support**: Shows live next-drop countdown, stored Shards bar, tier, and owner. Defaults to Built-in (PacketEvents virtual or lightweight fallback), with live hot-switching to **DecentHolograms** or **FancyHolograms**.
- **Async Storage & Placeholders**: SQLite WAL & MySQL write-behind batching, zero `PlayerMoveEvent` listeners, and `%shardgenerator_*%` PlaceholderAPI placeholders.
