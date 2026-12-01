# Changelog

## 3.0.0 — Achievements, quests & enchants

- New `quests` module (`modules.quests`, settings and all content in `modules/quests.yml`). See `docs/quests.md`.
  - **54 achievements** across every feature (towns, kingdoms, castles, jousting, dungeons, ships, trade, forging,
    taverns, farming, pets, war, sieges...), driven by RealmProgressEvents, vanilla events and state polls. Shown as
    real advancement toasts in a "MedievalRealms" advancement tab (task/goal/challenge frames, loaded at runtime);
    falls back to a title + chat line. Rewards: coins, xp, items, titles. `/achievements` chest GUI with progress bars.
  - **Story questline "The Rise of a Realm"**: 14 chapters from commoner to crown, objectives tracked automatically,
    "any of" chapters, chapters of disabled modules skipped. Quest Journal item (given on first join, `/quests`).
  - **Bounties**: daily (3) and weekly (2) bounties - gather, slay, deliver - with scaled coin rewards, posted on
    "Quest Board" lecterns (signed book titled `Quest Board`); deliveries handed in at the board.
  - **Titles** shown before your name in chat; choose with `/titles`.
- New `enchants` module (`modules.enchants`, `modules/enchants.yml`). See `docs/enchants.md`.
  - **28 custom enchantments** stored as item data with lore and glint: Lifesteal, Cleave, Bleed, Venom, Frostbite,
    Blessed, Executioner, Berserk, Vampiric, Thorns of Briar, Featherstep, Swiftness, Vitality, Guardian, Lumberjack,
    Vein Miner, Smelting Touch, Excavator, Harvester, Telekinesis, Magnet, Owl's Sight, Aqua Lungs, Archer's Volley,
    Explosive Arrows, Grappling, Soulbound, Wisdom. Rarity, max level, item types and conflicts per enchantment.
  - Sources: bonus roll at the enchanting table, tomes in vanilla loot chests, dungeon clears/bosses, masterwork
    forging, `[Arcanist]` sign shop (needs an enchanting table + bookshelves). Anvil applies tomes and combines equal
    levels into the next level. Block-breaking enchantments respect protection and cap blocks per use.
  - Admin: `/cenchant give|apply|remove|list|reload`; tomes are CustomItems (`cenchant_book`, `cenchant_book_<id>`)
    usable in dungeon loot tables as `custom:cenchant_book`.

## 3.0.0 — Advanced farming

- New `farming` module (`modules.farming` in config.yml, settings in `modules/farming.yml`). See `docs/farming.md`.
- **36 new crops**: barley, oats, rye, rice (paddy, needs water beside it), flax, hemp, cotton, hops and grapes (trellis,
  need a fence), cabbage, turnip, mustard, woad, onion, leek, peas, broad beans, lentils, lettuce, spinach, parsnip,
  radish, squash, cucumber, tomato, peppers, strawberries, blueberries, raspberries (bushes that regrow), saffron,
  madder, and apple, pear, cherry, plum and olive trees (saplings grow into small fruit trees; fruit hangs as displays
  and is picked by right-click). Growth stages use vanilla crop blocks; ripe crops can show a small ItemDisplay overlay.
- Growth runs on a bounded scheduled task (time-based, round robin, catch-up cap for unloaded chunks); vanilla random
  growth of tracked crops is cancelled. Crops are persisted in `data/farming/crops.yml` and cleaned up on breaking,
  farmland breaking, physics, water flow, explosions and pistons (pistons are blocked).
- Seasons (seasons module) set a per-crop growth rate; frost can kill tender crops in winter; glass overhead makes a
  greenhouse. Biome temperature ranges and water needs (dry farmland slows or stops thirsty crops).
- **Soil**: per-farmland fertility drained by harvests (legumes restore it), crop-rotation bonus / monoculture penalty,
  fallow recovery, compost (from full composters) and manure (shovel on livestock). Vanilla wheat/carrots/potatoes/
  beetroots also use fertility. Read it with a Soil Probe or sneak + right-click with a hoe.
- Tools: Scythe (3x3 reaping with auto-replant), Seed Bag (sow 3x3), Watering Can, Soil Probe, Farmer's Almanac (book guide).
- Stations: `[Mill]` (`farming_mill`, counted by town production) grinds grain to flour, `[Press]` makes must, juice and
  olive oil, `[Drying Rack]` makes malt, dried hops, raisins, saffron threads, dyes and string.
