# Soldiers & Bandit Camps (`soldiers` module)

Raise an army at your barracks, command it with a baton, and hunt the bandit camps that appear in the wilderness.

## Player guide

### Getting started
1. **Get a Barracks Charter.** Use `/army charter` (costs `army.charter-price`), or an admin can run `/realm give <you> barracks_charter`.
2. **Found a barracks.** Right-click a solid block that you are allowed to build on. A floating sign appears above it. The default limit is 2 barracks per player, and two barracks must be at least 16 blocks apart.
3. **Recruit.** Right-click the barracks block to open the recruit menu. It shows each type's cost, daily wage and stats. Recruits appear on top of the barracks, holding position, and are added to your selection.
4. **Get a Command Baton** with `/army baton` (or `/realm give <you> command_baton`).

### Unit types (default config)
| Type | Role |
|---|---|
| Militia | Cheap leather-clad axemen |
| Footman | Sword and shield; blocks frontal hits |
| Spearman | Long reach, double damage against riders and horses (uses a vanilla iron spear if the server has one, otherwise an iron sword) |
| Archer | Leads moving targets, compensates for gravity, fires in volleys |
| Crossbowman | Slow to reload; piercing bolts that ignore 50% of armour |
| Knight | Mounted on an armoured horse; charges for 2.5x damage and heavy knockback |
| Cleric | Heals the most wounded ally nearby, including you |
| Standard Bearer | Wears your banner (heraldry) and gives nearby allies a morale aura |

NPC types used by camps and other modules: `bandit`, `bandit_archer`, `pirate`.

### The Command Baton
| Action | Effect |
|---|---|
| Right-click your soldier | Select or deselect it |
| Sneak + right-click air | Select all your soldiers within 24 blocks |
| Right-click the ground (up to 80 blocks) | Selected soldiers march there in your formation, facing away from you |
| Right-click an enemy | Selected soldiers attack it |
| Sneak + right-click the ground | Attack-move: march there, fighting every enemy met on the way |
| Right-click a set-point sign | Post the selected soldiers there (see Set points) |
| Left-click air | Clear the selection |
| **F** (swap hands) | Opens the Orders menu |

Selected soldiers show coloured dust above their heads, which only you can see. The colour shows their squad: green = none, blue/red/yellow = squads 1 to 3.

**Orders menu:**
- Follow me, Hold position, Charge!, Patrol (then right-click two points with the baton), Select all nearby, Clear selection, Dismiss.
- **Attack-move** (then right-click the ground), and **Squads**: a book to put the selection into any squad or form a new one.
- **Formations:** Line, Column, Wedge, Shield Wall, Double Line, Schiltron (a hollow square, every side facing outwards) and Skirmish (loose, wide spacing). Shield-wall and schiltron soldiers with shields crouch and block much more often while standing.
- **Stances:**
  - Aggressive: attacks any enemy in range.
  - Defensive: fights only when the soldier or you are attacked. This is the default.
  - Passive: never fights unless ordered.
- **Squads:** assign the selection to squad 1 to 3, or select a squad. More squads (up to `squads.max`, default 6) and names are in the Squads book and at the War Table.

### Set points (signs)
Write a header on line 1 of any sign (standing, wall or hanging). Place them inside your castle, camp or town.

| Sign | Lines 2-4 | What it does |
|---|---|---|
| `[Rally Point]` | name, formation (e.g. `schiltron`) | Soldiers gather there in formation and hold |
| `[Guard Post]` | name, tags (`wall` = rampart/arrow-slit post), leash radius | Soldiers stand guard on the spot, chase intruders within the leash, then return. Archers on a guard post shoot from it and never climb down to chase |
| `[Patrol]` | route name, order number | All your `[Patrol]` signs with the same route name form a route. Soldiers walk its points in order, looping |
| `[Barracks Muster]` | name | Must be within 10 blocks of your barracks. New recruits from that barracks gather here. Its book has **Recruit** and **Muster all** |

- **Facing:** a standing sign looks where its writing faces. A wall sign looks toward the wall it hangs on, so a sign on the inside of a parapet makes the guard look over the wall. Use the book's ↻ or "me" button to turn a post.
- **Assigning:** select soldiers with the baton and right-click the sign with the baton. You can also right-click it empty-handed for its book, which lists the soldiers at the post (click `[x]` to stand one down) and your other soldiers (click `[+]` to post one). From the book you can also send a whole squad, change the formation, facing and leash, mark a guard post as a wall post, or rename the post.
- Posting a soldier on a guard post also makes it a **garrison** soldier with that post as its alarm station.
- Soldiers on a set point keep their watch while you are offline or far away, as long as any player is near (`posts.duty-without-owner`).
- Soldiers sent to a post more than 120 blocks away, or not currently in the world, report there directly instead of walking.
- Members of your kingdom with the kingdom `troops` permission may post their own soldiers at your posts.
- Breaking a sign removes the post. Its soldiers hold where they stand.

