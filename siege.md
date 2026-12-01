# Siege Engines (`siege` module)

Trebuchets, ballistae, field cannons and battering rams built from vanilla blocks.
Package `com.medievalrealms.siege`, config `plugins/MedievalRealms/modules/siege.yml`,
data `plugins/MedievalRealms/data/siege/engines.yml`.

---

## Player guide

### Getting an engine
1. Open the **Siege Workshop**: right-click a player-built `[Siege Workshop]` sign, a **Siege Engineer** NPC, or use `/siege shop`.
2. Buy an **Engine Deed** (prices are in copper and charged through the realm economy). Ammunition and gunpowder are sold in the same menu. Click buys one bundle, shift-click buys four.
3. Hold the deed, look the way the engine should face, and **right-click the top of flat, open ground**. The engine needs roughly its own footprint of level ground with two blocks of headroom:

   | Engine | Footprint (W x L) |
   |---|---|
   | Trebuchet | 3 x 6 |
   | Ballista | 2.4 x 3 |
   | Field cannon | 2 x 4 |
   | Battering ram | 3.2 x 5 |

You can own a limited number of engines (default 4 total, 1 trebuchet, 2 ballistae, 2 cannons, 1 ram).

### Building a `[Siege Workshop]`
- Put a **crafting table** and an **anvil** within 4 blocks of a sign (configurable: `workshop.required-blocks`), then write `[Siege Workshop]` on line 1. Line 2 is an optional name. One workshop per player by default.
- Anyone who right-clicks the sign gets the normal siege shop at the normal prices. The owner gets **20%** of every sale (`workshop.owner-cut`), paid by the house. The rest of the price is still a money sink. Buying from your own workshop earns you nothing.
- If the owner is offline, the cut goes into the workshop's till. Sneak + right-click (owner) opens the ledger: **[Collect till]**, **[Open shop]**. Breaking the sign pays out the till. If the owner is offline at that moment, they get it when they next join (`data/siege/workshop_payouts.yml`).

### Manning an engine
- **Right-click the operator seat** (the spot behind or beside the engine) to sit down. Only the owner and players they trust can man it.
- **Sneak** to get off.
- The **action bar** shows the elevation, estimated range, reload or winding state, the selected ammo with its count (and gunpowder), and the engine's HP.
- **Aim with the mouse.** Turning your head swings the weapon within its traverse arc, and looking up or down sets the elevation.
- **Left-click** fires.
- **Ammo** comes from your inventory. The ammo in your main hand is used first, otherwise the first fitting ammo found. Creative players fire for free.

