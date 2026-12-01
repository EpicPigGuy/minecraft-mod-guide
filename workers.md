# Worker Villagers (module `workers`)

You can hire villagers and set them to **farm, mine, chop, build, haul, fish or herd**. Each worker has a
job, a work zone, linked input and output chests, a pack, a tool slot, needs (food, sleep, wages) and a
level from 1 to 10.

Config: `plugins/MedievalRealms/modules/workers.yml`. Every option has a comment.
Data: `plugins/MedievalRealms/data/workers/workers.yml`.

---

## Player guide

### Hiring
* `/workers hire` opens the hiring menu. Pick a job and you pay the listed cost in coin
  (`hire.cost`). The worker appears where you stand.
* Or you can use a **Worker Contract** (`worker_contract`, or a job contract like `worker_contract_miner`).
  Right-click the ground with it and the worker appears there for free. The contract is used up.
* Each player can have a limited number of workers (`hire.max-workers-per-player`). Some permissions raise
  the limit (`medievalrealms.workers.limit.<name>`).
* Your first hire also gives you a **Survey Wand**. You can get another with `/workers wand`.

Workers never trade, never breed, never despawn and cannot be hurt (configurable). Their name, level and
current status float above their heads, for example `Mining 42% • Hungry`.

### Giving orders (right-click your worker)
| Button | What it does |
|---|---|
| Job icons (row 2) | Assign Farmer, Miner, Lumberjack, Builder, Hauler, Fisher or Herder |
| Pack | Open the worker's inventory. Put food, seeds, torches and materials here |
| Tool slot | Put in the job's tool (hoe, pickaxe, axe, fishing rod, shears). Better tiers work faster |
| Work zone | Left-click: select the worker for the wand. Right-click: clear the zone |
| Linked chests | List or unlink input and output chests and the bed |
| Job orders | Builder: blueprints. Hauler: item filter. Herder: animal type |
| Ledger | Stats: actions, goods gathered, level, speed |
| Pay wages | Shown when wages are owed |
| Pause / Resume, Follow me, Send home, Back to work, Rename, Dismiss | What they say |

Sneak + right-click a worker that is following you to send it back to work.

### Survey Wand
1. Right-click **your worker** with the wand to select it.
2. **Left-click a block** to set zone corner 1. **Right-click a block** to set corner 2.
3. **Right-click a chest/barrel** to toggle it as an **input** (supplies: food, seeds, tools, materials).
4. **Sneak + right-click a chest** to toggle it as an **output** (where produce is delivered).
5. **Right-click a bed** to make it the worker's home bed.
6. Builder only: **sneak + left-click a block** to set the building origin.

While you hold the wand you see the selected worker's zone outlined in gold particles. Input chests show
green, output chests orange, the bed light blue and a builder's site purple.
Zone size limits are set under `zone.*`. Chests must be within `work.max-chest-distance` of the zone.

### Jobs
Workers walk to every target and work in small timed steps. Speed goes up with tool tier
(`work.tool-speed`) and worker level, and halves when the worker is hungry.

* **Farmer** (zone): tills dirt and grass into farmland (needs a hoe), plants wheat seeds, carrots,
  potatoes and beetroot seeds from its pack or input chest, harvests ripe crops, replants, uses bone meal
  from its pack and delivers produce to the output chest. It keeps a stock of seeds.
* **Miner** (zone + pickaxe): digs the zone out one layer at a time from the top down. It leaves a spiral
  **staircase** along the zone wall so you can walk in and out. The pickaxe tier limits what it can dig
  (a stone pickaxe skips diamond ore). It plugs water and lava with cobblestone from its pack, puts
  torches from its pack on the zone walls in dark spots and delivers ore and stone to the output chest.
* **Lumberjack** (zone + axe): finds natural trees (they need non-player-placed leaves, so log cabins
  are safe), fells the whole tree log by log, picks up saplings, apples and sticks, and replants.
