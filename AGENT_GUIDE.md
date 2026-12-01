# MedievalRealms – rules for module authors

Project: `/home/claude/MedievalRealms` — a Paper plugin (Paper API **26.1.x**, Java **25**), base package `com.medievalrealms`.
The code CANNOT be compiled in this workspace (no network, no Paper jar). So:

- Write against the real Paper 26.x / Adventure / JOML API from memory, carefully. Prefer long-stable APIs.
  Avoid NMS/CraftBukkit internals entirely. Avoid APIs you are unsure exist; pick a simpler route instead.
- Use modern names: `Particle.SMOKE`, `Particle.SPLASH`, `Particle.EXPLOSION`, `Attribute.MAX_HEALTH`
  (not GENERIC_*), `Sound.*` constants, `Registry`/`RegistryAccess` for registry lookups,
  `player.getCurrentInput()` / `PlayerInputEvent` for WASD while riding, `Mannequin` entity for player-like NPCs.
  Entity spawning: `world.spawn(loc, Clazz.class, e -> {...})`.
- When done, run the syntax checker on your package: 
  `java -cp /home/claude/tools ParseCheck /home/claude/MedievalRealms/src/main/java/com/medievalrealms/<yourpkg>`
  and fix every error. Also re-read your code once for wrong imports / missing methods.

## Ownership — do not edit files outside your area
- Your package: `src/main/java/com/medievalrealms/<yourpkg>/**`
- Your config: `src/main/resources/modules/<id>.yml` (and other resources under `src/main/resources/<yourpkg>/` if needed)
- **Never edit** `core/**`, `api/**`, `MedievalRealms.java`, `plugin.yml`, `config.yml`, `build.gradle.kts`, or other modules.
  If you truly need something from core that doesn't exist, implement a private helper inside your own package.
- Your module class MUST be `com.medievalrealms.<pkg>.<Name>Module` with constructor `public <Name>Module(MedievalRealms plugin)`,
  extending `com.medievalrealms.core.AbstractModule` (`super(plugin, "<id>")`). It is already wired in `MedievalRealms.java`.

## Core you should use (read the sources in `core/` and `api/` — they're short and documented)
- `AbstractModule`: `config()`, `data(name)` → `YamlFile`, `listen()`, `every()`, `later()`, `command(name, desc, aliases, BasicCommand)`,
  `key(name)`, `save()` (override to write your state into your YamlFiles, then call `super.save()`), `onEnable()/onDisable()`.
- `core.command.SubCommandRouter` for `/yourcmd <sub>` commands. Admin perms: `"medievalrealms.admin"`.
- `core.Text` (MiniMessage), `core.item.ItemBuilder` + `core.item.CustomItems` (register EVERY custom item with an id so
  `/realm give` works; build items with `.id("your_item")`), `core.Keys` (PDC helpers).
- `core.menu.Menu` (button GUIs), `core.menu.StorageHolder` (cargo/storage inventories), `YamlFile.itemsToBase64/itemsFromBase64`.
- Money: `MedievalRealms.get().economy()` → `EconomyService` (amounts in **copper**; `format()` for display).
- Models: `core.model.ModelBlueprint` → `DisplayModel` (ships, wagons, engines). Non-persistent entities: keep your own
  data and respawn models when chunks load / players approach. `DisplayModel.byEntity(e)` + `handle()` to find your object
  from a clicked hitbox (`PlayerInteractEntityEvent` on `Interaction`). Seats: `ModelSeat.mount(player)`.
  Model axes: +Z forward, +Y up, +X left (port). Yaw = Minecraft yaw.
- Projectiles: `core.projectile.BallisticProjectile.builder(...).launch()`, `HitTarget` + `ProjectileManager.instance().registerTarget()`.
- Combat: `core.combat.Combat.explode/damage`, `Protection.canBuild/canDamageBlock/canHurt`, `Factions` (faction strings).
  Ignore `BlockBreakEvent`s when `Protection.isTestEvent()` is true.
- Cross-module services (always optional — module may be disabled): `Services.get(X.class)` for
  `api.UnitService` (soldiers), `api.HeraldryService` (heraldry), `api.FishService` (fishing), `api.TradeService` (caravans),
  `api.ResourcePackService` (heraldry). Register yours in onEnable, `Services.unregister` in onDisable.
- Progress events: `api.RealmProgressEvent.fire(player, type, key, amount)` using the vocabulary in that file.
- `core.util.WeightedTable` for loot/random picks.

