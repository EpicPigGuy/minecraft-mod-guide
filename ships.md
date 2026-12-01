# Ships & Naval Combat (`ships`)

**New in 3.0: build your own ship out of blocks** (see *Building your own ship* below). The original
deed ships are still available. Ships are models made of vanilla blocks shown as display entities, so they sail smoothly,
turn to any angle and rock on the waves. Crew sit at **stations**: the helm, the guns and passenger seats.
Players don't walk on the deck.

Package `com.medievalrealms.ships`, config `modules/ships.yml`, data `data/ships/ships.yml`.

## Player guide

### Building your own ship (hand-built ships)
You can build a ship out of ordinary blocks, any shape you like, and sail it. The ready-made deed ships
below still exist as an option.

1. **Build the hull floating on water.** Every block of the ship must be joined face-to-face to the rest.
   The hull may not touch the shore or the sea floor: if any block touches dirt, sand, gravel, clay or natural
   stone the ship counts as aground. Build out on open water (scaffold from a boat or a temporary pier and
   remove the pier before launching: anything touching the hull is part of the ship).
2. **Sails:** wool or banners. You need at least 6 (config). More sail for her size = faster.
3. **Guns:** place **Ship's Cannons** (a special dispenser: buy one from a shipwright or craft
   iron-iron-iron / gunpowder-dispenser-gunpowder / planks x3) on deck with the face pointing out over the
   side, the bow or the stern. Leave the block behind each cannon free: that is where the gunner sits.
   Load shot and powder into the cannon itself or into any chest or barrel aboard.
4. **Seats:** stairs (right way up, two blocks of air above) become crew seats. The helm and every gun have
   their own seat.
5. **Chests, barrels, shulker boxes, furnaces...** can be built in. Their contents sail with her. At sea,
   right-click a chest, barrel, shulker box or dispenser to open it (up to 24 per ship); other containers
   (furnaces, hoppers, lecterns...) keep their contents but stay shut until you moor.
6. **Helm:** stand where the helmsman should be, **face the bow** and place a sign on the hull with
   `[Helm]` on the first line (line 2: her name, optional). The way you face is forward. You get a survey
   at once.
7. **Right-click the [Helm] sign** to open the helm book: blocks used and your limit, sails, guns, seats,
   top speed, turning, and what's wrong if she isn't seaworthy (the problem block is marked with flames).
   `[Turn bow]` changes which way is forward, `[Rename]` names her, **`[Set sail]`** launches her.
8. On launch the blocks disappear from the world and the ship becomes a moving model. You're put at the
   helm; friends standing on deck are seated. Sailing, steering, wind, guns, damage and sinking work like
   the deed ships (below).
9. **Mooring:** at the helm, **left-click** (or `/ship dock`) and choose *Drop anchor & moor*. She must be
   almost stopped. She snaps to the nearest compass heading and turns back into real blocks where she lies,
   with all her chests' contents. Everything she would occupy must be water or air. The [Helm] sign works
   again for the next voyage.

**Limits** (defaults, see `custom.limits`): 30-600 blocks (more with the permissions
`medievalrealms.ships.size.1000` / `.1500`; admins 1500), 48 long, 16 wide, 32 high, keel at most 4 below
the surface, at most 24 guns, 12 stair seats.

**Speed and handling:** top speed rises with the share of sail blocks (full at 18%) and falls slowly with
size; acceleration drops with size; long ships turn slower. Hull HP = 40 + 1 per block, sail HP = 4 per
sail block.

**Damage:** hits knock blocks off the model (near where the shot landed; chain shot strips sails). Up to
30% of the hull and 70% of the sails can be shot away before she sinks. Patch her with planks or a repair
kit and the blocks come back. **Blocks still missing when you moor are lost.** If she sinks, the ship is
gone; some of her goods float up.

**What is kept:** block states (stairs, doors, logs, fences, beds... are turned correctly when she moors on a
different heading), container contents, sign text, banner patterns. **Not kept:** player-head skins,
decorated-pot sherds, beehive bees, item frames/armor stands/paintings (entities are not part of the ship and
stay where they were), container custom names. Water inside the hull below the water line is kept out when
she moors. While sailing, signs (and other block-entity blocks) may look blank or be invisible: only the
display, not the block, is affected.

Only the owner, players she trusts (`/ship trust` while afloat) and admins can set sail, moor or open her
containers. You need build rights (land claims) for every block column to launch or moor.

