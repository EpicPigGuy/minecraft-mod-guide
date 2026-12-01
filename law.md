# Law & Order (`law`)

Crime, witnesses, bounties and justice. Everything is set up with signs, a lectern book and items.

## Where the law holds
- **Kingdom claims** (kingdoms module): the kingdom's laws apply, fines and bounties use the kingdom treasury.
- **Watchhouse lands**: in unclaimed land, a `[Watchhouse]` sign makes a lordship over its radius. The lord's
  "purse" (filled at the watchhouse) acts as the treasury.
- Everywhere else is lawless wilds.

## Crimes
| Crime | Detected when |
|---|---|
| Murder | killing a player (not wanted here, not at war), or a citizen's unit/animal (reduced infamy) |
| Theft | opening a container you have no right to (kingdom "container" right; in lordships a container placed by someone else) — other modules may report too |
| Assault | hurting a player who didn't hit you first |
| Arson | flint & steel / fire charge / lava without "build" right (fireplaces on netherrack etc. are fine) |
| Trespass | being in a land that banished you, or whose kingdom is at war with yours |

**Witnesses:** a crime only counts if another player with line of sight, a guard unit of the land or a watchhouse
in range saw it. Otherwise it is secret ("No one saw that..."). Invisibility shrinks witness ranges.

Known crimes add **infamy** (wanted level 1–5 stars), a **fine**, and an automatic **bounty** paid out of the
land's treasury. Infamy fades after a quiet spell. Wanted players **glow** while watchmen (lawkeepers, guards,
watchhouses) are nearby, and the land's soldier units attack them.

## Stations
- `[Watchhouse]` sign — needs a bell and a lantern/torch/campfire within 4 blocks. Line 2: radius (default 40).
  Inside a kingdom claim only lawkeepers can build one (it acts as a witness); in the wilds it founds your lordship.
  Right-click: info, purse, wanted list, laws.
- **Book of Laws** — write a Book & Quill, sign it with the title `Book of Laws` (first page = preamble) and
  right-click an empty lectern. Requires the kingdom's ruler or "law" right (inside your claims) or owning a
  watchhouse lordship. Right-click: everyone can read the fines; lawkeepers toggle crimes, change fines, pardon
  the wanted, banish/unbanish people. Wanted players can pay their fine here to clear their name.
- `[Bounty Board]` sign — anyone. Lists everyone with a price on their head (hover for details). **[Post a bounty]**:
  pick or write a target, choose an amount, write the reason in a book. The coin is held until claimed or expired.
- `[Stocks]` sign — lawkeepers, needs a fence/trapdoor within 2 blocks. Short sentences, one prisoner, rooted in front
  of the sign; snowballs and eggs may be thrown at them.
- `[Gaol]` sign — lawkeepers, needs 3+ iron bars/iron doors within 6 blocks. After writing the sign, right-click the
  floor inside the cell (or use **[Mark the cell]** later). Sells Shackles. Lists prisoners with **[Bail]** buttons.

## Bounty hunting
- Kill someone with a bounty → you collect all of it (`bounty_claimed` progress event). Their infamy is halved.
- **Shackles** (`law_shackles`; craft iron ingot + tripwire hook + iron ingot, or buy at a Gaol): right-click a
  wanted player at ≤35% health. They're slowed, can't fight or use things and are dragged along. Bring them to a
  `[Gaol]`/`[Stocks]` sign and right-click it: you get the bounties +25% bonus (from the gaol's treasury) and
  they serve a sentence based on their total infamy. Prisoners may struggle free by sneaking repeatedly.
  A shackled player who logs out is sent to the nearest gaol.
- Sentences only tick while online. Prisoners can't teleport out, are pulled back to the cell, and can pay bail
  (all fines + base bail; sneak+right-click with empty hand opens their sentence book). Anyone can pay bail at the
  sign. Serving or bail clears all records. Fines go to the treasuries of the lands that were wronged.

## For other modules
```java
boolean known = com.medievalrealms.law.LawModule.reportCrime(UUID offender, String crime, Location where, @Nullable UUID victim);
// crime: "murder" | "theft" | "assault" | "arson" | "trespass"; main thread only; false if module off/unwitnessed
```

## Admin
`/law wanted | pardon <player> | release <player> | info <player> | reload` (perm `medievalrealms.admin`).
Data: `data/law/records.yml`. Config: `modules/law.yml`.

## API calls to double-check at compile time
- `Bukkit.getOfflinePlayerIfCached(String)`, `World#getNearbyLivingEntities(Location, double)`,
  `World#rayTraceBlocks(Location, Vector, double, FluidCollisionMode, boolean)`
- `PotionEffectType.SLOWNESS / WEAKNESS / MINING_FATIGUE / INVISIBILITY`, `Attribute.MAX_HEALTH`
- `Sound.ITEM_ARMOR_EQUIP_IRON`, `Sound.UI_CARTOGRAPHY_TABLE_TAKE_RESULT`, `Sound.BLOCK_IRON_DOOR_CLOSE`
- `org.bukkit.block.data.type.HangingSign / WallHangingSign`, `PlayerRespawnEvent#setRespawnLocation`
- `PlayerBucketEmptyEvent#getBlock`, `BlockIgniteEvent.IgniteCause.FLINT_AND_STEEL/FIREBALL`
- Per-viewer glowing has no stable API, so wanted players glow globally while a watchman is near.
- Guards are ordered with `UnitService.orderAttack`; pardoned targets get `orderHold`.
