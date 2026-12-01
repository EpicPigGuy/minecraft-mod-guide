# Castles

Players build their own castles. You set everything up with signs, lecterns and book menus, so there are no chat commands.
Config: `plugins/MedievalRealms/modules/castles.yml`. Data: `data/castles/castles.yml` (castles, operators, ledger) and
`data/castles/gates.yml` (gate block snapshots and states).

## Founding a castle
- **Sign:** line 1 `[Castle]`, line 2 the name, line 3 the radius (default 48, range 16–96), line 4 `kingdom` to pledge it
  to your kingdom (you must be the ruler or have the kingdom's `claim` right).
- **Lectern:** write a Book & Quill with the castle's name on page 1. You can add a radius number and/or the word
  `kingdom` on later pages. Sign it with the title **Castle Charter** and right-click an empty lectern with it.
- Founding costs `castles.found-cost` copper. Castles cannot overlap, and each player has a limit (`max-per-player`).
- Right-click the sign or lectern to open the **castle book**. It shows the lord, realm, radius and alarm state.
  Its buttons: raise the alarm or sound the all-clear, rename (you write the new name in a temporary book), auto-close gates
  on alarm (on/off), operators (grant players standing near you or by name, revoke), pledge to or release from your realm,
  the ledger, a gate list with Open/Close buttons, a defense summary, and "Light the beacons".
- **Who may operate** gates, bells, murder holes and braziers: the owner, the castle's operators, the ruler of the pledged
  kingdom, and members of that kingdom who have the `gate` right. **Who may manage** (rename, operators, pledge, repairs,
  breaking defenses): the owner, the kingdom ruler, and admins.
- Breaking the castle sign or lectern dissolves the castle. Its defenses stay in the world. They come back under a castle's
  control as soon as a new castle is founded around them, because the owning castle is looked up by location every time.

## Gates (built from your own blocks)
1. Build the gate in the doorway from allowed blocks: fences, planks, logs, wooden slabs and trapdoors, iron bars,
   chains, iron blocks or walls (`gates.materials`). You can build it **closed**, or **open** if you write `open` on
   the sign. Keep a stone border around it: the scan follows every connected allowed block, up to `max-blocks`.
2. Hang a sign **on the wall beside the gate**, within 2 blocks of it. Don't hang it on the gate itself, because it would
   fall off when the gate moves.
   - `[Portcullis]`: slides **up**. Lines 2–3 can hold a number, the lift height (default: the gate's height).
     Raised parts that would end up inside the wall are tucked away and show up again when the portcullis closes.
   - `[Drawbridge]`: lowers outward and becomes a walkable deck. Lines 2–3 give the direction it lowers
     (`north/south/east/west`). If you leave them blank, it lowers the way you were facing when you wrote the sign.
   - `[Gate]`: double doors that swing toward the direction on lines 2–3 (default: your facing). Add `left` or
     `right` for a single door hinged on that side.
   - `[Secret Door]`: built from bookshelves. It sinks into the floor and leaves the doorway empty.
   - Line 4 is an optional name.
3. **Operating:** right-click the sign to toggle it. Sneak + right-click opens the gate book (status, HP, auto-close,
   repair, unlink switches).
   - **Lever or button:** hold a lever or button, right-click the gate sign, then place it within `link-range` blocks
     within 30 s. Anyone can see the switch, but it only works for castle operators. For everyone else the lever won't move.
   - **Secret door key:** hold a book, right-click the `[Secret Door]` sign, then click a lectern. Right-clicking that
     lectern toggles the door. Sneak + right-click reads the lectern normally.
   - Redstone power does **not** move gates. This is on purpose, so enemies can't open them with a wire.
4. **Animation:** the moving blocks are BlockDisplay entities. The portcullis slides, the drawbridge rotates about its
   bottom outer edge, and gate leaves swing on their hinges. Real blocks are removed when movement starts and placed at
   the end position when it finishes, so collisions stay real. Creatures where a block lands take `crush-damage` and get
   pushed aside. Water or plants that the gate replaces are remembered and put back when the gate moves away.
5. **Protection and siege:** players cannot break gate blocks by hand (break the sign to dismantle the gate). Pistons,
   fire and endermen cannot touch them either. Vanilla TNT does not pop gate blocks unless
   `vanilla-explosions-break-gates: true`. Instead, gates have **HP** (`gates.hp.<type>`):
   - Siege and ship projectiles hit the gate through `HitTarget` (multipliers per ammo kind).
   - Closed gates contain invisible hurtbox armor stands. Battering rams (which hit "creatures in front"), siege blasts
     and TNT damage the gate through them.
   - At 0 HP the gate is **breached**: its blocks shatter and it stops working until someone repairs it in the gate book
     (copper per missing HP, per destroyed block, plus a rebuild fee). Repairs bring back every block.
   - If gate blocks disappear any other way, the gate is weakened. When more than half its blocks are gone, it counts as
     breached.
   - A gate under attack warns the castle's members and raises the alarm (unless `alarm.raise-on-gate-attack: false`).

## Other defenses (signs must stand inside a castle)
- `[Murder Hole]`: place it beside an opening in the floor with open air below. Operators right-click it to pour
  boiling oil. The pour damages and ignites everything in the column below (3×3 by default), with a cooldown.
  It uses, in this order: a nearby **lava cauldron** (emptied), a **water cauldron over a fire, campfire or magma**
  (one level, weaker), or a **Pot of Boiling Pitch** (`pitch_pot`; crafted from coal or charcoal, a honey bottle and a
  flower pot, which makes 2) or a lava bucket from the pourer's inventory. Damage respects factions and PvP rules.
- `[Arrow Slit]`: place it beside a one-block gap in a wall. Castle members within 2 blocks shoot with true aim, more
  arrow speed and +30% damage. Incoming arrows often glance off (60%), and the rest do half damage.
- `[Alarm Bell]`: place it within 2 blocks of a vanilla bell. When an operator rings the bell, it fires
  `CastleAlarmEvent(raised=true)` with the castle's centre and full radius, closes every auto-close gate (if the castle
  has auto-close on), tolls every alarm bell in the castle, shows members a red boss bar and lights the braziers.
  Ringing again, or waiting for the timeout (`alarm.timeout-seconds`), sounds the all-clear and fires
  `CastleAlarmEvent(raised=false)`. Strangers ringing the bell do nothing. Redstone ringing counts if
  `redstone-rings-alarm` is on.
- `[Brazier]`: place it beside a campfire, or beside netherrack, magma or soul sand with air on top. Right-click to light
  it or put it out. A lit signal spreads hop by hop (2 s per hop) to braziers of **allied castles** within
  `relay-range`, and their members are told. Allied means: the same owner, the same kingdom, or allied kingdoms that are
  not at war. Signal fires go out after `burn-seconds`.
- **Gatehouse Ledger:** write a book titled `Gatehouse Ledger` and set it on a lectern inside the castle. Right-click
  it to read the castle log (gate use, alarms, breaches, repairs, operators). The castle book also has the ledger.

## Admin notes
- Admins (`medievalrealms.admin`) can operate, manage and break everything, and they skip founding costs and limits.
- `/realm give <player> pitch_pot` gives Pots of Pitch.
- Animations finish instantly when a chunk unloads or the plugin disables. A gate saved in the middle of moving
  (crash) finishes its move on the next start. Blocks that already exist are adopted, never duplicated.
- If the gate sign is broken, the gate's blocks stay where they are. Parts tucked away inside walls drop as items.

## Integration notes
- `CastleAlarmEvent` uses the castle's id (the founding station's UUID), its pledged kingdom, its owner, its centre and
  its full radius. raised=false fires on all-clear, timeout and when the castle is dissolved.