### Getting a ship
1. Find a **Shipwright** (a fisherman villager an admin has placed) and right-click him.
2. Buy a **Ship Deed**: Rowboat, Sloop, Caravel or Galleon. He also sells shot, gunpowder and repair kits,
   and does full paid repairs for your ships moored within 40 blocks of him.
3. Stand on the shore, face open water and **right-click the water with the deed**. The ship is launched
   with her stern at the spot you clicked, facing the way you look. She needs enough open, deep water
   (the message tells you how much). There is a per-player limit on ships afloat (default 3).

| Class   | Guns | Seats (+helm) | Hold     | Notes                         |
|---------|------|---------------|----------|-------------------------------|
| Rowboat | 0    | 1             | none     | Rowed: W/S row, needs no wind |
| Sloop   | 2    | 2             | 9 slots  | Fast and nimble               |
| Caravel | 4    | 4             | 27 slots | Three masts, stern castle     |
| Galleon | 10   | 6             | 54 slots | Slow, tough, heavily armed    |

### Boarding and sailing
- **Right-click a station** (helm, gun, seat) to sit there. Only the owner and trusted players can board.
  Right-clicking the hull from the water puts you at the helm or the first free seat. You can switch
  stations by right-clicking another one while seated.
- Use `/realm dismount` to leave your seat. If land is close you're put ashore, otherwise you end up in the water
  beside the hull.
- At the **helm**: `W`/`S` raise or lower sail (Anchored -> Half -> Full), `A`/`D` steer. Ships turn
  slowly when they're barely moving. If everyone leaves the ship, the crew drops anchor.
- **Wind**: there is one wind for the whole server and it shifts slowly. A beam or broad reach (wind
  from the side or quarter) is fastest, running before the wind is good, and heading straight into the
  wind is very slow. The helm's action bar shows speed in knots, sail setting, a wind arrow (relative to
  your bow: up means wind from astern), how good your angle is, and hull/sail %.
- Running aground stops the ship and damages the hull according to speed. Ramming other ships pushes
  you apart and damages both (the rammed ship takes more).
- Ships rock more in rain and thunderstorms, lean when turning and heel in strong wind.

### Guns
- Sit at a gun and **aim with the mouse**: the barrel follows within its broadside arc. **Left-click to fire.**
- Each shot uses one shot item plus gunpowder (default 1), taken from your inventory first and then from
  the ship's hold. Hold the type you want in your main hand, otherwise the last type used (or whatever
  you have) is loaded.
  - **Round Shot**: smashes hulls. Explodes on terrain (blocks break only if the server allows block damage
    and you're allowed to build there).
  - **Chain Shot**: shreds sails. Damaged sails lower top speed.
  - **Grapeshot**: a cone of pellets. Weak against hulls but deadly to crews and creatures.
- Hits high in the rigging do mostly sail damage. Each gun reloads on its own (about 6-7 s).
- Recipes (if enabled): Round Shot = iron ingot + cobblestone (x2), Chain Shot = ingot-chain-ingot (x2),
  Grapeshot = iron ingot + flint + gravel (x4), Repair Kit = planks, string, iron ingot, slime ball.

### Damage, repairs and sinking
- Below 50% hull the ship **leaks**: she's slower, lists to one side and bubbles. At 0 she **sinks**: the
  crew are thrown into the sea, the ship tilts and goes down over about 8 seconds, and some of the cargo
  floats up as items. The owner is told (or gets the message at next login). The ship is gone for good.
- **Repairs**: drop anchor, then right-click the hull with **planks** (4 HP each) or a **Repair Kit**
  (60 hull + 30 sails). Or pay a shipwright for a full repair.

### Cargo and trading
- Right-click the **hatch** on deck to open the hold (owner/trusted only). It's saved with the ship.
- Anchored within 48 blocks of a trading post (caravans module), use `/ship trade`, or click the
  `[Trade cargo]` link shown when you open the hold, to buy and sell straight from the hold.

### Heraldry
If you've registered a coat of arms (heraldry module), it's shown on the main sail and as the stern flag.
Otherwise the stern flies a plain red banner (configurable).

### Pirates
While you're at sea in an ocean biome, pirate ships (sloops and caravels with black sails and a Jolly
Roger) can show up 80-140 blocks away. They hunt the nearest player ship, turn to bring a broadside to
bear and fire with lead. Sink one to get a **Pirate Sea Chest** (right-click it for coins and treasure)
plus gunpowder and shot. They leave if nobody is around.