| Engine | Controls | Ammo | Notes |
|---|---|---|---|
| **Trebuchet** | Hold **S** to wind the counterweight, **A/D** to turn, mouse pitch = release angle (30-65 deg) | Trebuchet Stone, Fire Pot | Can't roll. Must be wound to at least 25% (more winding = longer range, up to ~200 blocks). Reloads in 10 s while the arm swings back. |
| **Ballista** | **W/S** to roll, **A/D** to turn | Ballista Bolt | Flat, fast and accurate. Bolts pass through up to 2 creatures. 4 s reload. |
| **Field Cannon** | **W/S** to roll, **A/D** to turn | Round Shot or Grapeshot, + 1 gunpowder per shot | Round shot explodes and wrecks engines and walls. Grapeshot fires 9 short-range pellets. 7 s reload. |
| **Battering Ram** | **W/S** to push, **A/D** to steer, **left-click** to swing | none | Up to 4 more crew can sit inside (right-click the ram's body). Each crew member holding W pushes it faster, and each extra crew member makes swings hit harder. |

### Battering ram vs. walls and gates
Each swing deals "block damage points" to the block in front of the ram head, and cracks appear for everyone nearby.
- A block's HP depends on its hardness. Doors, trapdoors and fence gates take double damage.
- When the HP runs out, the block breaks, but only if block damage is enabled on the server and the land isn't protected. The HUD says "warded" otherwise.
- Cracks heal after 30 s without a hit.
- A ram can also batter an enemy engine or knock back the creatures in front of it.

### Damage, repair, fire
- Engines have HP. Enemy engines, ship cannons, explosions and burning fire pots wear them down. At 0 HP an engine collapses and drops some materials.
- **Repair:** right-click the engine's body with **planks** (+20), **logs** (+60), **iron ingots** (+50) or an **iron block** (+400). You can't repair within 8 s of being hit. Repairing also puts out fires.
- **Fire pots** set fire around the impact (only where block damage and claims allow), set creatures ablaze, and make enemy engines burn for a few seconds.

### Commands
| Command | What it does |
|---|---|
| `/siege shop` | Open the Siege Workshop (can be disabled in config, so you have to visit an engineer). |
| `/siege pack` | Dismantle your engine back into its deed. Works while seated on it or standing within 6 blocks. Damage is kept on the deed. Not allowed within 15 s of the engine being hit. |
| `/siege trust <player> [all]` | Let a player man the engine you're at (or `all` your engines). |
| `/siege untrust <player> [all]` | Revoke that access. |
| `/siege list` | List your engines with their location and HP. |
| `/siege info` | Status of the nearest engine. |
| `/siege engineer [remove]` | *(admin)* Place a Siege Engineer NPC where you stand, or remove the nearest one. |
| `/siege remove` | *(admin)* Delete the nearest engine without a refund. |
| `/siege reload` | *(admin)* Reload `siege.yml`. |

### Items (for `/realm give`)
`siege_deed_trebuchet`, `siege_deed_ballista`, `siege_deed_cannon`, `siege_deed_ram`,
`siege_trebuchet_stone`, `siege_fire_pot`, `siege_ballista_bolt`, `siege_round_shot`, `siege_grapeshot`.
Cannons also use plain vanilla `GUNPOWDER`. Siege items can't be placed or used in crafting.

---

## Admin notes

- **Block damage** from stones, round shot and fire pots, and blocks broken by rams, all go through `Protection.canDamageBlock`. That requires `combat.block-damage.enabled: true` in `config.yml` (off by default) and land-claim permission for the operator.
- **Permissions:**
  - `medievalrealms.admin` gives the admin commands, lets you operate and pack any engine, and ignores limits.
  - `medievalrealms.siege.unlimited` ignores ownership limits only.
- **Persistence:** each engine saves its type, owner, trusted players, world/x/y/z/yaw, hp, wind and remaining reload to `data/siege/engines.yml`. The file is written on autosave, on place/pack/destroy, and on shutdown.
- **Models:** model entities are non-persistent. They spawn when a player comes within `visibility.spawn-radius` and the chunk is loaded, and despawn beyond `despawn-radius` or when the chunk unloads, unless someone is seated. Everything is removed on disable and rebuilt on enable.
- **Engineer NPCs** are ordinary persistent `Mannequin` entities tagged `mr_siege_engineer`. They survive restarts and are invulnerable.
- **Cross-module damage:**
  - Every engine is registered as a `HitTarget` (its `Obb` comes from the true model bounds), so ship and other projectiles stop on it.
  - Each engine also has a hidden armor stand (`mr_siege_hurtbox`, `setVisibleByDefault(false)`, owner set in `Keys.OWNER`), so `Combat.explode` / `Combat.damage` area damage from any module, and vanilla explosions, reach the engine. That damage is scaled by `damage.*-multiplier`.
  - Another module can also damage an engine directly:
    ```java
    if (hit.target() != null && hit.target().owner() instanceof com.medievalrealms.siege.SiegeEngine e) e.damage(amount, player);
    // or, without importing the class:
    com.medievalrealms.siege.SiegeModule.damageEngine(hit.target().owner(), amount, player);
    ```
  - Owners' and trusted players' own fire never damages their engines.
- **Progress:** `RealmProgressEvent` `siege_hit` / `<engine type>` / 1 fires (at most once per shot or volley) when a shot hits a hostile creature (`Enemy`, bandits/pirates, other factions), an enemy engine, or a foreign `HitTarget` such as a ship. It also fires for each ram swing that hits an enemy engine or a hostile creature.

## Implementation notes

- Moving parts are named groups (trebuchet arm, ballista/cannon aim group, ram log and ropes). They pivot about a group pivot. The engine writes each part's `Transformation` itself after `DisplayModel.setRotation` because `setPartRotation` only rotates a part about its own origin, which can't swing a multi-part arm around an axle. Wheels and the trebuchet winch drum are centred item displays spun with `DisplayModel.setPartRotation`. Parts that should look "unloaded" (stone in the sling, bolt on the stock) are hidden by setting their scale to near zero.
- Firing reads left clicks from `PlayerAnimationEvent` (ARM_SWING) while seated. Swings within 3 ticks of a right-click, entity interaction or item drop are ignored, so interacting doesn't fire the engine. `LEFT_CLICK_BLOCK` and block breaking are cancelled for seated players.
- WASD comes from `player.getCurrentInput()`, polled every 2 ticks.

## API calls to double-check at compile time
- `[Siege Workshop]` (`SiegeWorkshopStation`): uses only core `StationType`/`Stations`/`BookUI` plus `PlayerJoinEvent`. Nothing new from Paper.
These are written from memory against Paper 26.1:
- `org.bukkit.entity.Mannequin`: assumed to be a `LivingEntity` that can be spawned with `world.spawn(loc, Mannequin.class, ...)`. It uses `setRemoveWhenFarAway`, `setCollidable`, `getEquipment()` and `customName(Component)`. (`SiegeShop.spawnEngineer`)
- `org.bukkit.Input` from `Player#getCurrentInput()`: `isForward/isBackward/isLeft/isRight`.
- `Player#sendBlockDamage(Location, float, int sourceId)`. Progress 0 clears the crack; negative source ids are used to avoid entity-id clashes.
- `Entity#setVisibleByDefault(false)` on the hurtbox `ArmorStand`, plus `ArmorStand#setSmall/setBasePlate`. The design assumes a *visible* armor stand (hidden per client) still fires `EntityDamageEvent` when damaged. Adventure-mode attackers may be filtered by vanilla before the event fires.
- `Bukkit.getCurrentTick()`, `Bukkit.getOfflinePlayerIfCached(String)` (Paper).
- `Bukkit.getTag(Tag.REGISTRY_ITEMS, NamespacedKey.minecraft(name), Material.class)` for `#planks` / `#logs` repair keys.
- `Action#isRightClick()`, `PlayerAnimationEvent#getAnimationType()` / `PlayerAnimationType.ARM_SWING`.
- `Particle.BLOCK` with `BlockData`, `Particle.HAPPY_VILLAGER`, `Particle.LARGE_SMOKE`. Sounds used: `ITEM_CROSSBOW_LOADING_MIDDLE/END`, `ENTITY_ZOMBIE_ATTACK_WOODEN_DOOR/IRON_DOOR`, `ENTITY_ZOMBIE_BREAK_WOODEN_DOOR`, `ENTITY_PLAYER_ATTACK_SWEEP/NODAMAGE/STRONG`, `ITEM_FIRECHARGE_USE`, `BLOCK_PISTON_CONTRACT`.
- JOML `Quaternionf#rotationTo(fx,fy,fz,tx,ty,tz)`, `rotationX/rotationZ`, `transform(Vector3fc, Vector3f)`.
- `org.bukkit.entity.Enemy` (hostile-mob marker interface).
- Visual check: `ItemDisplay` block items (wheels, sling stone) are assumed to render at full block size, centred on the entity (default `NONE` transform).