- 24 crafted foods (breads, stews, soups, pies, salads, rice dishes) with bonus nourishment and effects; juices and oil.
- Seeds from grass by biome, saplings from leaves, wandering traders, and Seed Packets in loot chests.
- `/farm` (guide; admin `give`, `ripen`, `info`, `reload`).

## 3.0.0 — Travel & web maps

- New `travel` module (`modules.travel` in config.yml, settings in `modules/travel.yml`). See `docs/travel.md`.
- **Town spawns.** `/tspawn [town]` (alias `/townspawn`) travels to your town's spawn, or another town's when its
  `teleport` flag welcomes you; `/tsetspawn` (set-spawn role flag, inside your own claims) moves it. The spawn is
  stored on the town (`travel-spawn` extra); towns that never set one use the kingdoms module's spawn. 5s warmup
  (moving or being hurt cancels it), 60s cooldown, fares (own town free by default, visits 200 copper paid into the
  visited town's chest).
- **Signposts.** A `[Signpost]` sign lists every town you may travel to (line 2 can fix one town); sneak + right-click
  inside your own town sets its spawn. Every travel feature works without commands.
- **Waystones.** A `[Waystone]` sign on/above/against a lodestone raises a named waystone (line 2 name, line 3
  public/town/private). Owned by the builder, or by the town inside its claims (set-spawn flag). Walk near one to
  discover it; right-click to see a book of discovered waystones with fares (coins by distance, XP levels, or both;
  optional cross-world). Managers rename and change access from the book. Floating name and particles; only the owner
  or the town's managers can break the sign or lodestone (breaking either unregisters it); explosions and pistons
  can't touch it. Build cost and per-player/per-town limits.
- War rules for every journey: no travel while combat-tagged, never into enemy towns, and (configurable) no visitors
  into towns fighting an active war.
- **Web maps.** BlueMap, Dynmap and squaremap (reflection only, no new dependencies; soft-depends added) show town
  claims as outlines coloured by the kingdom's heraldry banner, town and kingdom labels, camps, waystones and towns at
  war, each in its own toggleable layer. Redrawn every 5 minutes and soon after claims, towns, wars or waystones
  change. `/travel maps` (admin) redraws now; `/travel waystones` lists all waystones.

## 3.0.0 — Sidebar HUD

- New `hud` module (`modules.hud` in config.yml, settings in `modules/hud.yml`). See `docs/hud.md`.
- A sidebar scroll on the right of the screen showing the purse (coins or Vault), the town chest (members), playtime,
  town and role, kingdom and rank, whose land you stand on (wilderness, camp, town, plot owner/tenant; green yours,
  red enemy), season and day, today's festival, world day and time of day, war status, combat tag and players online.
- Line order, formats and title are configurable; lines of disabled modules hide themselves. No red numbers, and
  only changed lines are re-sent (no flicker). Refreshes every 30 ticks by default.
- `/hud [on|off]` (alias `/sidebar`) toggles it per player, remembered across restarts; default on.
  Permission `medievalrealms.hud` (default true). Can be turned off per world (`disabled-worlds`).
- Name tags keep working: the main scoreboard's teams (kingdom title prefixes etc.) are mirrored onto each player's
  private HUD scoreboard; if another plugin already gave a player a scoreboard, the HUD is added to that one instead.

## 3.0.0 — Selling & traders

- New `trade` module (`modules.trade` in config.yml, settings in `modules/trade.yml`). See `docs/trade.md`.
- **Sell to the Crown.** `/sell` opens a Sell Crate (drop goods in, close to sell; unsellable goods come back),
  `/sell hand`, `/sell all` (skips the hotbar; asks for a click above 2000 copper), `/sell <item>`, plus `/sellall`
  and `/sellhand`. `/worth [item]` shows the price. ~220 vanilla items priced in trade.yml (anchored on the caravan
  goods catalogue); anything unlisted, renamed, enchanted, damaged or plugin-tagged (coins, fish, deeds) is never bought.
- Fair prices: full price for the first 256 of a material per player per day, then 0.75x for every further 256,
  floored at 0.25x; daily reset at midnight. Season multipliers for crops (seasons module), 5% sale tax (optionally
  paid into the chest of the town you stand in), optional daily cap, creative players refused, sales log in
  `data/trade/sales.log`. Fires `server_sale` progress events.
- **Town traders.** Towns get trader slots by level (Hamlet 0, Village 1, Town 2, City 3, Capital 5). Members with the
  `withdraw` role flag (or the lord) open `/traders` or a `[Traders]` sign, pick one of 14 trades (lumberjack, miner,
  stonemason, farmer, fisherman, butcher, glazier, leatherworker, weaver, herbalist, scribe, weaponsmith, armourer,
  alchemist), pay the fee from the town chest and the trader sets up shop where they stand (inside the town).
- Traders are invulnerable, still villagers with a coin shop (chest GUI, pages, buy and "goods wanted" tabs; shift
  trades 8 lots). Stock restocks daily; 25% of sales go to the town chest; optional daily wage (default 0).
  Sneak + right-click (managers) to move or dismiss (25% refund). Traders over the slot count, of ruined towns or
  unpaid shut shop; traders whose town is gone or whose land is lost are dismissed. Admins can place always-open
  Crown traders (`/traders admin place <type>`).

## 3.0.0 — Block-built ships

- Ships: **build your own ship from blocks.** Build a hull floating on water (any shape, joined blocks, not touching
  the shore or sea floor), add wool/banner sails, Ship's Cannons, stairs for seats and chests for cargo, then place a
  `[Helm]` sign facing the bow. Right-click it for the helm book (survey with stats and problems, Set sail, Turn bow,
  Rename). On launch the blocks become a sailing display model; mooring (left-click at the helm or `/ship dock`) turns
  her back into real blocks, snapped to the nearest compass heading with block states rotated.
- Limits in `custom.limits`: 30–600 blocks by default, tiers via `medievalrealms.ships.size.<n>` (1000, 1500), max
  1500 for admins; 48 long, 16 wide, 32 high, draft 4, min 6 sail blocks, 24 guns, 12 seats, 600 display parts.
- Physics from the blocks: top speed from sail share and mass, acceleration from mass, turning from length; draft
  from the keel depth; hull/sail HP from block counts. Uses the existing wind, helm, ramming, ship collisions,
  pirates, chunk tickets and sinking.
- Guns: the new **Ship's Cannon** item (tagged dispenser; shipwright shop and recipe) becomes a gun facing port,
  starboard, bow or stern, with a gunner's seat behind it; same crosshair aiming and ammo rules as deed ships.
  Shot and powder come from the gunner, then any chest, barrel or cannon aboard (`custom.cannons.require-cannon-item`).
- Cargo: container contents sail with the ship; chests, barrels, shulker boxes and dispensers open at sea via
  hitboxes. Sign text and banner patterns are restored on mooring.
- Damage knocks blocks off the model (near the impact; chain shot strips sails), repairs put them back; blocks still
  missing at mooring are lost. Sinking drops some of the goods.
- Performance: enclosed blocks are culled and identical block runs merged into stretched displays.
- Safety: launch needs build rights in every column; claimed waters block mooring. Data saved immediately after
  launch/mooring; launch and mooring sites are remembered until the world saves, and a rolled-back world after a crash
  is detected at startup so blocks are never duplicated or lost. Hand-built ships that fail to load stay in the file.
- `/ship info` shows blocks and chests for hand-built ships; `/ship store` refuses them (moor instead).

## 3.0.0 — Wagons

- Caravans: **drive from the bench.** Sit on the driver's bench of a hitched merchant or covered wagon and steer with
  WASD (W faster, S slower then a slow reverse, A/D turn around the rear wheels, Space brakes). The team (a pair for the
  covered wagon, side by side either side of a new draught pole) walks in front of the wagon, held in harness with AI
  off and restored when the driver gets down (`/realm dismount`), on unhitching, teamster hire, shutdown, or after a
  crash (PDC mark). Speed comes from the animals (animals-module breed speed or movement speed, stamina, spare power),
  cargo load and train length; HUD on the action bar. New `driving.*` config and per-type `drive-speed`.
  Riding the animal still works as before; climbing from the animal to the bench is one click.
- Caravans: **bigger wagons.** All models, hitboxes and footprints scaled ×1.5 (`wagons.scale`, per-type `scale`).
  Terrain samples the real wheel track; the step ramp grows with wheel size (gentler, earlier climb for big wheels, the
  45° max-plus clipping fix kept for small ones); body collision sampling is denser so nothing slips between samples.
  Saved wagons are re-settled onto their new wheels when their model first spawns.
- Caravans: **more cargo.** New `slots` key (handcart 18, merchant wagon 27, covered wagon 54 = double chest), defaults
  taken from the jar so old configs get it too. Saved cargo keeps its slots; if a hold ever shrinks, extra stacks are
  kept as saved overflow and moved back in when there is room — nothing is lost.
- Caravans: **passengers.** Covered wagon has 6 bench seats inside, merchant wagon a second place on the bench,
  handcart a seat in the bed. Right-click a wagon's side (or the bench when the driver's place is taken) to sit in the
  nearest free seat. Only owners/admins take the driver's bench; `general.passenger-access` (ANYONE/OWNER).
