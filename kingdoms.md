# Towns, kingdoms, land claims and nobility

Module id `kingdoms`, package `com.medievalrealms.kingdoms`, config `modules/kingdoms.yml`.
The model follows the Lands plugin: a **town** (Lands' "land") owns chunks, members, roles, plots, flags and a town chest.
A **kingdom** (Lands' "nation") is a union of towns. Its capital town's lord is the ruler.
Everything can be done with signs, books, items and chest menus. `/town` and `/kingdom` are shortcuts that open the same menus.

## Player guide

### Founding a town
- Put up a sign with `[Town]` on line 1 and the town's name on lines 2-3. Or stand on the spot and type `/town create <name>`.
- This costs `towns.founding.cost` from your purse. You must not belong to a town already.
  The chunk is claimed, plus `towns.founding.initial-radius` rings of chunks around it. No other town may lie within `towns.founding.min-distance-chunks`.
- You become the town's **lord**. A player belongs to one town at most.
- A `[Town]` sign that a member puts up inside their own town becomes a **town board**. Right-clicking any town board opens the town's **book menu**. Breaking a board never disbands the town.

### The town menu (`/town`)
A chest menu, like Lands' GUI:
- **Info** (the bell): rank, lord, your role, realm, members, land, chest, taxes, upkeep, and any ruin.
- **Rank**, **Upkeep** and **Production & storehouse**: see the sections below.
- **Members**: click a member's head to give a role, expel them (`kick`) or make them lord (lord only).
  You can also invite online players (`invite`), manage **trusted visitors** (`trust`), and buy a **Writ of Citizenship**.
- **Roles**: the town's member roles and the relation roles. Click one to toggle its flags (`roles`).
  Rules: you may only edit roles below your own weight, and you cannot grant a flag you do not hold. The lord can create, rename, reorder and delete roles and set the default role.
- **Natural flags**: toggle what nature may do in the town (`flags`).
- **Plots**: list, create and edit plots (see below).
- **Bank**: deposit into the town chest, withdraw (`withdraw`), raise or lower the daily member tax (`set_taxes`), pay your own debt. The ledger is in the gold block's lore.
- **Claims**: a 9×5 chunk map with north up. Click wild land to claim it (`claim`) and your own land to release it. Founding land cannot be released.
- **Kingdom**: your realm's info and royal book, paying tax arrears, renouncing fealty (lord, not the capital), answering a realm's invitation (left-click accepts, right-click declines), or founding a realm.
- **Town spawn**: left-click to travel there (`teleport` flag, with a cooldown), right-click to set it where you stand (`set_spawn`).
- **Surveyor's Rod**, the **town book**, and **leave/disband**.

The **town book** (from a `[Town]` sign) has the same sections as book pages: members, bank and taxes, roles, natural flags, plots, land and kingdom.
Non-members see a public page instead.

### Claiming land
- A `[Claim]` sign in the chunk, `/town claim`, the claim map, or the realm's banner (towns in a kingdom). Each needs the `claim` role flag.
- The chunk must border your town's land and stay under the cap of the town's rank: `max-claims + claims-per-member × members`
  (+ the realm rank's `town-claim-bonus`), at most `claims.max-cap`.
  It must also keep `claims.buffer-chunks` away from towns of *other* realms. Towns of the same realm may border each other.
- The cost grows with each claim and comes from the town chest (`claims.pay-from`).
- To unclaim, break the sign or banner, use `/town unclaim`, use the map, or use the claim's book.
- The claim cap and daily **upkeep** depend on the town's **rank** (see *Town and kingdom ranks* and *Upkeep and ruin* below).
- Crossing a border shows a title and action bar with the town, its realm, your relation, and any plot or fief.

### Town and kingdom ranks (levels)
Like Lands' levels, every town has a **rank**: **Hamlet → Village → Town → City → Capital City**. Every realm has one too: **Duchy → Kingdom → Empire**.
They are set in `levels.towns` and `levels.kingdoms`.
- Open **/town → Rank** (the rank icon in the middle of row 2), `/town level`, or **Rank** in the town book. Each rank lists its requirements with ✓/✗ and its rewards.
  Click **Rise to …** when every requirement is met. The cost comes from the town chest. Only the lord or a role with `withdraw` may raise the town.
- Town requirements can include:
  - members, claimed chunks, coin in the town chest, and the **total playtime** of all members
  - **buildings** counted by the land survey (beds, workstations, farmland, smithies, …, the ids under `production.categories`), and hired **workers**
  - **player-built places** inside the town (`stations`: `tavern_bar`, `forging_forge`, `market_stall`, `market_square`, `castle` …)
  - being a realm's capital (Capital City only)
- Realm ranks are raised from **/kingdom level**, the charter's **Realm rank** page, or **/town → Kingdom → Realm rank**, by the ruler or a rank with `tax`.
  The cost comes from the royal treasury. Requirements can include the number of towns, subjects, chunks, treasury, playtime and the capital's rank.
  A realm with upkeep debt cannot rise.
- **Rewards** of a town rank:
  - claim cap (`max-claims`, `claims-per-member`) and upkeep-free chunks
  - more plots and members (`max-plots`, `max-members`; 0 = unlimited)
  - lower upkeep (`upkeep-percent`) and more daily goods (`production-multiplier`)
  - **blessings**: potion effects such as haste or regeneration for townsfolk inside their own town
  - **unlocked features**: by default renting plots at Village, selling plots at Town, and camps and storehouses at Hamlet. A feature that no rank lists is always open.
- Realm ranks give every town of the realm extra claims, lower upkeep and more goods, plus blessings for subjects inside any town of the realm.
- **Ranks are never lost.** A ruined town keeps its rank, but it has no blessings and cannot rise.

### Upkeep and ruin
- **/town → Upkeep** (the clock), `/town upkeep`, or **Upkeep** in the town book works like `/lands upkeep`. It shows the chunks and free chunks, the cost per chunk, the rank discount, the realm tax, any debts,
  what the next cycle will take, what the chest holds, and when the next cycle comes.
- Each daily cycle, the town chest pays `upkeep.per-chunk` for every chunk above the rank's free chunks, times the rank discounts. If the capital's chest falls short, the realm's treasury pays the difference (`upkeep.crown-pays-capital`).
- **Reminders**: before the cycle (`upkeep.reminders.hours-before`, default 24, 6 and 1 hours), **The Exchequer** sends letters by pigeon post (Mail module) to the lord and every member with `withdraw`.
  By default this only happens when the chest cannot cover what is due. They also get an action bar message when they join.
- What the chest cannot pay becomes **upkeep debt**. After `upkeep.grace-days` unpaid days, the town falls into **RUIN**:
  - Outsiders get the `ruin.open-flags` (build, break, containers …): anyone may build.
  - The `ruin.natural-allowed` natural flags are forced on (explosions, fire, mobs …).
  - Visitors see "The ruins of …" and **[Ruined]** when they enter.
  - No goods are produced and there are no blessings.
- **Paying the debt restores the town**. Use **Pay the upkeep debt** in the Upkeep menu (partial payments are allowed), or simply deposit coin: with `upkeep.auto-settle`, the debt is paid as soon as the chest can cover it.
- Optional: after `ruin.release-claims.after-days` days in ruin, `per-day` of the newest non-core claims are released each cycle (`ruin.release-claims.enabled`, off by default).
  `ruin.disband-after-days` abandons the town after that many days in ruin (0 = never).
- **Kingdoms** pay their own upkeep from the treasury (`kingdom.upkeep.base`, `per-town`, `per-member`, times the realm rank's `kingdom-upkeep-percent`). They also collect the town tax as before. Unpaid realm upkeep becomes debt, and the ruler gets a letter.

### Daily resources and the storehouse
Every town gathers goods every day (`production.period`: `real` = every `real-hours`, or `ingame` = each new in-game day).
- **The land decides WHAT.** The biome at the centre of each claimed chunk picks a group in `production.biomes`: woodland gives logs and apples, fields give wheat and potatoes, mountains give stone, coal and iron, desert gives sand and cactus, sea and river give fish and kelp, marsh gives slime and clay, taiga gives spruce and berries, jungle gives cocoa and bamboo, savanna gives acacia, and nether biomes give netherrack and quartz.
- **Buildings and workers decide HOW MUCH.** A survey counts these in your claimed chunks:
  - block categories: beds, workstations, smithies, blast furnaces, farmland, composters, beehives, hay and troughs, bookshelves (`production.categories`)
  - player-built stations inside the town (`production.stations`: taverns, forges, stalls, herb gardens …)
  - hired worker villagers of townsfolk (workers module) and villagers with a trade
  Each raises the work multiplier, boosts certain goods (farmland boosts crops, blast furnaces boost iron), or adds goods of its own (composters give bone meal, forges give iron nuggets).
- **The rank multiplies it** (and the realm's rank). The **season** (Seasons module) trims crops in `production.seasonal`, so winter brings less food.
- **/town → Production** (wheat), `/town production`, or **Production** in the town book shows the report: the land mix, every factor, the expected goods per day, the last delivery and the time until the next carts.
- **Town Storehouse**: write `[Storehouse]` on line 1 of a sign on (or beside) a chest or barrel inside your town. You need to be the lord or have `withdraw`, and the `storehouse` feature must be unlocked.
  Goods are delivered into that container and up to `storehouse.max-containers` chests and barrels touching it. Up to `storehouse.max-per-town` storehouses are allowed.
  Right-click the sign for the report.
- Goods that do not fit, or a town without a storehouse, are **held outside** up to `storehouse.virtual-cap`. Anything beyond that spoils.
  If the storehouse lies in an unloaded chunk, the goods wait (uncapped) and are carried in when the chunk loads.
  The Production menu can **carry the held stock** into the storehouse, or let the lord or a `withdraw` member **take** it into their pack.
- Surveys: each loaded claimed chunk is surveyed at most every `survey.interval-hours`, and again when it loads after that. Land never visited keeps its last survey, and unsurveyed land is estimated from the surveyed part.
  **Survey the land** in the Production menu re-surveys every loaded chunk now (cooldown `survey.manual-cooldown-minutes`).

### Plots
Plots are sub-areas inside your town's land. Each has its own **trusted players**, an optional **owner**, **natural flag overrides** and **role flag overrides**.
1. Take a **Surveyor's Rod** (`/town rod`, the main menu or the Plots menu).
   Left-click a block for corner 1 and right-click a block for corner 2. Sneak and right-click the air to switch between an exact **cuboid** and whole **chunk columns** (full height).
2. Use **Plots → Create a plot** (you name it in a book), or `/town plot create <name>`. Without a selection, the plot is the chunk you stand in.
   You need `plot_manage`. The plot must lie wholly in your town's land and must not overlap another plot.
- A plot's owner and trusted players may build, break and use things inside it. That covers every land flag except teleport.
- Natural flag overrides cycle *as the town* → allowed → denied. Role overrides replace a role's land flags inside the plot; turn the override on, then toggle flags.
- Plots are managed by their owner or by members with `plot_manage`. A plot is removed when any chunk it touches is unclaimed.

### Renting and selling plots
- Place a `[For Rent]` or `[For Sale]` sign inside a plot. Line 2 is the price in copper. On a rent sign, line 3 is the period in days (default `rent-sale.default-period-days`).
  You can also set the offer, price and period in `/town` → Plots → *plot* → **Rent & sale**. The offer is set by the plot's private owner, or by members with `plot_manage` when the town owns the plot.
- Signs always show the plot's state: **Available** with the price, or **Rented by X till <date>**. Right-click a sign for its book: rent, buy, pay in advance, stop renting, evict, or set the offer.
- **Renting:** the first period is paid at once. The tenant gets build rights like a trusted player. Each period's rent comes from the money paid in advance, otherwise from the tenant's purse when they are online.
  Tenants are warned `warn-hours` before rent is due (by mail if the Mail module is present, otherwise on join). They are evicted after `grace-hours` unpaid; items left in the plot stay.
  Tenants may stop renting at any time, and unspent advance rent is refunded. If the plot is withdrawn from rent, the lease runs to the end of the paid period.
- **Selling:** the buyer pays and becomes the plot's permanent owner. The town keeps sovereignty. The owner manages the plot's trusted list and the natural flags in `rent-sale.occupant-flags`; role overrides only if `occupant-role-overrides` is on.
- Money goes to the plot's private owner (for resales and owner rents), minus `town-cut-percent`, or to the town chest. The realm's sales tax applies if `apply-kingdom-sales-tax` is on.
  Offline payouts and notices are stored and delivered on join.
- Removing a plot ends any tenancy and refunds the advance.

### Seeing borders
Right-click the air with a **Surveyor's Rod** (or use `/town borders`, or the spyglass in `/town map`) to toggle particle borders within about 32 blocks, refreshed every second.
Colours: green = your town, blue = your realm, aqua = allies, red = enemies, white = others, yellow = plots, orange = camps. `/town map` shows the chest map of nearby chunks.

### Camps
For travellers without a town, or townsfolk far from home.
- Place a `[Camp]` sign within 2 blocks of a campfire (or soul campfire) in the wilds.
  It claims `camps.radius` blocks around the fire in each direction (default 25x25) for `camps.duration-hours`. Pitching costs `camps.cost`.
- One camp per player. A camp can't be pitched within `buffer-blocks` of a town claim or another camp, or in worlds outside `claims.worlds`.
- Strangers may not do the `camps.protected-flags` actions inside the camp. The owner, invited companions, and (if `town-members-share` is on) the owner's townsfolk may.
- Right-click the sign to invite players standing near you, send companions away, **stoke the fire** (resets the timer; costs `extend-cost`), or strike the camp.
- The camp ends when it expires, when its sign is broken, or when the campfire is removed.

### Flags
**Role flags** (`/town` → Roles). Land flags also apply to relation roles and plot overrides:

| id | allows |
|---|---|
| `build` | placing blocks, buckets, signs/pots/candles/cake, item frames and armour stands, bone meal, spawn eggs, lighting fires |
| `break` | breaking blocks, item frames and armour stands, filling buckets |
| `container` | chests, barrels, furnaces, hoppers, lecterns, jukeboxes, chest boats/carts (while sneaking) |
| `door` / `gate` | doors and trapdoors / fence gates |
| `redstone` | buttons, levers, pressure plates, tripwires, repeaters, comparators, note blocks, daylight sensors |
| `animals` | hurting, breeding, leading and shearing animals. Your own tamed animals are always yours |
| `villagers` | trading with and hurting villagers |
| `vehicles` | placing, riding and breaking boats and minecarts |
| `item_pickup` / `item_drop` | picking up items (you can always pick up your own drops) / dropping items |
| `teleport` | ender pearls into the town, and the town spawn |
| `plot_manage`, `claim`, `invite`, `kick`, `trust`, `withdraw`, `set_taxes`, `roles`, `flags`, `set_spawn` | management (member roles only) |

**Relation roles** cover everyone who is not a member:
- `trusted`: players the town trusts.
- `kingdom`: folk of other towns in the same realm.
- `ally`: folk of allied realms.
- `enemy`: folk of realms at war, plus what `war.raid-mode` allows.
- `visitor`: everyone else.

**Natural flags** (true = allowed): `hostile_spawn`, `passive_spawn`, `fire_spread`, `explosions`, `pvp`, `trample`, `leaf_decay`, `ice_form`, `ice_melt`, `snow_form`, `snow_melt`, `liquid_flow` (water or lava flowing in from outside), `piston_border` (pistons moving blocks across the border), `enderman_grief`, `wither_damage`.
Towns start with `towns.default-flags`. Plots override them. The **wilderness** uses `wilderness.flags`, which admins edit with `/town wild`.
- Spawning flags only affect natural spawns, patrols, reinforcements, jockeys and traps. Spawners, eggs and breeding are not affected.
- PvP is checked at both the victim's and the attacker's position. Players of realms at war may always fight (`war.pvp-ignores-flags`).
  For jousting melees inside a town, turn `pvp` on for the lists' plot.
- Siege engines and other module explosions go through `Protection.canBuild`, not the `explosions` flag.

### Members, invitations, taxes
- **Invite**: right-click a player with a Writ of Citizenship, use Members → Invite, or `/town invite <player>`.
  They get a book with [Join] / [Decline], or they can type `/town accept` / `/town deny`.
- `/town leave` (a lord must hand over the town first with `/town setlord`, or disband it), `/town kick`, `/town trust`/`untrust`, `/town role <player> <role>`.
- Each member pays the town's **daily member tax** each cycle (the lord is exempt by default). Online members pay at once and offline members pay when they join. Unpaid tax becomes debt, with optional expulsion.

### Kingdoms
- **Found**: you must be the lord of a free town.
  - With a lectern: write a Book & Quill with the realm's name on page 1 and an optional motto on page 2. Sign it with the title **Royal Charter** and right-click an empty lectern inside your town.
  - Or type `/kingdom create <name>`, or use Kingdom → Found a realm.
  - This costs `founding.cost`, and your town becomes the **capital**.
  - A player without a town who uses a Royal Charter founds a capital town named after the realm around the lectern, as in the old one-step flow.
- The charter (or `/kingdom`) opens the realm's book: Members (court ranks, titles, fiefs, passing the crown), **Towns**, Treasury, Taxes, Diplomacy, Lands, Nobility, Laws, Writs & Letters, Ranks, and Your standing.
  - A ruler whose charter was taken down can put up a new one anywhere in the realm.
  - Only admins or the ruler can break the charter. The realm survives without it.
- **Towns join** by invitation. The ruler, or a rank with `invite`, invites a town from the Towns page or with `/kingdom invite <town>`.
  The town's lord accepts in `/town` → Kingdom, in the town book, or with `/kingdom accept [realm]`. Invitations expire after `kingdom.invite-expiry-hours`.
- **Leaving**: a town's lord can renounce fealty with Kingdom → Renounce or `/kingdom leave`. The ruler can cast a town out with the Towns page or `/kingdom kick <town>`. The capital cannot leave.
- **Membership**: a player belongs to a realm through their town. Realm members are all members of its towns.
- **Town tax**: each day, every town except the capital (`kingdom.town-tax.capital-exempt`) pays `townTax` from its chest to the realm's treasury.
  The ruler or a rank with `tax` sets it in the charter's Taxes page or with `/kingdom tax <copper>`. Shortfalls become town debt, with optional expulsion.
- **The crown**: the ruler is always the capital's lord.
  - Making someone else lord of the capital passes the crown.
  - "Pass the crown" to a member of another town makes them lord of that town and makes it the capital.
  - If the capital is disbanded, the most populous town becomes the capital. Without any towns, the realm falls.
- **Dissolving** a realm frees its towns. Their land stays theirs.
- Diplomacy (alliances, wars, envoys), nobility (titles, fiefs on chunks of the realm's towns, knighting with Letters Patent) and the realm's sales tax work as before.
- **Wars with the wars module** (`docs/wars.md`): while it is enabled, *[Declare war]* on the charter goes through it (preparation, war points, tribute, truces), and free towns can be war parties too.
  A town's `enemy` relation role, PvP inside claims and raiding apply to folk of realms or free towns in an **active** declared war, including allies who joined. Peace made through envoys also ends the war in the wars module.
- **Raiding** (`war.raid-mode`, default `siege`): enemies may not break or place blocks by hand. Only siege engines, rams and module explosions (Protection test events) may damage blocks.
  `always` uses `war.raid-permissions`, and `never` allows nothing. `siege-only` is the old name for `siege`. The wars module's `block-damage.mode` overrides this setting.
  `[Claim]` signs can be torn down by enemies by hand only in `always` mode.
- The town spawn cannot be used while combat-tagged (wars module).
  A kneeling player without a town who is knighted joins the ruler's town.

### Items (`/realm give`)
- `kingdom_writ`: Writ of Citizenship. It carries the town it was made for. A blank one works for the user's own town.
- `kingdom_letters_patent`: Letters Patent.
- `town_surveyor_rod`: the Surveyor's Rod.

### Commands
- `/town` (aliases `/t`, `/towns`): opens the menu. Subcommands:
  - founding and land: `create <name>`, `claim`, `unclaim`, `map`, `borders`
  - members: `invite <player>`, `accept`, `deny`, `leave`, `kick <player>`, `trust <player>`, `untrust <player>`, `setlord <player>`, `role <player> <role>`
  - plots: `plot create <name>`, `plot delete <name>`, `plot trust <plot> <player>`, `plot untrust <plot> <player>`, `plot owner <plot> <player|none>`, `plot list`, `plot here`, `plot market` (rent/buy/offer the plot you stand in)
  - spawn and money: `setspawn`, `spawn [town]`, `deposit <copper>`, `withdraw <copper>`
  - information and menus: `info [town]`, `list`, `members`, `roles`, `flags`, `bank`, `rod`, `level`, `upkeep`, `production`
  - other: `disband confirm`, `wild` (admin)
- `/kingdom` (aliases `/realm`, `/k`): opens your realm's book. Subcommands: `create <name>`, `invite <town>`, `accept [realm]`, `decline [realm]`, `leave`, `kick <town>`, `tax <copper>`, `level`, `info [realm]`, `list`.

## Admin
- `/kingdoms` (alias `/kingdomadmin`). Everything except `here` needs `medievalrealms.admin`:
  - realms: `list`, `info <name>`, `disband <name>`, `treasury <copper> <name>`, `setruler <player>` (the player must be in a town of the realm)
  - towns: `towns`, `towndisband <name>`, `towntreasury <copper> <town>`
  - land: `unclaim` (the chunk you stand in), `wild` (wilderness flags)
  - upkeep: `cycle` (run the daily cycle now), `ruin <town>` (ruin or restore a town)
  - ranks and goods: `townlevel <index> <town>`, `realmlevel <index> <realm>` (index from 0), `produce <town>` (deliver a day of goods now)
  - other: `reload`, `here`
- Admins bypass protection when `admin-bypass` is set.
- Data is stored in `data/kingdoms/kingdoms.yml` (realms, court records, realm level and upkeep debt) and `data/kingdoms/towns.yml`.
  The town file holds towns, claims, plots, roles and flags, the wilderness flags, and for each town its level, upkeep debt, ruin time and reminder stage,
  plus production (last delivery, fractional carry, held stock, cached surveys per chunk as `chunk;biome;workers;villagers;time;cat=n,...`).
- **Performance**: surveys take a chunk snapshot (only of loaded chunks; chunks are never loaded for this) and scan columns over many ticks. The budget is `production.survey.blocks-per-tick`, and each column is scanned from `depth-below-surface` below min(surface, sea level) up to the highest block, at most `max-column-height` blocks.
  Results are cached per chunk and persisted, and re-surveyed daily. Station counts read the core station list. Blessings refresh every `levels.effect-interval-ticks`.
- **Upgrading from step 3**: existing towns start as Hamlet and realms as Duchy. If a rank's `max-members`/`max-plots` is below what a town already has, only new joins and plots are blocked.
  Renting plots now needs Village and selling needs Town. Remove those `unlocks` to keep them open for everyone.
  The old `upkeep.release-per-day` is replaced by `ruin.release-claims`. Unpaid upkeep now ruins a town instead of releasing land.

### Migration from kingdom-owned land
On enable, every kingdom without a capital town, or with land still stored the old way, is migrated:
- A **capital town** named after the kingdom is created. If a town of that name exists, " Town" or a number is added.
- The ruler becomes its lord, and every member joins it. Each old kingdom rank becomes a town role with translated flags, and the ruler's rank becomes "lord":
  - `build` → build, break, villagers, vehicles
  - `door` → door, redstone
  - `tax` → withdraw, set_taxes
  - `ranks` → kick, roles, trust
- All claims move to the town, with their type, sign/banner markers and fiefs. `[Claim]` sign stations are re-pointed to the town.
- The old member tax and debts move to the town. `outsiders.permissions` and `allies.permissions` are added to its visitor and ally roles.
  Explosions and wither damage are turned off if `claims.protect-from-mob-explosions` was on.
- The kingdom keeps its treasury, ranks, titles, diplomacy and charter. Its capital points to the new town.

Migration is idempotent:
- A kingdom that already has a capital (or a town marked `extra.migrated-from`) is not migrated again.
- Leftover old claims go to the existing capital.
- Court members who belong to no town are re-adopted by the capital.

The data files are saved right after migration. The console logs one line per migrated kingdom.

## For other modules
- `Services.get(TownService.class)` (new) covers:
  - lookups: `townAt`, `townOf`, `townName`, `townByName`, `towns`, `kingdomOfTown`, `townsOfKingdom`
  - members and roles: `members`, `lord`, `roleOf`
  - flags and plots: `hasFlag(townId, uuid, flag)`, `canAt(uuid, loc, flag)`, `naturalAt(loc, flag)`, `plotAt(loc)`, `plotOwnerAt(loc)`, `plotRenterAt(loc)`, `campOwnerAt(loc)`
  - money and land: `treasury`, `deposit`, `withdraw`, `claimCount`
  - free-form storage: `extra`/`setExtra`
- `TownService` also has `transferClaim(location, toTownId)` (war conquest; core chunks never move) and `isCoreClaim(location)`.
- Levels, upkeep and production (default methods): `townLevel(townId)` (index from 0), `townLevelName`, `hasFeature(townId, feature)`, `isRuined`, `upkeepDue` (copper due next cycle), `buildingCount(townId, category)`.
  `hasFeature` takes any id listed under a level's `unlocks`, so other modules can gate their own features (e.g. `"shipyard"`). Ids no level lists are always unlocked.
- `KingdomService` also has `kingdomLevel(kingdomId)` and `kingdomLevelName`.
- `Services.get(KingdomService.class)` keeps its contract, now derived through towns:
  - `kingdomAt` is the kingdom of the town at that location.
  - `kingdomOf`, `members` and `isMember` go through town membership.
  - `hasPermission` and `rankOf` use the kingdom's court ranks. Extra rank keys: `animals`, `ranks`.
  - `titleOf` returns the noble title, or the ruler's rank if `ruler-as-title` is on. It is cached for async callers.
- `KingdomTaxes` (public static): `salesTaxRate`, `salesTaxRateAt`, `salesTaxOn`, `townTax` (`memberTax` is deprecated and returns the town tax), `kingdomAt`, `payTo`.
- `KingdomMenus.register("laws", ...)` hooks the charter's Laws link. Other ids appear as extra links on the main page.
- Progress events fired:
  - `kingdom_founded` (key = kingdom id)
  - `land_claimed` (key = kingdom id, or the town id for free towns)
  - `knighted`
  - `town_production` (key = town id, amount = goods delivered; fired for each online member of the town at each delivery)

## API calls to double-check at compile time
- `org.bukkit.entity.Enemy` (monster marker interface, Bukkit 1.19.3+), `org.bukkit.event.entity.EntityPlaceEvent#getPlayer()`, `PlayerArmorStandManipulateEvent#getRightClicked()`.
- `Item#getThrower()` returning `UUID`, `VehicleDamageEvent/VehicleDestroyEvent#getAttacker()`.
- `BlockFormEvent#getNewState()`, `EntityChangeBlockEvent#getTo()`, `BlockSpreadEvent#getSource()`, `HangingBreakEvent.RemoveCause.EXPLOSION`, `CreatureSpawnEvent.SpawnReason` names (compared as strings).
- `BlockPistonRetractEvent#getDirection()` (both neighbours are checked to be safe).
- `Player#spawnParticle(Particle, double, double, double, int, double, double, double, double)`, `SkullMeta#setOwningPlayer`.
- `PlayerTeleportEvent.TeleportCause.ENDER_PEARL`.
- From before: `AsyncChatEvent#renderer`, `Block#getState(boolean)`, `Tameable#getOwnerUniqueId()`, `Tag.ALL_SIGNS/BANNERS/FLOWER_POTS/CANDLES/PRESSURE_PLATES/BUTTONS`,
  `Team#prefix(Component)`, `PlayerInteractEvent#setUseInteractedBlock/setUseItemInHand`, `BannerMeta#getPatterns()` equality, `ConfigurationSection#getLongList`, `List#getFirst/getLast`.
- Step 4:
  - `OfflinePlayer#getStatistic(Statistic.PLAY_ONE_MINUTE)` for offline members' playtime (wrapped in try/catch, cached 5 minutes)
  - `Registry.EFFECT.get(NamespacedKey)` for effect ids, `new PotionEffect(type, ticks, amp, ambient, particles, icon)`
  - `Chunk#getChunkSnapshot(true, true, false)`, `ChunkSnapshot#getHighestBlockYAt/getBlockType/getBiome(x, y, z)`, and `Biome#getKey().getKey()` (Biome is a registry type in 1.21+; `getKey()` may be deprecated)
  - `Chunk#isEntitiesLoaded()`, `Villager.Profession.NONE` comparison, `Chest#getBlockInventory()`, `Container#getInventory()` (live inventory)
  - `Material.values()` filtered by name `LEGACY_*` and `isBlock()`, `Material#isItem()`, `ChunkLoadEvent`
  - Worker villagers are detected by the workers module's scoreboard tag `mr_worker` (body only, not `mr_worker_brain`/`mr_worker_label`) and the core `Keys.OWNER` PDC string. No worker service exists.
- Step 2: `Particle.DUST` with `Particle.DustOptions(Color.fromRGB(..), size)` (Paper 1.20.5+ name; older APIs call it `REDSTONE`), `Material.SOUL_CAMPFIRE`, `Block#breakNaturally()`.
