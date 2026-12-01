# Wars

Module id `wars`, package `com.medievalrealms.wars`, config `modules/wars.yml`.
Declared wars between kingdoms and free towns, modelled on the Lands plugin's wars.
A **party** is a kingdom, or a town that owes fealty to no kingdom. Towns inside a kingdom always fight as their kingdom.

## Player guide

### Declaring war
You need the right of war: the ruler or a court rank with `war` in a kingdom, or the lord of a free town. There are four ways to declare:
- **The war room**: `/war` → *Declare war* → pick the foe → *Proclaim war*.
- **The Herald's Scroll**: write a Book & Quill with the foe's name (a realm's name or a town's name) on page 1. Sign it with the title **Declaration of War** and right-click an empty lectern in your own land.
  The lectern becomes your realm's **War Table**. If page 1 is blank, the lectern only becomes a War Table and no war is declared.
- **The Royal Charter**: Diplomacy → *realm* → *[Declare war]*.
- **The command**: `/war declare <realm or town>`. It opens the same confirmation.

Naming a town that belongs to a kingdom declares war on the whole kingdom.

Every declaration must meet these rules (all in `declare.*`):
- It costs `cost` from your treasury (kingdom treasury or town chest).
- At least `min-online-attackers` of your folk and `min-online-defenders` of theirs must be online.
- You must wait `cooldown-hours` between declarations.
- Each party can be in at most `max-wars-per-party` wars at once.
- The target must not be under a **truce**. If `truce.blocks-declaring` is on, your own truce stops you too.
- You cannot declare on an ally (`refuse-allies`). End the alliance at your charter first.

### The course of a war
1. **Preparation** lasts `phases.preparation-minutes`, one day by default. Heralds announce it, both sides get titles and pigeon letters (if the pigeons module is on), and reminders go out at `phases.announce-minutes`.
   Kingdoms allied with either side are **summoned**: their leaders get a book with *[Join the war]* / *[Stay out]*, a letter, and the prompt again when they log in. They can also answer in the war room or with `/war join`.
   Allies can join until the fighting starts (`allies.join-during-active` lets them join later). A realm allied with both sides is not summoned.
2. **Active war** lasts `phases.duration-minutes`. Fighters of both sides see a boss bar with the tally and the time left (`/war hud` hides it).
3. **The end** comes in one of these ways:
   - **Points**: when time runs out, the side with more points wins. A tie is a draw, or a win for the defender if `outcome.tie: defender`.
   - **Point cap**: the first side to reach `points.cap` wins at once.
   - **Surrender**: a leader of a primary party clicks *Surrender* in the war room, or types `/war surrender`.
   - **Peace**: one leader sues for peace and the other accepts, in the war room or with `/war peace`. Peace between two kingdoms made through the charter's envoys works too.
   - **Forfeit**: one primary party falls, or a free town at war swears fealty to a kingdom.

### War points
| Deed | Points (`points.*`) |
|---|---|
| Killing a fighter of the enemy side | `player-kill` (no points for killing the same player again within `repeat-kill-seconds`) |
| Killing an enemy's soldier unit (soldiers module) | `unit-kill` |
| A siege engine hit on a foe near enemy land (siege module's `siege_hit`) | `siege-hit`, at most `siege-hits-per-minute` per player; the shooter must be within `siege-hit-radius-chunks` of enemy land or an enemy fighter |
| Capturing land with a War Banner | `flag-capture` |
| Tearing down an enemy War Banner | `flag-defended` |
| Logging out while combat-tagged | minus `combat-log-penalty` for your side |

### War Banners (capture flags)
- Buy one in the war room or with `/war banner` (`capture.banner-cost`, from your purse) while your realm is at war.
  It carries your **coat of arms** if you registered one with the heraldry module. Otherwise it is a `capture.default-banner`.
- During the active war, right-click the top of the ground inside an **enemy claim**. The banner rises on a fence post.
- Stay within `capture.radius` blocks of it. Comrades near the banner speed it up (`speed-per-extra`). Enemy fighters near it **contest** it and halt the progress.
  If no comrade is near for `abandon-seconds`, the banner falls. A boss bar shows the progress to everyone nearby, and particles mark the banner and its hold radius.
- **Defenders** break the banner or its post to stop the capture and earn `flag-defended`. The banner drops as loot (`drop-when-broken`).
  The bearer's side can take it down too, which gives the banner back. Players outside the war cannot touch it. Explosions, pistons and water cannot remove it.
- Success scores `flag-capture`. Each chunk can be captured only once per war. If `capture.transfer-chunk` is on, the chunk goes to the bearer's town. Core (founding) chunks never change hands.
- Limits: one banner per bearer, `max-per-side` banners per side at once, and at least `min-defenders-online` defenders online.

### Siege-only damage
With `block-damage.mode: siege` (the default), enemies cannot break or place blocks by hand in your land during a war. Only siege engines, rams, cannons and module explosions can damage your walls. These go through `Protection.canDamageBlock` / `Combat.explode`, and the kingdoms module lets enemies pass those test events.
With `strict: true`, the module also refuses hand breaking and placing by enemies even if a town's `enemy` role would allow it.
Siege engines may still be assembled on enemy ground, because that also uses a `Protection.canBuild` test event.
Enemy fighters can always fight inside claims, whatever the town's `pvp` flag says (kingdoms' `war.pvp-ignores-flags`, on by default).

