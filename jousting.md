# Jousting

Players build their own jousting lists, hold tournaments, and wager on the bouts. Everything is done
through signs and book menus. The only command is the admin `/joust`.

## Building the lists
1. Build the **tilt**: a straight line of fence blocks at least `lists.min-tilt-length` long (default 12,
   at most 80).
2. Leave the **riding lanes** clear on both sides of the tilt: `lane-offset` blocks wide (default 2) and
   2 blocks high, for the full length.
3. Place a sign within 4 blocks of the tilt and write `[Lists]` on line 1. Line 2 is an optional name.
   The sign tells you where the two start ends are. They are `start-gap` blocks beyond each end of the
   tilt, one on each side, so each rider has the tilt on their left.
4. Optional **stands**: stairs and slabs within 12 blocks are counted as seats and shown in the book.

## Tournaments
- The owner right-clicks the sign and clicks **Proclaim a tournament**. Click the fee, prize and entrant
  count to change them, then click **Proclaim Joust** or **Proclaim Melee**. The prize is taken from your
  purse straight away.
- To enter, right-click the `[Lists]` sign and click **Enter the lists**, or sneak and right-click it.
  This pays the entry fee. You can **Withdraw** for a refund until the tournament begins.
- The host clicks **Begin** once there are at least 2 entrants. Entrants are shuffled into a
  single-elimination bracket. With an odd number of riders, one gets a bye.
- **Calling a match:** both riders get a message telling them where their end is. Each rider must be
  mounted on a horse (any `AbstractHorse`) with a lance in the main hand, inside their start zone, within
  `call-to-arms-seconds`. A rider who doesn't arrive in time forfeits.
- **Countdown, then CHARGE.** Leaving your zone during the countdown is a false start, and the countdown
  restarts.
- **Hits:** once the riders are within `strike-window` blocks of each other along the tilt, each rider
  gets one strike per pass. The strike lands if your view ray passes close enough to the opponent's
  **helm** (3 points), **shield** (2 points; the shield side faces the tilt) or **body** (1 point), within
  `reach`. You also need:
  - at least `min-speed` of gallop speed
  - to be on your own side of the tilt (crossing it is a foul, so no strike)
- **Force:** strike force = gallop speed × horse factor × lance quality × a random factor.
  - A shattered lance gives +1 point. It throws cosmetic wood shards, and the lance is only used up if
    `lance.consume-on-break` is on.
  - Unhorsing gives +5 points and by default wins the bout at once. The loser is dismounted and pushed
    back, but not hurt.
  - Riders and their horses in a running bout take no damage.
- **Bouts** last `passes` passes (default 3). Highest points wins. A tie gives up to `max-extra-passes`
  more passes. If it's still tied, more hits wins, and then a coin flip decides.
- **Prizes:** the champion gets the purse (entry fees + prize), minus the host's cut (`host-cut`). The
  runner-up gets `runner-up-share` of it. Money owed to offline players is paid when they next join.
- **Spectators** within `spectator-radius` see a boss bar with the score, the pass number and the phase,
  plus announcements in chat.
- **Melee mode:** the countdown starts when the host clicks Begin. Fighters must stay within
  `melee.radius` of the tilt.
  - A hit that would kill instead makes the fighter yield, left at low health.
  - The last fighter standing wins. When the timer runs out, the fighter with the most hit points wins.
  - This uses normal PvP, so world PvP and claim rules still apply.

## Lances
Lances are custom items. Their `material` is set in the config and defaults to STICK.

| Item id | Quality |
|---|---|
| `lance_crude` | 0 |
| `lance` | 1 (crafted: iron ingot at the tip, sticks in a diagonal) |
| `lance_fine` | 2 |
| `lance_masterwork` | 3 |

Any custom item whose id contains "lance" counts as a lance. Its quality comes from the PDC key
`medievalrealms:jousting_lance_quality`, or from any numeric `*quality*` PDC key another module puts on
it (for example forging).

## Wagers
Place a `[Wager]` sign within `wagers.max-distance` of a `[Lists]` sign. Right-click it to see the bout
being called, each rider's stake and the current odds, then click an amount to back a rider.
- Wagers close at the first CHARGE. Riders can't bet on their own bout.
- Payout is pari-mutuel: the whole pool, minus the sign owner's `house-cut`, is shared among those who
  backed the winner, in proportion to their stakes.
- If nobody backed the winner, or the bout is cancelled, every wager is refunded.

## Progress events
- `joust_point` / tournament id / points: fired for each scoring lance hit, and for each fighter beaten
  down in a melee.
- `joust_won` / tournament id / 1: fired for the champion.

## Admin
- `/joust list`: lists running tournaments.
- `/joust cancelall`: cancels every tournament and refunds all fees and prizes.
- `/joust reload`: reloads the config.
- Give items with `/realm give <player> lance_fine`.

Saved data lives in `data/jousting/state.yml`: tournaments (entrants, bracket, fees), the roll of
champions, win counts and money owed to offline players. A bout interrupted by a restart starts again at
the call to arms. Wagers are refunded on shutdown. A melee interrupted by a restart goes back to
registration.

## API calls to double-check at compile time
- `Tag.FENCES`, `Block#isPassable()`, `org.bukkit.block.data.type.Stairs/Slab`
- `Attribute.MOVEMENT_SPEED`, `Attribute.MAX_HEALTH`, `AttributeInstance#getBaseValue()` (read only;
  horse attributes are never changed)
- `Particle.BLOCK` with `Material.OAK_PLANKS.createBlockData()`, `Particle.FIREWORK`,
  `Particle.HAPPY_VILLAGER`
- `Sound.EVENT_RAID_HORN`, `Sound.ITEM_SHIELD_BLOCK`, `Sound.ITEM_SHIELD_BREAK`,
  `Sound.ENTITY_ZOMBIE_BREAK_WOODEN_DOOR`, `Sound.ENTITY_HORSE_ANGRY`,
  `Sound.UI_TOAST_CHALLENGE_COMPLETE`
- Adventure `BossBar.bossBar(...)`, `Player#showBossBar/hideBossBar`, `Title.Times.times(...)`
- `Player#leaveVehicle()`, `Entity#setFallDistance(float)` (passed `0`), `ConfigurationSection#getLongList`
- `List#getFirst/getLast/addFirst/removeLast` (Java 21+)