- The siege module's ram also tries to break the gate block itself. `Protection.canDamageBlock` is refused for gate
  blocks, so the ram may show "(warded)" while the gate still takes HP through its hurtbox. A siege-side special case
  could hide that message: `hit.target().owner()` / the hurtbox tag `mr_castle_hurtbox`.

## API calls to double-check at compile time
- `Block#isReplaceable()`, `World#getNearbyPlayers(Location,double)`, `Bukkit.getOfflinePlayerIfCached(String)`
- `org.bukkit.event.block.BellRingEvent#getEntity()`, `org.bukkit.block.Bell#ring()`
- `BlockDisplay#setBlock`, `Display#setInterpolationDelay/Duration`, `Display#setTransformation`,
  `org.bukkit.util.Transformation(Vector3f, Quaternionf, Vector3f, Quaternionf)`
- `Entity#setVisibleByDefault(false)` (also used by siege), `AbstractArrow#getDamage/setDamage`
- `Bukkit.getTag(Tag.REGISTRY_BLOCKS, NamespacedKey, Material.class)`, `Orientable#getAxes`, `Directional#getFaces`,
  `MultipleFacing#getAllowedFaces`
- `Particle.FALLING_LAVA`, `Particle.CAMPFIRE_SIGNAL_SMOKE`, `Sound.BLOCK_BELL_RESONATE`, `Sound.BLOCK_GRINDSTONE_USE`
- `BossBar.Overlay.NOTCHED_10`, `Player#showBossBar/hideBossBar`