* **Builder**: open *Job orders*, pick a blueprint, set the rotation (0/90/180/270) and the origin (the
  block you stand on, or sneak + left-click with the wand). Click **Preview** to see a glowing ghost of the
  building that only you can see, then **Confirm**. The builder works bottom-up and takes the matching
  items from the input chests. If something is missing, the status shows e.g.
  `Waiting for 12x Oak Planks`. Blocks in the way are cleared and kept.
  * Starter blueprints: Cottage, Farmhouse, Watchtower, Wall Segment, Gatehouse, Village Well, Market
    Stall, Dock. At rotation 0 the front faces north. The structure extends east (+X) and south (+Z)
    from the origin. The Well reaches 3 blocks below the origin and the Dock 2.
  * Your own buildings: save them with a **structure block** (SAVE mode), then choose
    *Structure by name* and type the key (e.g. `minecraft:my_house`). Admins can list keys under
    `jobs.builder.structures`.
* **Hauler** (input + output chests): carries goods from input chests to output chests. In *Job orders*
  you can set up to 9 item types to carry. Leave it empty to carry everything.
* **Fisher** (zone + fishing rod): stands on a shore next to open water inside the zone and catches fish
  now and then. If the fishing module is on, it uses that module's catches (custom fish).
* **Herder** (zone): choose the animal type in *Job orders*. The herder herds strays back into the zone,
  breeds the animals up to `max-animals` using feed from its pack or input chest, shears sheep (needs
  shears), collects eggs, wool and feathers, and can cull extras for meat (`cull-extras`).

### Needs
* **Food**: a worker eats once per Minecraft day from its pack, or from an input chest if the pack has
  none. Foods: bread, cooked meats, baked potatoes and so on (`needs.food.foods`). A worker that misses
  a meal is *Hungry* and works at half speed. After `starve-days` days without food it is *Starving* and
  stops.
* **Sleep**: at night a worker with an assigned bed walks to it and sleeps until morning. Without a bed
  it keeps working (or rests if `rest-without-bed` is on).
* **Tools** wear out. Broken tools are replaced from the pack or the input chests.
* **Wages**: each worker charges its daily wage to your purse. If you cannot pay, the debt adds up.
  After `strike-after-days` unpaid days the worker goes *On strike* until paid (use *Pay wages* in the
  menu). Wages are collected when you log in. Being offline never counts as an unpaid day.
* **Levels**: workers gain XP for completed actions and level up from 1 to 10. Each level adds
  `speed-per-level` work speed and a little walking speed.

### Commands
| Command | Description |
|---|---|
| `/workers hire` | Open the hiring menu |
| `/workers list` | List your workers with job, status and location |
| `/workers wand` | Get a Survey Wand (if `hire.free-wand`) |
| `/workers locate [name\|#]` | Show where a worker is and make it glow |
| `/workers dismiss [name\|#]` | Dismiss a worker (with confirmation). The pack and tool are dropped |

Alias: `/worker`. With no name the command uses your selected worker, or your only worker.

### Custom items (`/realm give <player> <id>`)
`survey_wand`, `worker_contract`, `worker_contract_farmer`, `worker_contract_miner`,
`worker_contract_lumberjack`, `worker_contract_builder`, `worker_contract_hauler`,
`worker_contract_fisher`, `worker_contract_herder`.

---

## Admin notes

### Control model (why it is built this way)
A vanilla villager runs Mojang's *Brain* AI (schedules, job sites, gossip, panic, breeding). That AI
keeps overriding any path a plugin sets, so scripted villagers stutter and wander off. Each worker is
therefore three **non-persistent** entities, wrapped in `WorkerEntity`:

1. **Brain**: an invisible, silent, invulnerable `WanderingTrader`. Wandering traders use the old
   *goal selector* instead of the Brain system, so `Bukkit.getMobGoals().removeAllGoals(mob)` leaves a mob
   that only follows paths given through Paper's `Pathfinder.moveTo`. Its hitbox (0.6x1.95) matches a
   villager's, so every path it finds also fits the villager. Floating in water is emulated, because
   FloatGoal was removed with the other goals.
2. **Body**: the visible `Villager` with `setAI(false)`. It is teleported onto the brain every tick and
   faces the direction of movement, or its work target when standing still. With AI off it cannot trade,
   breed, claim job sites, change profession or panic.