### The War Table
Write a Book & Quill, sign it with the title **War Table** and right-click an empty lectern with it (limit 2 per player). Right-click the lectern to open the book:
- **Overview:** soldiers, squads, the arrangement bound to the alarm, and buttons for New squad, Arrangements, Set points and Unsquadded soldiers.
- **One page per squad:** its order, formation, stance, facing (from the post's sign, or your own facing when you give the order) and garrison duty, each switched with a click. It also has:
  - **[Orders]:** Follow me, Hold fast, Hold here, Guard post X, Rally at Y, Patrol route Z, Attack-move to a post.
  - **[Select]:** selects the squad for the baton.
  - **[+Selected]:** puts your baton selection into the squad.
  - **[Disband]**, plus `[x]` next to each member to remove it from the squad.
- **Squads** are created and renamed with a writable book (no chat).
- **Arrangements:** **[+ Save current]** stores what every squad is doing right now (post, route, hold spot, formation, stance, garrison) under a name such as "Night Watch", "Siege Defence" or "Field March". **[Apply]** restores it with one click. **[⚑]** binds an arrangement to the castle alarm. Soldiers that are in no squad are not part of arrangements.

### Castle alarms
When a castle alarm bell rings (castles module):
1. If you bound an arrangement to the alarm, it is applied to your squad soldiers inside the castle radius.
2. Every other **garrison** soldier inside the castle radius runs to its own guard post. A soldier without one goes to the nearest guard post with room. Archers and crossbowmen take posts tagged `wall` first. If no post has room, the soldier goes to a rally point, or else holds where it stands.
3. Responding soldiers turn Aggressive. Garrisons of the castle owner's kingdom members respond too.

On the all-clear, every soldier that is still on its alarm order returns to its previous order and stance. Make soldiers garrison soldiers through a guard post, the squad's Garrison switch, or the bell button in a soldier's info menu.

### Your soldiers
- **Right-click a soldier empty-handed** to open its info menu: rank, XP, health, morale, damage, armour, wage, stance, order and gear slots. From here you can also give it single-unit orders, change its stance and squad, or dismiss it (shift-click).
- **Right-click with armour, a weapon, a shield or a banner** to equip it. Its old item comes back to you. Stats follow the gear:
  - Armour points use vanilla values.
  - Weapon damage is based on weapon type and tier.
  - A bow or crossbow makes any soldier shoot.
- **Morale (0 to 100):**
  - Drops when allies die nearby, when the soldier is badly hurt or outnumbered, and when wages go unpaid.
  - Standard bearers restore it.
  - Below 20, a soldier breaks and flees for about 10 seconds, then rallies.
- **Veterancy:** kills give XP. Ranks are Recruit, Soldier, Veteran and Elite, and each gives more health, damage and accuracy. The rank is shown in the soldier's name.
- **Wages:** paid every Minecraft dawn from your purse. If you can't pay, morale drops, and after 3 unpaid days soldiers start deserting. You are not charged while offline.
- **Persistence:** your soldiers are saved. They vanish when you are far away or offline and reappear where you left them. Soldiers that are following you catch up if you travel far on foot.
- **Death:** a soldier dies as one unit (the body and the horse share one health pool). Gear you handed it is dropped. Its recruit gear is lost.

### Bandit camps
Every so often a bandit camp appears 70 to 150 blocks from a player:
- It has tents, a campfire and a guarded chest, with 4 to 8 bandits and bandit archers.
- The chest is locked until every bandit is dead. Then it unlocks with coins, iron and a map, and the camp disappears a few minutes later.
- Camps nobody visits expire after 40 minutes.

Killing bandits or pirates (yourself or with your soldiers) counts toward contracts as `enemy_killed`. Clearing a camp counts as `bandit_camp_cleared`.

### Commands
| Command | Description |
|---|---|
| `/army recruit` | Opens the recruit menu if you are next to your barracks, otherwise lists types and prices |
| `/army list` | Your soldiers, their orders, positions and total daily wages |
| `/army select <all\|1-6>` | Select all soldiers or a squad |
| `/army follow`, `/army hold`, `/army orders` | Quick orders and the orders menu |
| `/army dismiss <selected\|squad <n>\|all confirm>` | Dismiss soldiers |
| `/army baton` | Get a command baton |
| `/army charter` | Buy a Barracks Charter |

Alias: `/soldiers`.

## Admin notes
- **Admin commands** (`medievalrealms.admin`):
  - `/army spawn <type> [faction|me|player]`: spawns where you look. NPC types default to their own faction, player types to you.
  - `/army camp`: forces a camp near you.
  - `/army camps [remove <id>]`
  - `/army payday`: charges wages now.
- **Custom items** (`/realm give`): `command_baton`, `barracks_charter`.
- **Permissions:**
  - `medievalrealms.soldiers.cap.<N>` raises the army cap (default `army.cap: 12`).
  - `medievalrealms.soldiers.barracks.<N>` raises the barracks limit.
  - A unit type can set `permission:` to require one for recruiting.
- **Data files:**
  - `data/soldiers/units.yml`: owned units, per-owner formation and unpaid days, last payday.
  - `data/soldiers/barracks.yml`
  - `data/soldiers/camps.yml`: camp chest locations, so a crash never leaves loot chests behind.
  - `data/soldiers/command.yml`: squads (name, formation, stance, garrison, order) and arrangements per player.
  - Set points and war tables are core stations (`data/core/stations.yml`). Their settings are in the station data: name, yaw, formation, leash, tags, route, index and barracks.
  - Unit orders store `post`, `route`, `waypoint`, slot, `leash` and `alarm`. Units also store `guard-post`, `garrison`, `alarm-castle` and `pre-alarm`, so an alarm survives a restart and the all-clear still restores the soldiers.
- **Station type ids:** `soldiers_rally`, `soldiers_guard`, `soldiers_patrol`, `soldiers_muster` and `soldiers_war_table` (lectern, book title "War Table").
- **Chunk loading:** posted soldiers stream in whenever any player is within `streaming.spawn-distance`. During an alarm, up to `alarm.max-ticket-chunks` chunks holding manned posts get a plugin ticket through `ChunkTickets`. Tickets are released on the all-clear, after `alarm.ticket-minutes`, or on disable.
- **Hostility:** player-owned soldiers never attack entities that `Factions.areAllies` reports as kingdom allies. Players and soldiers of kingdoms at war (`KingdomService.areAtWar`) count as provoking (`posts.attack-enemies-at-war`).
- **Entities are never persistent.** Unit entities are tagged `mr_unit` and barracks signs `mr_barracks_sign`. Leftovers are removed on enable and on chunk load. NPC units (bandits and pirates) are transient and never saved. Camps are wiped on shutdown.
- **How a unit works:**
  - An AI-less `Mannequin` (armour, optional skin from `skins:`) is teleported onto an invisible "brain" every tick. The brain is a Husk with all goals removed that pathfinds with Paper's Pathfinder API.
  - Peaceful worlds automatically use a WanderingTrader brain, because monsters are removed in peaceful. You can force this with `ai.brain-entity`.
  - Knights: the horse is the brain and the mannequin rides it.
  - All damage to either entity is cancelled and applied to the unit's own HP model, so each source hits once.
  - `UnitEntity` is the only class that knows about this, so it can be swapped later.
- **API:** `UnitService` is registered in `Services`.
  - `spawnUnit` returns the mannequin.
  - `factionOf` and `typeOf` work for the mannequin and for the brain/horse.
  - `orderFollow` lets several units follow one leader in a formation. Slots are assigned automatically, and the facing follows the leader's movement direction.
- **Performance:**
  - The AI runs every `ai.interval-ticks` (3), and targets are rescanned about every 10 ticks per unit, staggered.
  - Morale is updated once per second.
  - About 100 active units is a reasonable ceiling.

## API calls to double-check at compile time
- **Set points:**
  - `org.bukkit.block.data.Rotatable#getRotation()` for standing and hanging signs, and `Directional#getFacing()` for wall signs. `BlockFace#getDirection()`.
  - The `CastleAlarmEvent` getters as defined in `api/`.
These were written from memory against Paper 1.21.9+ / 26.x:
- **`Mannequin` (`org.bukkit.entity.Mannequin`):**
  - `setProfile(ResolvableProfile)`, `setImmovable(boolean)`, `setDescription(@Nullable Component)`. I assume `null` hides the "NPC" line.
  - `getEquipment()`.
  - Inherited: `swingMainHand()`, `playHurtAnimation(float)`, `setSneaking(boolean)` (used for the shield-wall crouch), `setGravity(false)`, `teleport(Location)`.
- **`ResolvableProfile`:**
  - `ResolvableProfile.resolvableProfile().name(String)`
  - `.addProperty(new ProfileProperty("textures", value, signature))`
  - `.build()`
- **`LivingEntity#setBodyYaw(float)`** in `UnitEntity.sync` (Paper body-yaw API). Remove it if it is missing; the yaw from teleporting is enough.
- **Spawning and brains:**
  - `World#spawn(Location, Class, boolean randomizeData, Consumer)`.
  - `Zombie#setShouldBurnInDay`, `WanderingTrader#setDespawnDelay(0)`.
  - `Mob#setLootTable(null)`, `Bukkit.getMobGoals().removeAllGoals(mob)`.
  - `Pathfinder#moveTo(Location|LivingEntity, double)`, `setCanFloat`, `setCanPassDoors`, `setCanOpenDoors`.
- **`HorseInventory#setArmor` / `setSaddle`.** In 1.21.5+ horse armour may only work through `EquipmentSlot.BODY`. If so, use `horse.getEquipment().setItem(EquipmentSlot.BODY, armor)`.
- **Arrows:** `World#spawnArrow(Location, Vector, float, float)`, `AbstractArrow#setDamage`, `setPierceLevel`, `setPickupStatus`.
- **`ProjectileHitEvent#setCancelled`** (it is Cancellable in modern Bukkit).
- **Visuals:** the mannequin is moved by teleporting every tick. Living entities have no `setTeleportDuration` (that is display-only), so smoothness relies on the client's built-in position interpolation, which also drives the walking animation. Check in game that this looks right.