- Caravans: route recording from the bench records where the team walks; deed lore shows slots and seats.

## 3.0.0 — Bug fixes

### Dungeons: monsters not spawning (lighting)
- Root cause: vanilla monster spawners only spawn at block light 0 (and at night on the surface). Dungeon rooms held
  hanging lanterns, torches, lit candles and campfires, and the watchtower/keep spawners stand in daylight, so most
  spawners never fired.
- New plugin-driven spawner pulse (`DungeonsModule.pulseSpawners`, every second): each live dungeon spawner with a
  non-spectator player in `spawners.player-range` spawns its themed mob (same kits as vanilla spawner mobs) on a free spot
  within 3 blocks, regardless of light. Uses the existing delay / spawn-count / max-nearby settings; the vanilla spawner
  still works in the dark and both share the max-nearby cap. Toggle: `spawners.ignore-light` (default true).
- Atmosphere: rooms that hold a spawner get no torches or lantern and their candles are unlit; other rooms get fewer
  torches (1 in 8 wall spots instead of 1 in 5). Wyrm's Lair spider dens stay dark (only the antechamber is lit).
- Wave mobs whose spawn corner is blocked by decoration (chest, barrel, bookshelf...) now spawn on a nearby free spot
  instead of being skipped.

### Fishing: message in a bottle led to nothing
- Root cause: reading the bottle only stored coordinates; nothing was placed in the world. The reward appeared only if a
  block was broken *with a shovel* within 3 blocks (3D) of the stored spot, and that spot was taken from a heightmap that
  stops on tree trunks, so it was often up in a tree.