### Commands
| Command | Description |
|---|---|
| `/ship list` | Your ships afloat, their state and position |
| `/ship locate [name]` | Coordinates and distance, and points your compass at the ship |
| `/ship info` | Details of the ship you ride or stand near |
| `/ship rename <name>` | Rename (owner) |
| `/ship trust <player>` / `/ship untrust <player>` | Let a player crew this ship (owner) |
| `/ship dock` | Moor a hand-built ship and turn her back into blocks (same as the helm menu) |
| `/ship store` | Turn the ship back into a deed, keeping name, damage and cargo. You need to be anchored, or at the helm near a shipwright |
| `/ship trade` | Open the nearby trading post's market using the hold |

Admin (`medievalrealms.admin`):
`/ship shipwright [remove]`, `/ship give <player> <class>`, `/ship pirate [class]`,
`/ship wind [yaw] [strength]`, `/ship sink`, `/ship repair`, `/ship reload` (global numbers only).

Custom items (also available through `/realm give`): `ship_deed_rowboat|sloop|caravel|galleon`, `round_shot`,
`chain_shot`, `grapeshot`, `ship_repair_kit`, `pirate_loot_chest`, `ship_cannon`.

## Admin notes
- **Persistence**: every player ship is saved (id, class, owner, name, world/x/y/z/yaw, hull, sails, cargo
  as Base64, trusted list). Stored ships (deeds) are kept under `stored:` and the deed carries the ship id,
  so a duplicated deed only works once. Models are non-persistent: a ship is spawned when a player comes
  within `spawn-distance` and its chunk is loaded, and removed when nobody is within `despawn-distance`
  and nobody is aboard. Pirates aren't saved.
- Ships with crew aboard hold plugin chunk tickets (3x3 chunks by default).
- **Performance**: rough part counts are rowboat ~30, sloop ~90, caravel ~170, galleon ~260 display
  entities. The anchor moves every tick, rotation updates every 2 ticks (interpolation 2).
- **PvP**: `cannons.pvp-ship-damage` and the world PvP setting (`combat.respect-world-pvp`) decide whether
  players can damage other players' ships. Pirates and pirate targets always take damage.
- **Progress events**: `voyage` (class id, every 100 blocks, to the helmsman), `ship_sunk` /
  `pirate_ship_sunk` (class id, to the player whose fire sank the ship within the last 60 s).
- **Cross-module damage**: ships implement `HitTarget.damage(amount, source, kind)`. `chain_shot` goes to
  sails, `grapeshot` is split, `fire` burns the hull and sails over 5 s, and everything else (round shot,
  stone, bolt, explosion) goes to the hull. Ship cannonballs that hit a non-ship `HitTarget` call
  `target.damage(amount, gunner, "round_shot"|"chain_shot"|"grapeshot")`.
- The optional pirate crew units (UnitService) aren't implemented. Pirate ships are crewed only in fiction.

