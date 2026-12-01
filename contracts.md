# Notice Board Contracts (`contracts`)

Notice boards around the realm post contracts from guilds, sheriffs and lords: catch a prize pike, sell
cargo at a trading post, sink pirate ships, clear a bandit camp, deliver grain. Finishing them pays copper
and earns **renown**, and renown earns titles from Peasant to Lord.

Package `com.medievalrealms.contracts`. Config: `plugins/MedievalRealms/modules/contracts.yml`.
Data: `plugins/MedievalRealms/data/contracts/boards.yml` and `players.yml`.

## Player guide

### Notice boards
A notice board is a block with a floating "Notice Board" label. **Right-click it** to open the board:

- **Top three rows**: posted contracts. Each one shows who posted it, the task, difficulty
  (Easy, Fair, Hard, Perilous, Legendary), reward, renown, time allowed, and when the posting comes down.
  **Click to accept.**
- **Fifth row**: your active contracts with a progress bar.
  - Delivery contract: **click** to hand in matching items from your inventory.
  - Finished contract (when rewards are claimed at boards): **click** to claim.
  - **Shift + right-click** to abandon. This costs some renown.
- **Bottom**: your title, renown and statistics.

Boards take down old postings and put up new ones every 20 minutes (by default).

### Player notice boards (`[Notice Board]` sign)
- Anyone can raise one, without the clerk permission: write `[Notice Board]` on line 1 of a sign. Lines 2-4 are an optional name. The default limit is 2 per player, with no structure or cost required (`player-boards` in `contracts.yml`).
- **Right-click** opens the normal board menu. It has generated contracts like any board, plus player notices, which are listed first and marked "reward held in escrow".
- **Owner sneak + right-click** opens a book menu:
  - **[Post a notice]**: pick a task (the progress-event templates; delivery templates are excluded), then what exactly (fish, enemy, trading post...), then how many, then the reward (1x/1.5x/2x/3x of the template's fair price, at least `min-reward`). Write the notice heading in the book you are given, then **[Pin it up & pay]**. The reward is taken from your purse right away.
  - **[My notices]**: **[Cancel]** a notice that nobody has taken yet and get the reward back.
- Whoever fulfils a notice gets the escrowed reward and some renown (`renown-factor`). You cannot take your own notices. An untaken notice is refunded after `posting-hours` (72 by default), or when the board is broken. A taken notice that fails or is abandoned goes back up on its board, or is refunded if the board is gone. Refunds owed to offline players are paid when they join (`data/contracts/payouts.yml`).
- Admin boards (`/contracts board create`, Notice Board item) work as before.

### Doing contracts
You can hold up to 3 contracts at once (by default). Progress counts by itself as you play. The action bar
shows each step, and `/contracts` lists everything. Contract types:

| Contract | How it progresses |
|---|---|
| Catch fish (species and/or minimum weight) | Catching fish (fishing module) |
| Sell fish worth X | Selling fish |
| Sell X of cargo at a trading post | Selling caravan or ship cargo at that post |
| Bring caravans to a post | A caravan arriving at that post from far enough away |
| Sail X blocks | Sailing ships |
| Sink enemy / pirate ships | Sinking them with your ship |
| Slay bandits / pirates | Killing them (you or your units) |
| Clear a bandit camp | Clearing camps |
| Recruit soldiers | Recruiting units |
| Raise buildings / gather resources | Your worker villagers building or delivering goods |
| Siege hits | Hitting with siege engines |
| Delivery | Handing in items at a notice board |

When a contract is complete you're paid at once (default), or you return to a notice board to claim it if
the server uses `payout: board`. Delivery contracts always pay at the board. A contract that runs out of time
**fails** and costs some renown.

### Renown and titles
| Title | Renown |
|---|---|
| Peasant | 0 |
| Freeman | 50 |
| Yeoman | 200 |
| Knight-Errant | 600 |
| Lord | 1500 |

### Commands
| Command | Permission | |
|---|---|---|
| `/contracts` or `/contracts list` | - | Your contracts, progress and time left |
| `/contracts abandon <number>` | - | Abandon a contract |
| `/contracts renown [player]` | - | Title, renown and statistics |
| `/contracts ranks` | - | All titles |
| `/contracts top` | - | Renown leaderboard |
| `/contracts board create [name]` | `medievalrealms.contracts.board` or admin | Turn the block you're looking at into a notice board |
| `/contracts board remove` | same | Remove the board you look at or stand next to |
| `/contracts board refresh` | same | Post a fresh set of contracts (all boards from console) |
| `/contracts board list` | same | List boards |
| `/contracts board item` | same | Get a placeable Notice Board item |
| `/contracts reload` | `medievalrealms.admin` | Reload contracts.yml |

Alias: `/contract`.

## Admin notes
- **Creating boards**: look at any block (lectern, sign, barrel...) and run `/contracts board create Market
  Square`. Or place the **Notice Board** item (`/contracts board item` or `/realm give <p> notice_board`;
  a lectern by default). Item boards can be broken by anyone who may break that block, and they drop the item
  again. Command-made boards can only be removed by players with the board permission. Boards are protected
  from explosions, fire and pistons.
- The label is a non-persistent `TextDisplay` (tag `mr_contracts_board`). It is respawned every 5 s for boards
  in loaded chunks and removed on disable.
- **Templates** in `contracts.yml` define everything that can be posted: type, keys, goal and min-each ranges,
  reward and renown formulas, duration, issuers, titles and the objective text. Difficulty bands take slices of
  the ranges and multiply rewards. Add or remove templates freely. Template ids are only stored for reference.
- **Module checks**: a template is only offered if one of its `requires-any` modules is enabled (defaults per
  type). Fish templates also need `FishService`, recruit templates `UnitService`, and post templates
  `TradeService` plus at least one known post.
- **Trading posts**: `TradeService` can't list posts. A board therefore picks from `trade-posts.extra`, from
  posts learned from players' `cargo_sold`/`caravan_arrived` events (saved in `players.yml`), and from
  `nearestPost(board, search-radius)`. Every candidate is checked with `postLocation(id) != null`.
- **Keys** match the `RealmProgressEvent` key case-insensitively. `"*"` matches anything and `"a|b"` matches
  either. **Fish species ids and unit/blueprint ids in the default templates are guesses** (pike, carp,
  salmon, trout, sturgeon; footman, archer, spearman, crossbowman). Align them with fishing.yml / soldiers.yml.
- Delivery keys: a material name (custom items never count for these), `item:<custom id>`, or
  `fish:<species>` / `fish:*` (read through `FishService.read`, with `min-each` as the minimum weight).
- `exclusive: true` means one player takes a posting. With `false`, every player may take their own copy once.
- Deadlines and posting expiry use wall-clock time, so contracts keep running while the server is offline.
  Contracts that expire while their owner is offline are reported on the owner's next join.
- Other modules fire progress with `RealmProgressEvent.fire(player, type, key, amount)`. This module listens
  at MONITOR. With `sum: false` each matching event counts 1. With `sum: true` the event amount is added.
  `min-each` filters by the event amount (fish kg, caravan distance).

## API calls to double-check at compile time
- `[Notice Board]` (`ContractsBoardStation`): only core `StationType`/`Stations`/`BookUI`/`BookInput`. The board label `TextDisplay` floats above the sign as it does on block boards.
- `World#spawn(Location, Class<TextDisplay>, Consumer)`, `TextDisplay#text(Component)`,
  `TextDisplay#setShadowed(boolean)`, `Display#setBillboard(Display.Billboard.CENTER)`, `Bukkit.getEntity(UUID)`.
- `Player#getTargetBlockExact(int)`.
- `Bukkit.broadcast(Component)` (Adventure overload).
- `SkullMeta#setOwningPlayer(OfflinePlayer)`.
- `PlayerInventory#getStorageContents()/setStorageContents(ItemStack[])`.
- `ConfigurationSection#getMapList` for the rank list.
- `PlayerInteractEvent#setCancelled(boolean)` to block lectern/sign UIs (deprecated alias in some versions;
  `setUseInteractedBlock(Event.Result.DENY)` is the alternative).
- `MedievalRealms.get().modules()` is read when boards are filled. Contracts is enabled last, so every other
  module is already in the list.