- Reading the bottle now buries a real, filled treasure chest one block under the ground at the mark (walks down past
  logs/leaves/fences/cacti, skips other players' claims). The chest is tagged with the map's spot id and persists in the
  world.
- Opening that chest claims the treasure (removes the map). Digging near the mark with a shovel points at the chest.
  Old maps (from before this fix) still unearth a chest where you dig.
- Map lore and chat now give X / Y / Z of the chest and say it is one block under the named ground block.
- Holding the treasure map no longer stops you from opening the chest.

### Caravans: wagons clipping on slopes and steps
- Root cause: each wheel sampled the ground at a single point, so a wheel jumped a whole block in one physics step: going
  up the wheels sank into the step's face, going down the front dropped, the bed snagged the edge and the wagon stuck.
- Wheel height is now a max-plus blend of the ground under the wheel and up to 1 block ahead and behind (45° virtual
  ramp), so wagons roll smoothly up and down 1-block steps, pitch follows gradually, and wheels never sit below the ground
  directly under them. Steps over `hitching.max-step` and body collisions are still blocked as before.

### Siege engines and ship cannons: shots not landing on the crosshair
- Root cause: the barrel simply copied the operator's look pitch/yaw, so the ballistic arc dropped short of (or flew over)
  the crosshair, and the muzzle/eye offset was ignored.
- Siege engines (trebuchet, ballista, cannon): raycast from the operator's eye to the block under the crosshair, yaw from
  the aim pivot, and the flat (low) arc solved from the real launch point (muzzle, or the trebuchet sling at release)
  with the engine's speed, ammo multiplier, gravity and drag. HUD shows "(target out of reach)" when no arc reaches.
- Ship cannons: same crosshair raycast + ballistic solve from the muzzle (ship velocity included), converted into the
  hull's local frame so ship pitch/roll is compensated.
- Both show the predicted impact point (particles, only to the gunner) simulated with the projectile's own physics.
  Falls back to the old look-direction aim when the crosshair points at the sky.

### Other
- Pets: pheasant coveys spawned at the centre spot's height and suffocated in walls on slopes (seen in the log); every bird
  now stands on its own column's surface (skipped if the spot is not open).
- Kingdoms: `/town create <name>` failing with the coin economy (log: run 4 times in a row) — the founding cost (2500
  copper) must be carried as coins and creative mode gives none. The error now also shows how much the player carries.
- Core stations: registering a station type whose id, sign header or book title collides with another now logs a warning
  instead of silently shadowing it.
- The `ConcurrentModificationException` in `animals.StaminaManager.tickRest` from the log was already fixed in this source
  (iterates a key snapshot).