## Quality bar
- Real, working gameplay code — no TODO stubs for core features. Configurable numbers go in your module yml with comments.
- Main thread only for Bukkit calls. Cancel your own tasks via AbstractModule helpers (automatic).
- Persist everything players own (ships, wagons, units, workers, records) in your YamlFiles; restore on enable.
- Respect per-player limits from your config. Clean up entities on disable.
- Player-facing text via MiniMessage; keep messages short and medieval-flavoured.
- At the end, write `docs/<id>.md`: player guide (how to get/use features, commands, items) + admin notes + anything you were unsure
  about in the API (list exact method calls to double-check at compile time).

## v2 rules — players build every place, almost no chat commands
The owner wants: **every place that isn't a dungeon is built by players** (stalls, taverns, forges, jousting lists,
castles, roosts, kennels, stables, shipyards...). Setup and use go through **signs, books on lecterns, clickable book
menus, chest GUIs and items** — NOT chat commands. Player-facing chat commands are allowed only as a rare convenience
(and every feature must also be reachable without them). Admin-only commands (give, debug, reload) are fine.

### Stations (core/station) — the way places are founded
- Implement `core.station.StationType` and register it in onEnable: `Stations.get().register(new MyStation(...))`;
  call `Stations.get().unregister(id)` in onDisable.
- **SIGN** stations: a player writes `[Header]` on line 1 of a sign (lines 2–4 = parameters). `onCreate(player, block,
  station, lines2to4)` validates (check the structure around the sign, permissions, costs) and returns `null` to accept or
  a MiniMessage error string. Right-click → `onUse`, left-click → `onPunch`. Signs get waxed automatically.
  Override `signLines(station)` to control the 4 displayed lines; call `Stations.get().refreshSign(station)` after changes.
- **LECTERN** stations: a player writes a Book & Quill, signs it with the exact title `bookTitle()` (e.g. "Tavern Charter"),
  and right-clicks an empty lectern with it. `onCreate` gets the book's pages (plain text) as input. Right-click → `onUse`
  (the book can't be taken). Great for charters, war tables, ledgers, rule books.
- `Station` stores owner, location and a `String` data map (`get/set`) persisted by core. Keep bigger state in your own
  YamlFile keyed by `station.id()`. Look stations up with `Stations.get().at(block)`, `ofType(id)`, `ofOwner(uuid, id)`.
- Breaking the sign/lectern (or the block a sign hangs on) removes the station → `onRemove`. Explosions/pistons can't.
- Use **unique type ids** prefixed by your module (e.g. `tavern_bar`, `castle_gate`). Headers must be unique too —
  your assigned headers are listed in your task.
- "Structure" checks: when founding, scan a small area near the sign for required blocks (e.g. a stall needs a
  barrel/chest + a roof; a forge needs an anvil + blast furnace/campfire; a jousting list needs a fence line of ≥N blocks).
  Tell the player exactly what's missing.

### Book menus and text input (core/ui)
- `BookUI.builder(title).page(Component...).open(player)` with `BookUI.button(label, hover, player -> ...)` for clickable
  options. Use this as the main menu style for lecterns and NPC/station interactions (chest `Menu` is fine for items).
- `BookInput.request(player, title, instructions, pages -> ...)` gives a temporary Book & Quill for free text (names,
  prices, rules, letters) — use it instead of asking players to type in chat.

### New shared services (api/) — register yours if you own them; look others up LAZILY at use time
- `KingdomService` (kingdoms), `SeasonService` (seasons), `AnimalService` (animals), `MailService` (pigeons),
  `CastleAlarmEvent` (fired by castles, handled by soldiers). Never cache a service in onEnable — modules enable in
  order and may be disabled; call `Services.get(X.class)` when needed and degrade gracefully when absent.
- `Factions.areAllies` already treats same/allied kingdoms as allies.
- `RealmProgressEvent` vocabulary was extended (see the file) — fire the ones that belong to your feature.
- Your module is already wired in `MedievalRealms.java` and `config.yml` (`modules.<id>`). Module class names:
  kingdoms.KingdomsModule, seasons.SeasonsModule, animals.AnimalsModule, pets.PetsModule, castles.CastlesModule,
  law.LawModule, pigeons.PigeonsModule, taverns.TavernsModule, herbalism.HerbalismModule, forging.ForgingModule,
  bards.BardsModule, jousting.JoustingModule, dungeons.DungeonsModule, markets.MarketsModule.

## v3 (Lands-style) notes
- The owner now ALLOWS commands for land management: provide a `/town` (and `/kingdom`) command that opens chest
  menus (core `Menu`) like the Lands plugin's GUI, AND keep sign/book alternatives. Other places stay sign/book-based.
- New modules are loaded by class name (no wiring needed): farming.FarmingModule, wars.WarsModule, travel.TravelModule.
- Agents run ONE AT A TIME; every step must leave the project in a complete, consistent state.