### Hand-built ships (admin notes)
- Code: `HelmStation` (`[Helm]` sign station, id `ships_helm`), `HullSurvey` (flood fill + checks),
  `CustomHull` (structure in ship-local grid coordinates, model building, damage visuals, YAML),
  `CustomShips` (launch, mooring, menus, crash safety, Ship's Cannon tagging), `Rot` (quarter turns),
  `CustomSettings` (`custom.*` in ships.yml). A sailing hand-built ship is a normal `Ship` with
  `custom != null`, a synthetic `ShipClass` ("custom") and a generated `ShipDesign`, so helm, wind, guns,
  damage, ramming, sinking, pirates, chunk tickets and persistence are shared with deed ships.
- **Flood fill** from the sign: 6-connected over everything except air, water, lava, kelp, seagrass, lily pads,
  fire and light blocks. It fails on terrain blocks (`custom.terrain-blocks` + dirt/sand/stone tags), forbidden
  blocks, another station's sign, or past the size limits. The water level is the most common level of top
  water blocks beside the hull.
- **Model:** fully enclosed full blocks get no display; identical full blocks in bow-to-stern rows are merged
  into stretched displays (`merge-run`, raised automatically up to 16 when over `max-display-parts`). Guns get a
  barrel item display; the gunner sits behind the dispenser. Interaction hitboxes: helm, guns, stair seats,
  open-able containers (`box_<index>`) and hull boxes along the keel.
- **Persistence** (`data/ships/ships.yml`, under the ship): `custom: true` and `structure:` with `blocks`
  (`x,y,z,kind|blockdata` in local orientation), `tiles` (items as Base64, sign lines as MiniMessage, banner
  patterns), `dry` (air cells inside the hull below the water line), `lost` (shot-away block indices) and the
  crash-safety `pending` / `site`. A hand-built ship that fails to load is kept verbatim in the file.
- **Crash safety:** the data file is saved right after every launch and mooring. Until the world itself has
  saved (WorldSaveEvent, a clean stop, or `crash-safety.pending-minutes`) the site is remembered; moored ships
  are kept under `pending-docks:`. At startup (2 s after enable) a launch whose blocks are still standing at
  the launch site (>= 50% match) means the world rolled back: the sailing copy is dropped and the helm station
  re-created. A mooring whose blocks are missing (< 30% match) means the same: the ship is afloat again at the
  mooring spot. Set `save-world-on-launch-and-dock: true` to force a world save instead (can lag).
- The real blocks are removed with physics off; containers are emptied first (contents captured) so nothing
  drops. Hull blocks at or below the water line become water, and the air inside the hull below the water line
  is filled with water while she sails (and pumped dry when she moors).
- Docked ships are plain blocks (normal land-claim rules). Launched ships have no blocks to break.

## API calls to double-check at compile time
I couldn't compile against Paper 26.1. These are the calls I'm least sure of:
- `player.getCurrentInput()` -> `org.bukkit.Input#isForward/isBackward/isLeft/isRight` (Ship.readHelm).
- `org.bukkit.event.entity.EntityDismountEvent#getDismounted()` (the Bukkit package, not spigotmc).
- `PlayerAnimationEvent#getAnimationType()` / `PlayerAnimationType.ARM_SWING`.
- `Bukkit.getCurrentTick()`, `Bukkit.getOfflinePlayerIfCached(String)`.
- `World#addPluginChunkTicket/removePluginChunkTicket(int,int,Plugin)`, `World#getPVP()` (may be
  deprecated in favour of the pvp game rule).
- `Biome#key().value()` for the ocean check (PirateManager.isOcean, wrapped in try/catch).
- `ItemDisplay#setItemDisplayTransform(ItemDisplay.ItemDisplayTransform.FIXED)` for banners;
  `BlockDisplay#setBlock(AIR)` to hide sails.
- `Villager.Profession.FISHERMAN`, `Villager#setVillagerExperience`.
- `PatternType.SKULL`, `BannerMeta#addPattern(new Pattern(DyeColor, PatternType))`.
- `Particle.BUBBLE`, `BUBBLE_POP`, `FISHING`, `SPLASH`, `BLOCK` (BlockData), `HAPPY_VILLAGER`, `LARGE_SMOKE`, `CRIT`.
- `Sound.EVENT_RAID_HORN`, `ENTITY_BOAT_PADDLE_WATER`, `ENTITY_FIREWORK_ROCKET_LARGE_BLAST`,
  `BLOCK_BUBBLE_COLUMN_UPWARDS_AMBIENT`, `ENTITY_ZOMBIE_BREAK_WOODEN_DOOR`.
- `LivingEntity#rayTraceBlocks(double, FluidCollisionMode)` for launching.
- `RecipeChoice.MaterialChoice(Tag<Material>)`, `Bukkit.addRecipe/removeRecipe(NamespacedKey)`.
- Block strings: `iron_chain` (1.21.9+ name, falls back to `chain`), `stripped_mangrove_log`, `soul_lantern`.
- Hand-built ships: `BlockData#rotate(StructureRotation)` (void, mutates; confirmed in the 26.1 javadoc, with a
  manual fallback), `Material#isOccluding()`, `Chest#getBlockInventory()`, `org.bukkit.inventory.BlockInventoryHolder`,
  `SignSide#lines()/line(int, Component)/isGlowingText()/getColor()`, `Sign#isWaxed/setWaxed`,
  `Banner#getPatterns/setPatterns` (and `Pattern` stored directly in YAML as a ConfigurationSerializable),
  `BlockState#update(true, false)`, `Bukkit.getTag(Tag.REGISTRY_BLOCKS, NamespacedKey.minecraft("replaceable"), Material.class)`,
  `BlockDropItemEvent#getBlockState()/getItems()`, `WorldSaveEvent`, `World#save()`, `Bukkit.isStopping()`,
  `Tag.ALL_SIGNS / BANNERS / WOOL / WOOL_CARPETS / BASE_STONE_OVERWORLD / BASE_STONE_NETHER / DIRT / SAND / RAILS`.
- Whether `Block#setType(AIR, false)` on a container can still drop its items in 26.x (we clear the
  inventory first, so it shouldn't matter) and whether block displays render signs/banners/chests.
- Cosmetic only: which way the figurehead skull and the FIXED-mode banners face in an ItemDisplay.
  If the dragon head looks backwards, give `B.figurehead()` a `rotateY(PI)`.
