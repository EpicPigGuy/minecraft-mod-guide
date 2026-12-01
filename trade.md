# Trade: selling to the Crown & town traders

Module id `trade` (`modules.trade` in `config.yml`), settings in `plugins/MedievalRealms/modules/trade.yml`.
All money is in copper (10 copper = 1 silver, 100 = 1 gold with the default coins).

## Selling to the Crown

| Command | What it does |
|---|---|
| `/sell` | Opens the **Sell Crate**. Put goods in and close it. What the Crown buys is paid for and the rest comes back to you. |
| `/sell hand` or `/sellhand` | Sells the stack in your hand. |
| `/sell all` or `/sellall` | Sells every sellable stack in your pack, but leaves the hotbar alone (`sell.skip-hotbar`). Above `sell.confirm-above` (2000c) you get a clickable **[Sell]** in chat first, or you can type `/sell all confirm`. |
| `/sell <item>` | Sells all plain stacks of one item, e.g. `/sell wheat`. |
| `/worth [item]` or `/price` | Shows the base price, the season factor, today's price after fair-price decay, and the tax. With a stack in hand it also shows what the whole stack would fetch. |

- Only **plain vanilla items** are bought. That means no custom name, lore, enchantments, damage or plugin tags, so
  coins, custom fish, deeds and forged gear are never sold. Items not listed under `prices:` cannot be sold.
- **Fair prices.** Each player gets the full price for the first `fair-price.full-price-units` (256) of each material
  per day. After that, every further `decay-every` (256) units multiplies the price by `decay` (0.75), and it never
  drops below `floor` (0.25) of the base price. The counters reset at midnight (`day-timezone`).
- **Seasons.** If the seasons module is on, crops listed under `season.crops` are multiplied by the season's factor
  (spring 1.1, summer 1.0, autumn 0.85, winter 1.3).
- **Tax.** `sell.tax-percent` (5%) is kept from each sale. With `tax-to-town: true` it goes into the chest of the
  town whose land you are standing in.
- `sell.daily-cap` limits how much copper (before tax) one player can earn per day. Leftover goods are handed back.
- Creative and spectator players cannot sell (`survival-only`). The permission is `medievalrealms.sell` (default true).
- Every sale is appended to `plugins/MedievalRealms/data/trade/sales.log` (`sell.log`).
- Prices are anchored on the caravan goods catalogue (wheat 3, iron 24, oak log 4 ... copper to buy). The Crown pays
  roughly 65–75% of that (wheat 2, iron ingot 16, oak log 3), and cheap blocks pay fractions of a copper (cobblestone 0.1).
  A sale is paid in whole copper, rounded down. If a sale comes to less than 1 copper, nothing is sold.

## Town traders

Traders are villagers that sell goods for coin, and some of them also buy goods. A town hires them.

1. **Slots come from the town's rank** (`traders.slots-by-level`, by level index in `kingdoms.yml`): Hamlet 0,
   Village 1, Town 2, City 3, Capital City 5.
2. **Who may hire:** the lord, or members whose town role has the `traders.manage-flag` role flag (default `withdraw`).
3. **How:** type `/traders` (alias `/towntraders`), or write `[Traders]` on line 1 of a sign inside your town and
   right-click it. Stand where the trader should work and click a trade. Right-clicking a trade shows its wares.
   The fee (`hire-cost`) comes out of the town chest (`pay-from: TREASURY`, or `PLAYER` to pay from your purse).
   Some trades need a higher town rank (`min-level`), and some wares need one too (`level:` on a line).
4. **Trading:** right-click the trader. Its **Wares for sale** tab lets you buy lots for coin. Its **Goods wanted**
   tab sells your plain goods to the trader. Click trades 1 lot and shift-click trades up to 8 (`shift-lots`). Stock
   refills every day at midnight. You must stand within 10 blocks of the trader. `traders.income-percent` (25%) of
   what players spend goes into the town chest.
5. **Managing:** sneak and right-click the trader, or use `/traders list` or "Our traders" in the hire menu. From
   there you can view the wares, **Move here** (anywhere inside the town), or **Dismiss** (shift-click to confirm;
   `refund-percent`, 25% of the fee, goes back to the chest).
6. **Wages:** `daily-wage` (default 0, or per type) is taken from the town chest once a day. An unpaid trader shuts
   its shop until the chest can pay.
7. **A trader shuts shop** when the town has more traders than slots (the newest ones close first), when the town is
   ruined (`close-when-ruined`), when its wages are unpaid, or when the town's rank is below the trade's min level.
   A closed trader is not deleted and opens again when the problem is fixed.
8. **A trader is dismissed** when its town is disbanded, or when its chunk no longer belongs to the town
   (`remove-on-claim-loss`; set it to false to only shut the shop).

Trades: lumberjack, miner, stonemason, farmer, fisherman, butcher, glazier (`builder`), leatherworker, weaver,
herbalist, scribe, weaponsmith, armourer, alchemist. Edit or add types under `types:`. Each line is
`{ item, amount, price, stock[, level] }`. `item` is a material or a custom item id from `/realm give`.
The default prices are set so nothing a trader sells can be sold back (to the Crown or to another trader) for more.

## Admin

- `/traders admin reload` reloads trade.yml (prices and trader types).
- `/traders admin place <type>` places a **Crown trader** where you stand. It has no town, is always open and is never paid.
- `/traders admin remove` removes the nearest trader within 6 blocks. `/traders admin manage` opens its manage menu.
- `/traders admin restock` refills every trader's stock now.
- Permission `medievalrealms.trade.admin` (op) also lets you manage any trader and trade from any distance.
- Data: `data/trade/traders.yml` (traders: type, town, location, stock, wage state) and `data/trade/daily.yml`
  (today's fair-price counters).
- Trader villagers are **non-persistent** (never saved with the chunk). They are respawned from saved data when
  their chunk loads (checked every 2 s and on entity load), kept in place, and removed on shutdown. Stray tagged
  villagers (`mr_trader`) from a crash are removed when they load.
- Progress events (`RealmProgressEvent`): `server_sale` / material / copper, `trader_purchase` / type / copper,
  `trader_sale` / type / copper, `trader_hired` / type / 1.
- The kingdoms production survey counts villagers with a profession, so hired traders count as "Villagers with a
  trade" in their town.

## Notes / API calls to double-check at compile time

- `ItemStack#isSimilar(new ItemStack(type))` is the "plain item" test.
- `RegistryAccess.registryAccess().getRegistry(RegistryKey.VILLAGER_PROFESSION).get(NamespacedKey)`,
  `Villager#setProfession/setVillagerLevel/setVillagerExperience/setRecipes(List.of())`.
- `Entity#setPersistent(false)` keeps trader villagers out of chunk saves. `Chunk#isEntitiesLoaded()`.
- `Inventory#getHolder(false)` and `InventoryCloseEvent` for the Sell Crate. Closing fires on quit and death too, and
  on shutdown the module closes open crates itself.
- `io.papermc.paper.command.brigadier.BasicCommand` anonymous classes (`execute`, `suggest`).
- Chat confirm button: `BookUI.once(...)` components sent with `Player#sendMessage` (callback click events).
- `PlayerLeashEntityEvent`, `VillagerCareerChangeEvent`, `VillagerAcquireTradeEvent`, `EntityTransformEvent`.
- `/town traders` could not be added without editing the kingdoms module, so the command is `/traders`.