3. **Label**: a `TextDisplay` above the head showing name, level and status.

If a path fails (no progress for `entity.stuck-ticks`, or the walk takes longer than
`move-timeout-ticks`), the worker is teleported next to its target (`teleport-when-stuck`, default on).
Turning that off makes it skip the target instead.

All three entities disappear when their chunk unloads. Workers only work while their chunk is loaded and
entity-ticking. Once a second the module respawns any worker whose saved location is loaded again.
Leftover tagged entities (`mr_worker`, `mr_worker_preview`) from crashes are removed on enable and on
chunk load.

### Protection
Every block change is checked with `Protection.canBuild(owner, block)` while the owner is online. When a
zone is set, or a builder plan is confirmed, the area is sampled (every 4 blocks) for build rights. While
the owner is offline the check cannot run. With `work.offline-work: true` (default), workers keep working
only in areas that were validated this way. With `false` they wait until the owner returns. Chests and
beds can only be linked if the owner can build there. Admins (`medievalrealms.admin`) skip the area
sampling.

### Progress events
* `resource_gathered` / material name / amount: fired for the owner (if online) when Farmers, Miners,
  Lumberjacks, Fishers and Herders deposit into output chests. Haulers and Builders do not fire it, so
  it cannot be farmed by moving items around.
* `structure_built` / blueprint id (`cottage`, `structure:minecraft:my_house`, ...) / 1: fired when a
  builder finishes.

### Performance
Zone scans are spread out (`ZoneScanner` checks at most 1,500 to 3,000 blocks per think, every
`work.tick-interval` ticks). Workers never load chunks. Each worker teleports the body and label once per
tick, and only when it moved.

### Saved data
For each worker: uuid, owner, name, job, level, xp, stats, hunger, last day, unpaid days, wage debt,
paused/mode, zone corners, linked chests, bed, home, last location, pack and tool (Base64), haul filter,
herd type and job data (builder blueprint/rotation/origin/progress index/confirmed/finished, miner
layer). Saved on autosave and on shutdown, restored on enable.

---

## API calls to double-check at compile time
I wrote these from memory against Paper 26.1 and could not compile them here:

* `Bukkit.getMobGoals().removeAllGoals(Mob)` and `Mob#getPathfinder().moveTo(Location, double)`,
  `.hasPath()`, `.stopPathfinding()` (Paper Pathfinder API).
* `WanderingTrader#setDespawnDelay(int)` (0 = never despawn).
* `Chunk#isEntitiesLoaded()` and `Chunk#getLoadLevel() == Chunk.LoadLevel.ENTITY_TICKING`
  (`WorkersModule.areaLoaded`).
* `BlockData#rotate(StructureRotation)`: assumed to **mutate** the instance (it is called on a clone)
  (`Blueprint.compute`).
* `BlockData#getPlacementMaterial()`, `BlockData#matches(BlockData)`, `BlockData#getSoundGroup()`.
* `Structure#getPalettes()` → `Palette#getBlocks()` → `BlockState#getX/Y/Z()` assumed to be positions
  **relative** to the structure (`BlueprintRegistry.loadStructure`).
  `StructureManager#getStructure(key)` / `loadStructure(key)`.
* `Block#getState(boolean useSnapshot)` (Paper) and `Block#applyBoneMeal(BlockFace)`.
* `Villager#sleep(Location)` / `wakeup()` on a villager with AI off.
* `Entity#setVisibleByDefault(false)` + `Player#showEntity(Plugin, Entity)` for the ghost preview.
* `Damageable#hasMaxDamage()` / `getMaxDamage()`, `Enchantment.UNBREAKING`.
* `RegistryAccess.registryAccess().getRegistry(RegistryKey.VILLAGER_PROFESSION / ENTITY_TYPE).get(NamespacedKey)`.
* `Animals#setLoveModeTicks`, `isLoveMode`, `canBreed`. `Sheep#getColor()` may be null.
* Block state strings in `StarterBlueprints` (e.g. `cobblestone_wall[east=low,...]`, door, bed, stairs
  states). If one fails to parse, only that blueprint is skipped and a warning is logged.
