# Caravans & Trade

Wagons pulled by animals or by hand, trading posts whose prices move with supply and demand, recorded
trade routes driven by hired teamsters, and bandits who rob laden caravans on the open road.

Module id: `caravans`. Config: `plugins/MedievalRealms/modules/caravans.yml`. Data: `data/caravans/`
(`wagons.yml`, `posts.yml`, `routes.yml`, `npcs.yml`).

---

## Player guide

### 1. Getting a wagon
Find a **Cartwright** (a villager placed by an admin) and right-click him. His yard sells deeds:

| Wagon | Cargo | Seats | Pulled by | Default price |
|---|---|---|---|---|
| Handcart | 18 slots | 1 passenger (in the bed) | you, on foot | 150 copper |
| Merchant Wagon | 27 slots | driver's bench + 1 passenger | one horse, mule, donkey or camel | 1,200 copper |
| Covered Wagon | 54 slots (a double chest) | driver's bench + 6 passengers on benches inside | two animals, a camel, or a strong draft horse | 3,500 copper |

All wagons are built half again as large as they used to be (`wagons.scale: 1.5`).

Right-click the ground with a **Wagon Deed** to set the wagon down, facing the way you look. Each
player may own a limited number of wagons (default 3). `/caravan pack` turns an empty, unhitched wagon
back into its deed.

### 2. Hitching and driving
Every wagon has clickable spots: the **shafts/handles/pole** at the front (hitch), the **cargo** at
the back, the **sides** (climb aboard as a passenger) and, on animal-drawn wagons, the **driver's bench**.

* **Handcart:** stand at the handles on foot and right-click them. Walk, and the cart rolls behind you
  (a little slower than normal walking).
* **Animal wagons:** ride a horse/mule/donkey/camel up to the shafts and right-click them, or lead
  the animal on a rope and right-click the shafts on foot.
* **Pulling power:** horse 1, mule 1, donkey 0.8, camel 2. A horse with at least 26 max health is a
  *strong draft horse* (power 2). The covered wagon needs 2: ride one animal and lead a second on a
  rope when you hitch, and the pair are harnessed together.
* **Trains:** park a wagon right behind another of yours, then right-click its shafts on foot to
  couple it on (up to 4 wagons by default). Each extra wagon slows the team a little.
* **Unhitching:** sneak and right-click the wagon, or `/caravan unhitch`. To uncouple a train, sneak and
  right-click the wagon you want to drop off.

**Driving from the bench (merchant and covered wagons).** Hitch your animal(s) as above, then
right-click the driver's bench. If you are riding the animal you climb straight across onto the bench.
Now you hold the reins:

* **W** speeds up, **S** slows down and, once stopped, backs up slowly. **A/D** turn (the wagon
  pivots on its rear wheels and needs some speed to turn sharply). **Space** brakes hard.
* The team walks in front of the wagon, side by side on either side of the pole for a covered wagon
  pulled by a pair. The action bar shows speed and load.
* Speed depends on the animals (a fast horse breed from the animals module is quicker, a tired one
  slower, a team stronger than the wagon needs a little quicker) and on how full the cargo is.
