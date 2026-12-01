# MedievalRealms

A Paper plugin (Minecraft 26.3, Java 25) with ships and naval cannons, caravans and trade, soldiers you command,
worker villagers, a fishing overhaul with weights and trophies, heraldry with uploaded banner art, siege engines,
medieval weapons, and notice-board contracts. Version 2 adds horse and dog breeding, castles with working gates,
troop posts and a war table, kingdoms and nobility, law and bounties, taverns and brewing, blacksmith forging,
seasons and festivals, and player market stalls. No other plugins required; Vault is optional.

**Players build every place except dungeons.** Shops, taverns, forges, stables, castles and the rest are founded by
writing a header like `[Stall]` on line 1 of a sign, or by putting a signed book with a set title (e.g. `Royal Charter`)
on a lectern. Menus open as clickable books, and text is entered in a Book & Quill, so players rarely need chat commands.

## Build

You need a Java 25 JDK, or internet access so Gradle can download one automatically.

```
./gradlew build          # macOS / Linux
gradlew.bat build        # Windows
```

The single installable plugin jar appears in `build/libs/MedievalRealms-2.0.0.jar`. Drop that file in your Paper server's `plugins/` folder.

This build targets Paper 26.3. If you use a different Minecraft version, update `paperVersion` in `gradle.properties`
and `api-version` in `src/main/resources/plugin.yml` to match.

> This code was written without being compiled (the machine it was written on had no access to the Paper
> libraries). Expect a round of compile fixes on the first build. Paste the errors back and they'll get fixed.

## First start

1. Start the server once. Configs appear in `plugins/MedievalRealms/` (`config.yml` + `modules/*.yml`).
2. **Restart once more** so the heraldry datapack (custom banner pattern slots) loads. See `docs/heraldry.md`.
3. If you want uploaded banner art, open the resource-pack port (default in `modules/heraldry.yml`) or set an
   external pack URL.
4. Players can now found shipyards, trading posts, cartwrights and fishmongers with signs (see the docs). The old admin
   NPC commands still work if you want server-run ones: `/ship shipwright`, `/caravan cartwright`,
   `/post create <id> <name>`, `/fish fishmonger`, `/siege engineer`, `/contracts board create`. Players can also found `[Siege Workshop]` and `[Notice Board]` signs.

## Features → docs

| Feature | Command | Guide |
|---|---|---|
| Ships, cannons, pirates | `/ship` | `docs/ships.md` |
| Caravans, trading posts, teamsters | `/caravan`, `/post` | `docs/caravans.md` |
| Soldiers, command baton, bandit camps | `/army` | `docs/soldiers.md` |
| Worker villagers | `/workers` | `docs/workers.md` |
| Fishing | `/fish` | `docs/fishing.md` |
| Heraldry & banner uploads | `/heraldry` | `docs/heraldry.md` |
| Siege engines | `/siege` | `docs/siege.md` |
| Medieval weapons | (crafting) | `docs/weapons.md` |
| Notice-board contracts | `/contracts` | `docs/contracts.md` |
| Horse & dog breeding (stables, kennels, stud book) | signs | `docs/animals.md` |
| Pets & falconry | `[Mews]`, `[Pet Shop]` signs | `docs/pets.md` |
| Castles: gates, drawbridges, alarm bells, murder holes | signs | `docs/castles.md` |
| Troop posts, patrols, war table, saved arrangements | signs + lectern | `docs/soldiers.md` |
| Wars: declarations, war points, capture banners, tribute, combat tag | `/war`, lectern | `docs/wars.md` |
| Kingdoms, towns, plots, claim flags, nobility | `/town`, `/kingdom`, signs + lectern | `docs/kingdoms.md` |
| Law, bounties, gaols | signs + lectern | `docs/law.md` |
| Carrier pigeons & letters | `[Roost]` sign | `docs/pigeons.md` |
| Taverns & brewing | signs | `docs/taverns.md` |
| Herbalism & medicine | signs | `docs/herbalism.md` |
| Blacksmith forging | sign + lectern | `docs/forging.md` |
| Bards, instruments & songs | `[Stage]` sign + lectern | `docs/bards.md` |
| Seasons & festivals | signs | `docs/seasons.md` |
| Jousting tournaments & wagers | `[Lists]` sign | `docs/jousting.md` |
| Dungeons & ruins (generated), treasure maps | `/dungeon` (admin) | `docs/dungeons.md` |
| Player market stalls | signs + lectern | `docs/markets.md` |
| Selling to the Crown (fair prices, Sell Crate) and hired town traders | `/sell`, `/worth`, `/traders`, `[Traders]` sign | `docs/trade.md` |
| Sidebar HUD: purse, playtime, town, kingdom, land underfoot, season, time, war | `/hud` | `docs/hud.md` |
| Travel: town spawns, waystones, signposts; BlueMap/Dynmap/squaremap markers | `/tspawn`, `/tsetspawn`, `[Waystone]`, `[Signpost]` signs | `docs/travel.md` |
| Advanced farming: 36 crops, fruit trees, soil fertility & rotation, seasons/frost/greenhouses, scythe, mill, press, drying rack, foods | `[Mill]`, `[Press]`, `[Drying Rack]` signs, Farmer's Almanac, `/farm` | `docs/farming.md` |
| Achievements (advancement tab), story questline "The Rise of a Realm", daily/weekly bounties, chat titles | Quest Journal item, "Quest Board" lectern, `/achievements`, `/quests`, `/titles` | `docs/quests.md` |
| 28 custom enchantments (tomes, anvil combining, enchanting-table bonus, loot) | `[Arcanist]` sign, anvil, `/cenchant` (admin) | `docs/enchants.md` |
| Admin / economy | `/realm` | below |


`/realm give <player> <item_id> [amount]` gives any custom item (tab-complete lists them all).
`/realm balance`, `/realm pay`, `/realm modules`, `/realm save`.

Turn whole features off under `modules:` in `config.yml`. Money is copper/silver/gold coin items, or your
existing economy via Vault (`economy.mode`). Block damage from cannons/siege is **off** by default
(`combat.block-damage`) and always respects land-claim plugins.

## Project layout

- `core/` shared systems: modules, config/data files, commands, menus, coins/Vault, movable display models,
  projectile physics, protection/factions.
- `api/` interfaces modules use to talk to each other (units, heraldry, fish, trade, resource pack, progress events).
- One package per feature module.
- Not compatible with Folia (uses the standard scheduler).
