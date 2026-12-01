# Dungeons & Ruins (`dungeons`)

Procedurally generated dungeons appear in the world as new land is explored. They are the only places
in MedievalRealms that the plugin builds rather than players. Package `com.medievalrealms.dungeons`.
Config: `plugins/MedievalRealms/modules/dungeons.yml`.

## Player guide

### Finding dungeons
- **Explore.** Ruins and dungeon entrances turn up in newly generated land, a few hundred blocks apart.
- **Tavern rumours.** Taverns can tell you of the nearest unplundered dungeon.
- **Weathered Dungeon Map** (`dungeon_map`). You find these in dungeon chests and, rarely, on a fishing
  line. Right-click one to bind it to the nearest unplundered dungeon. Each right-click after that shows
  an arrow relative to where you face, the compass direction and the distance. Once that dungeon is
  plundered, the map rebinds to the next one.

### Dungeon types
| Type | Where | Boss |
|---|---|---|
| Ruined Watchtower | surface: a crumbling tower and a broken courtyard wall | The Hollow Sentinel (skeleton) |
| Abandoned Keep | surface: curtain walls, four towers and a sealed great hall | The Fallen Castellan (wither skeleton) |
| Barrow Crypt | a grassy mound with standing stones; crypt below | The Barrow-Wight (stray: frost, life drain, blink) |
| Bandit Hideout | a hidden cave camp | The Bandit Chieftain (vindicator: smoke bombs, calls bandits) |
| Sunken Abbey | a ruined chapel by water; flooded crypt below | The Abbot Lich (evoker: fangs, drain, blink) |
| Catacombs | a shrine on the surface; a big maze of rooms and corridors | The Ossuary Warden (giant wither skeleton) |
| Wyrm's Lair (rare) | a cave mouth leading to a vast cavern and hoard | The Wyrm (ravager with a dragon head: fire breath, roar) |

Underground themes change with depth and biome: stone bricks, deepslate, sandstone in deserts,
blackstone for the lair. Ruins on the surface are decayed, mossy and cracked.

### Dangers
- **Arrow traps:** a tripwire across a corridor makes the wall dispensers fire at you.
- **Pitfalls:** a pressure plate drops the floor into a spiked pit. A ladder leads out, and the floor
  closes again once you have climbed out.
- **Collapsing floors:** cracked flagstones give way a moment after you step on them.
- **Poison gas:** a slightly odd floor tile in a corridor releases a poison cloud.
- **Waves:** entering some rooms wakes their guardians: skeleton knights, draugr, cultists, drowned
  brothers or bandits (bandits are soldiers-module units when that module is enabled).
- **Spawners** are themed and dress their monsters (Barrow Thralls, Hollow Archers and so on).

### Puzzles
- **Lever sequence:** a sealed stone door bars the boss room. Each lever has a symbol (Sun, Moon,
  Crown...). Carvings in other rooms tell you the order ("The Moon is pulled second"). A wrong pull resets
  the levers and hurts you.
- **Weighted scales** (abbey): two weighted plates need an exact number of items, for example "Left: 5,
  Right: 8". Drop items on them. The action bar shows the count, and the right amounts open the door.

### Clearing
The boss wakes when you enter its arena and has a boss bar, three phases and special attacks. A dungeon
is **cleared** once its boss is slain **and** all its spawners are broken. The boss arena can't be dug
into or built in while the dungeon is active. Clearing:
- unlocks the reliquary (trapped) chests, which are warded until then;
- fires the `boss_killed` (boss id) and `dungeon_cleared` (type id) progress events, so contracts count them;
- marks the dungeon as plundered. After `reset.days` real days, with nobody inside, it re-arms with new
  loot, spawners, traps, puzzles and boss.

## Admin notes
`/dungeon` (alias `/dungeons`), all subcommands need `medievalrealms.admin`:
- `generate <type> [theme]` raises a dungeon in front of you (themes: stone, deepslate, sandstone,
  blackstone, cave). It is built over a few ticks.
- `list`, `info` (the dungeon you stand in), `tp <id>`, `reset [id]`, `clear [id]`, `remove <id>`
  (forgets it; the blocks stay), `map`, `reload`.
- `/realm give <player> dungeon_map`.

Generation: on `ChunkLoadEvent.isNewChunk()` in `generation.worlds`, with a chance per chunk. The site
waits until every chunk of its footprint has been generated, then it is planned (terrain reads) and placed
in batches (`blocks-per-tick`) without physics. Sites are skipped near spawn, near other dungeons, and
where chunks have high inhabited time (player land). Surface types need flat, dry land. The abbey needs
water nearby. A failed surface site falls back to an underground type.
The registry is stored in `data/dungeons/dungeons.yml`: bounds, arena, spawners, chests, traps, puzzles,
waves and state.

### Public API for other modules
- `DungeonsModule.nearest(Location, String typeOrNull)` returns a `DungeonSite`, or null. It finds the
  nearest *unplundered* dungeon in the same world. Overload `nearest(loc, type, includeCleared)`.
- `DungeonsModule.sites(World)` returns all dungeons as `List<DungeonSite>`.
- `DungeonSite(id, type, typeName, world, x, y, z, cleared, distance, direction)` plus `rumour()`, for
  example "a Barrow Crypt some 420 paces north-east".
- `DungeonType` enum (public): ids `watchtower keep barrow hideout abbey catacombs lair`.

### API calls to double-check at compile time
- `Biome#getKey().getKey()` (may be deprecated; wrapped in try/catch).
- `World#getHighestBlockYAt(x, z, HeightMap)`, `World#isChunkGenerated`, `Chunk#getInhabitedTime()`.
- `Attribute.SCALE`, `Attribute.MAX_HEALTH`, `ATTACK_DAMAGE`, `KNOCKBACK_RESISTANCE`, `FOLLOW_RANGE`.
- `Particle.BLOCK` with `BlockData`, `Particle.SNOWFLAKE`, `SOUL`, `CAMPFIRE_COSY_SMOKE`.
- `CreatureSpawner#setSpawnedType/setMin/MaxSpawnDelay/setSpawnCount/setMaxNearbyEntities/setRequiredPlayerRange/setSpawnRange`.
- `SpawnerSpawnEvent#getSpawner()` (nullable).
- `AreaEffectCloud#setRadiusPerTick/addCustomEffect/setColor`, `EvokerFangs#setOwner`.
- `Tripwire#setFace` (MultipleFacing), `TripwireHook#setAttached`, `Switch#setAttachedFace`,
  `PointedDripstone#setVerticalDirection/setThickness`.
- `Sound.ENTITY_RAVAGER_ATTACK`, `ENTITY_RAVAGER_ROAR`, `BLOCK_CHEST_LOCKED`, `ENTITY_EVOKER_CAST_SPELL`.
- `RegistryAccess.registryAccess().getRegistry(RegistryKey.ENCHANTMENT)` iteration.
- `World#getNearbyPlayers(Location, double)` (Paper).
- `DungeonsModule` overrides `AbstractModule.later` as `public` to share it with helpers.