* Get down with `/realm dismount` (sneaking doesn't dismount). The team stays in harness where it
  stands; you can climb up again, or ride the lead animal and drive the old way.
* Only the owner (and admins) may drive. Anyone else who clicks the bench is shown to a passenger seat.

**Passengers.** Right-click the side of a wagon (or the bench when the driver's place is taken) to
sit in the free seat nearest to where you clicked: six bench seats inside the covered wagon, one beside
the driver on the merchant wagon, one in the bed of a handcart (someone else pulls). Passengers stay
seated while the wagon rolls; `/realm dismount` to get off.

The wagon trails behind its puller: it swings round corners, tilts over uneven ground, climbs
one-block steps, and its wheels turn as it rolls. It can't go through walls. If it gets stuck and the
puller keeps going, the traces snap and it is left behind. Full cargo slows the animal down.

### 3. Cargo
Right-click the back of the wagon to open its cargo. Only the owner can open it, unless the wagon has
been **wrecked** (see Bandits), in which case anyone may help themselves until the owner hitches it up
again.

### 4. Trading posts
A trading post is a merchant villager with a sign that lists what the place **sells** (goods produced
locally, so they're cheap) and what it **wants** (goods in demand, so it pays well). Right-click the
merchant:

* If one of your wagons is in the yard (within 16 blocks), you trade from and into its cargo. The
  chest button at the bottom left switches to your own pack.
* **Left-click** a good to buy 1, **shift-left** to buy 16. **Right-click** to sell 1, **shift-right**
  to sell all. *Sell everything* sells every good the post buys.
* Every sale adds to the post's stock, so the price falls; every purchase lowers stock, so the price
  rises. Stock drifts back to normal over time. The arrows show how prices have moved recently
  (▲ up, ▼ down, ■ steady).
* Goods include wool, wheat, iron ingots, oak logs, and the trade goods *Bottle of Wine*, *Spices*,
  *Bolt of Cloth*, *Sack of Salt* and *Seasoned Timber*. Harbour posts also buy custom fish, priced from
  the fishing module's value for each fish.

The classic loop: buy what a post produces, drive it to a post that wants it, and sell.

### 5. Routes and teamsters
1. Start at a trading post while you drive a wagon: `/caravan route record <name>`.
2. Drive to a **different** post. A waypoint is dropped every few blocks.
3. `/caravan route stop` saves the route. (`cancel`, `list`, `delete <name>` also exist.)

To hire a **teamster**, bring your wagon, hitched to its animal, to either end post. Take any lead off
the animal, then run `/caravan hire <route>` (default 500 copper). The teamster sits on the
driver's bench and walks your animal along the route, back and forth forever.

* `/caravan orders [route]` opens the **orders** screen. The top half is the start post and the bottom
  half the end post. For each good, left-click switches between *no order*, *buy* and *sell*;
  right-click adds 8 (shift-right takes 8 away; shift-left adds 64). Sell quantity 0 means "sell all".
  At each post the teamster sells first, then buys.
* Profits go into the caravan's **ledger**, and purchases and the teamster's wage (40 copper per leg)
  are paid from it. `/caravan ledger` collects all your ledgers; `/caravan ledger fund <copper>`
  puts money into the nearby caravan's ledger so the teamster can buy. If the ledger can't pay his
  wage, the teamster quits at the next post.
* If the road is blocked, the teamster stops and you get a message with the location.
  `/caravan resume` sends him on again, and `/caravan dismiss [all]` sends him home. The wagon stays
  hitched where it stands. Riding the animal yourself also takes the reins back.
* While a teamster travels, the chunks around the caravan stay loaded, so it keeps going when nobody
  is near.

### 6. Bandits and escorts
A caravan that is carrying cargo and moving more than 120 blocks from any trading post may be
**ambushed** (6% chance per minute by default). Two to five bandits come out of the treeline and go
for the driver or the draft animal. If the driver (you, or your teamster) or the animal is killed, the
caravan is **wrecked**: it stops, and its cargo is open to anyone. Bandits melt away after a few
minutes.

With the soldiers module, `/caravan escort` makes your soldiers within 32 blocks follow the caravan's
lead animal. When bandits strike, the escorts attack them. `/caravan escort stop` calls the soldiers
back to you.

### Commands
| Command | What it does |
|---|---|
| `/caravan list` | Your wagons, where they are and what they're doing |
| `/caravan unhitch` | Unhitch the wagon you pull or stand by |
| `/caravan pack` | Turn your nearest empty wagon back into its deed |
| `/caravan route record <name>` / `stop` / `cancel` / `list` / `delete <name>` | Record and manage routes |
| `/caravan hire <route>` | Hire a teamster for the nearby hitched wagon |
| `/caravan orders [route]` | Edit the caravan's trade orders |
| `/caravan dismiss [all]` | Dismiss the nearby teamster (or all of them) |
| `/caravan resume` | Restart stuck teamsters |
| `/caravan ledger` / `ledger fund <copper>` | Collect earnings / fund purchases |
| `/caravan escort [stop]` | Soldier escorts |

Aliases: `/caravans`, `/wagon`.

### Items (`/realm give <player> <id>`)
`wagon_deed_handcart`, `wagon_deed_merchant_wagon`, `wagon_deed_covered_wagon` (one deed per configured
wagon type), plus `trade_wine`, `trade_spices`, `trade_cloth`, `trade_salt` and `trade_timber`.

---

## Admin notes

| Command | What it does |
|---|---|
| `/caravan cartwright` / `cartwright remove` | Place a cartwright where you stand / remove the nearest |
| `/caravan ambush` | Spring an ambush on the nearest caravan (for testing) |
| `/post create <id> <display name...>` | Open a trading post here (merchant + sign). The name may use MiniMessage |
| `/post remove <id>` / `/post move <id>` | Remove a post / move it to you |
| `/post list` | All posts |
| `/post goods add <post> <goods> [price] [produces\|neutral\|demands] [baseline]` | Add or replace a good. Without a price, `goods-catalog` is used |
| `/post goods remove <post> <goods>` / `/post goods list <post>` | Remove a good / show prices and stock |
| `/post template <post> <template>` | Add a template's goods (`farmstead`, `mining_town`, `harbour`, `vineyard`, `lumber_camp`, `weavers_town`) |
| `/post open <id>` | Open the market with your own pack |

All admin commands need `medievalrealms.admin`. Admins also ignore the wagon, route and teamster limits.

* **Goods ids:** a vanilla material name (`WHEAT`), any custom item id from any module, or `fish`.
* **Price formula:** `base × role multiplier × clamp((baseline / stock) ^ elasticity)`. Players pay
  `+spread/2` on top of that and receive `−spread/2` below it. Each unit traded moves stock by 1, and
  stock recovers by `recovery-rate` every `recovery-interval-minutes`.
* **Wagon types:** add more under `wagon-types`. A new type reuses one of the three model shapes
  (`handcart`, `merchant`, `covered`) and gets its own deed item automatically. `slots` (9–54) sets the
  cargo size and replaces the older `rows` (still read when `slots` is missing). The built-in types take
  their `slots` from the jar defaults, so an old caravans.yml with `rows: 1` still gets the bigger holds;
  write `slots` in your file to choose otherwise.
* **Size:** `wagons.scale` (default 1.5) or a per-type `scale` scales the model, hitboxes, seats (position
  only) and the physical footprint: ground is sampled under the real (wider) wheel track, the step ramp
  grows with the wheel radius (bigger wheels start climbing a 1-block step earlier on a gentler ramp),
  and body collisions are sampled at most ~0.45 blocks apart across and ~0.6 up so nothing slips between
  samples. Saved wagons are re-settled onto their new wheels the first time their model spawns.
* **Cargo migration:** saved cargo keeps its slot positions when the hold grows. If a type's hold is
  made smaller, items past the end are stacked into free slots, and anything that still doesn't fit is
  kept as `cargo-overflow` in wagons.yml (it counts as cargo, so the wagon can't be packed) and is moved
  into the hold whenever the cargo is opened and has room. Nothing is dropped or lost.
* **Bench driving:** `driving.*`. While driven, the draft animals have their AI turned off and are
  teleported in front of the hitch every physics step (`hitch-gap` ahead of the hitch point, `0.8` blocks
  either side of the pole for a pair). Their AI comes back when the driver leaves, on unhitching, when a
  teamster is hired and on shutdown. The animals carry a `team_noai` PDC mark, so if the server crashes
  mid-drive their AI is restored when they load again. The wagon is blocked (not snapped) if its body
  or the team would walk into a wall or over a drop. Leads stay on (they look like reins).
* **NPCs and models are non-persistent.** They respawn when their chunk is loaded or a player comes
  near, and leftovers from crashes are removed on start-up. Wagon state is saved on autosave and on
  shutdown. If a post, wagon or cartwright is in a world that isn't loaded, its data is kept as it is
  until the world returns.
* **Chunk tickets:** each travelling teamster caravan holds plugin chunk tickets, 3×3 chunks around
  the lead animal by default. `teamster.max-loaded-caravans` caps how many caravans travel at once.
  Stuck caravans release their tickets. Note that tickets are per plugin, so another MedievalRealms
  module holding a ticket on the same chunk shares it.
* **Teamster driver:** an AI-less villager seated on the wagon's driver seat (not a Mannequin). It is
  mortal (`driver-health`).
* **Bandits:** if the soldiers module provides `UnitService`, units `bandit`/`bandit_archer` with
  faction `bandit` are used. Otherwise the bandits are renamed Vindicators (melee) and Pillagers
  (archers), non-persistent and unable to join raids. Killing a fallback bandit fires
  `enemy_killed / bandit`.
* **Progress events:** `cargo_sold` (post id, copper) on every market sale, including teamster sales
  when the owner is online. `fish_sold` (species, copper) when fish are sold at a post.
  `caravan_arrived` (post id, distance from the post where the wagon last traded) when a wagon with
  cargo rolls into a different post's yard at least `min-arrival-distance` blocks away.
* **TradeService** is registered for ships and contracts. `openMarket(player, postId, cargo)` accepts
  any inventory. If it is a wagon's `StorageHolder`, the arrival and trade bookkeeping is done too.

---

## API calls to double-check at compile time
This module was written without a Paper jar, and only a syntax check was run. Please verify:

* Bench driving (3.0.0): `Player#getCurrentInput()` → `org.bukkit.Input` (`isForward/isBackward/isLeft/isRight/isJump`)
  while riding an ItemDisplay seat; `LivingEntity#setAI(boolean)`; `LivingEntity#setBodyYaw(float)` (Paper) so the
  AI-less team faces the heading; `Entity#teleport(Location)` of a leashed, AI-less horse every 2 ticks (the client
  should animate the legs from the movement); `Mob#getPathfinder().stopPathfinding()`.
* `AnimalService#statsOf(entity).get("speed")` and `stamina(entity)`, looked up lazily.
* `ConfigurationSection#getInt("slots")` (no explicit default) falling back to the jar's defaults for built-in types.

* `new AttributeModifier(NamespacedKey, double, AttributeModifier.Operation)` and `AttributeModifier#getKey()`.
  These carry the speed penalty on pullers (`Attribute.MOVEMENT_SPEED`, `Operation.MULTIPLY_SCALAR_1`).
* `Mob#getPathfinder()` → `moveTo(Location, double)`, `hasPath()`, `stopPathfinding()` (Paper).
* `World#addPluginChunkTicket(int, int, Plugin)` / `removePluginChunkTicket(int, int, Plugin)`.
* `ItemDisplay#setItemDisplayTransform(ItemDisplay.ItemDisplayTransform.NONE)`. Wheels rely on a block
  item (spruce log) rendering as a full block **centred** on the display, so it spins about its hub.
  Banner items on the covered wagon's canopy may need offset/scale tuning in game.
* `Registry.VILLAGER_PROFESSION.get(NamespacedKey)`, `Villager#setProfession`, `setVillagerLevel`.
* `PlayerInteractEvent#getInteractionPoint()`, `Inventory#getHolder(boolean)`, `ItemStack#asOne()`, `ItemStack.empty()`.
* `Raider#setCanJoinRaid(boolean)`, `Raider#setPatrolLeader(boolean)`.
* `World#getHighestBlockYAt(int, int, HeightMap.MOTION_BLOCKING_NO_LEAVES)`, `Tag.LOGS` / `Tag.LEAVES`.
* `Entity#getType().getKey()`. EntityType is used only through its key, so it doesn't matter whether
  EntityType is an enum.
* `Block#isPassable()` and `Block#getBoundingBox()` (world-space box) for ground sampling and collisions.
* `TextDisplay#setBackgroundColor(Color.fromARGB(...))`, `setShadowed`, `text(Component)`.
* That `PlayerDeathEvent` reaches `EntityDeathEvent` listeners (it shares the handler list), which is
  how a driver's death wrecks a player-driven caravan.
* `PlayerInteractEntityEvent` fires for `Interaction` entities when a player clicks while mounted on
  a horse (used for hitching from the saddle).