### Tribute and truces
- The losing primary party pays the winner's treasury `tribute.loss-percent` of its treasury, or `tribute.surrender-percent` when it surrenders. `tribute.max` caps the payment. Peace, draws and forfeits pay nothing.
- Afterwards the loser gets a **truce**, a war shield of `truce.loser-days`. The winner gets `winner-days`, both sides get `draw-days` after a draw, and both get `peace-days` after a peace. No one can declare war on a shielded party.
- The **Chronicle of wars** (war room, War Table, `/war chronicle`) lists the last 20 endings.

### Combat tag
Hitting a player, or being hit by one, tags both of you for `tag.seconds`. Blows to or from soldier units also tag you if `tag.units` is on. If `only-war-enemies` is on, only fights between war enemies tag. While tagged:
- You cannot use the town spawn, teleports with causes in `blocked-teleports`, or commands in `blocked-commands`. The travel module's waystones should check `WarsModule.isTagged`.
- Flying is taken away (`disable-flight`) and elytras will not open (`disable-elytra`).
- Logging out is punished (`logout-penalty`). With `kill` you die where you stand, and the last attacker gets the kill points. With `drop` your inventory spills. With `none` nothing happens. Kicks are never punished, and neither are admins.

### War Table
Right-click a War Table to see your realm's wars, truce and links: the war room, *Write a declaration* (leaders), and the chronicle.
The owner, admins and the realm's leaders can break it.

### Commands
- `/war` (alias `/warfare`) opens the war room. Subcommands:
  - `declare [realm|town]`, `surrender [foe]`, `peace [foe]`, `join [ally]`
  - `info [foe]`, `list`, `banner`, `hud`, `chronicle`
- `/waradmin` (needs `medievalrealms.admin`):
  - wars: `list`, `end <id> <attacker|defender|draw>`, `cancel <id>` (ends as peace), `start <id>` (skips the preparation), `points <id> <attacker|defender> <n>`
  - other: `truce <days> <realm|town>`, `untag <player>`, `banner`, `reload`

### Items (`/realm give`)
- `war_banner`: a War Banner (the default banner; bought ones carry the buyer's arms).

## Admin notes
- Data is stored in `data/wars/wars.yml`: live wars, points, fighters, allies, summons, captured chunks, truces, declaration times and the chronicle.
  It is saved on every change, every 5 minutes, and on disable. Combat tags and banners being raised are not persisted. On disable, raised banners are taken down and dropped as items.
- The kingdoms module asks `WarService` whether parties are enemies. A war only counts as "war" there (the `enemy` relation role, PvP, raiding, border colours) once it is **active**.
  Old charter wars (`Kingdom.wars`) are still honoured. New charter declarations go through this module while it is enabled.
- `block-damage.mode` overrides kingdoms' `war.raid-mode`. Set it to `kingdoms` to leave the choice to kingdoms.yml (default there: `siege`).
- Free towns have no allies. Only kingdom alliances (charter diplomacy) summon allies.

## For other modules
- `Services.get(WarService.class)`:
  - parties: `partyOf(uuid)`, `partyOfTown(townId)`, `partyName(party)`
  - wars: `areEnemies(a, b)`, `playersAtWar(a, b)`, `warDeclared(a, b)`, `status(a, b)`, `enemiesOf(party)`, `declare(player, party)`, `makePeace(a, b)`, `hasTruce(party)`
  - combat tag: `isTagged(uuid)`, `tagRemaining(uuid)`, `tag(uuid)`
  - `raidMode()`
- `WarsModule.isTagged(UUID)` (public static) for code that should not depend on the service, such as waystone teleports.
- Progress events (`RealmProgressEvent`):
  - `war_won` / enemy party id / 1 and `war_lost` / enemy party id / 1, for every online fighter of each side when a war ends by points, cap or surrender. Peace fires neither.
  - `flag_captured` / town id of the captured chunk / points, for the bearer.
- New `TownService` default methods (implemented by kingdoms): `transferClaim(Location, toTownId)` and `isCoreClaim(Location)`.

## API calls to double-check at compile time
- Adventure: `BossBar.bossBar(Component, float, BossBar.Color, BossBar.Overlay)`, `BossBar#name/progress/color` setters, `Player#showBossBar/hideBossBar`, `Title.title(..., Title.Times.times(Duration, Duration, Duration))`, `Player#showTitle`.
- `PlayerQuitEvent#getReason()` / `PlayerQuitEvent.QuitReason.KICKED` (Paper).
- `EntityToggleGlideEvent#isGliding()`, `PlayerToggleFlightEvent#isFlying()`, `Player#setGliding(false)`.
- `org.bukkit.block.Banner#setPatterns(List<Pattern>)`, `BannerMeta#getPatterns()`, `Rotatable#setRotation(BlockFace)` with the 16 banner faces, `Block#setType(Material, boolean)`, `BlockState#update(boolean, boolean)`.
- `Tag.BANNERS`, `Tag.FENCES`, `Particle.DUST` + `Particle.DustOptions`, `Particle.FIREWORK`, `Particle.LARGE_SMOKE`, `Particle.CLOUD`, `Sound.EVENT_RAID_HORN`, `Sound.UI_TOAST_CHALLENGE_COMPLETE`, `Material.GOAT_HORN`.
- `ConfigurationSection#getLongList`, `List#getFirst` (Java 21).
- `LivingEntity#getKiller()`, `Entity#getLastDamageCause()`, `PlayerDeathEvent#getEntity()` returning `Player`.
- `Bukkit.broadcast(Component)`, `World#dropItemNaturally`.
