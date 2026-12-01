# Advanced farming

Module id `farming` (`modules.farming` in config.yml), settings in `plugins/MedievalRealms/modules/farming.yml`.

## For players

### Getting seeds
- Break grass and ferns: about 5% drop a seed of a crop that suits the biome.
- Break or let leaves decay: a small chance of a fruit sapling (oak leaves give apple, birch give pear, cherry give
  cherry, dark oak give plum, acacia give olive).
- Wandering traders sell a few seeds and a sapling for emeralds.
- Seed Packets turn up in village, mineshaft, dungeon, shipwreck and outpost chests. Right-click one to open it.

### Planting
| Kind | Where | Notes |
|---|---|---|
| Field | farmland | most crops |
| Paddy (rice) | farmland with water beside it (8 neighbours) | won't grow without water |
| Trellis (hops, grapes) | farmland with a fence (or wall/iron bars) above or beside | right-click when ripe, it grows back |
| Bush (strawberries, blueberries, raspberries) | farmland, dirt or grass | right-click when ripe, it grows back |
| Tree (apple, pear, cherry, plum, olive) | place the sapling like any sapling | needs a free 5x5 area, 5 blocks high, to become a tree |

Break a ripe crop to harvest it (produce + seeds). Breaking an unripe crop early returns the seed. Fruit trees fruit
again and again: right-click any part of the tree when fruit hangs on it. Breaking the trunk ends the orchard tree.

### What makes crops grow
Growth = season × climate × water × soil × rotation:
- **Season**: each crop has its own rate. Most stop in winter. Rye, turnip, cabbage, leek, parsnip, spinach keep going.
- **Frost**: crops marked tender can die in winter unless in a **greenhouse** (glass above within 8 blocks, nothing solid in between).
- **Climate**: crops have a biome warmth range. Outside it they grow at 0.6 (0.3 far outside).
- **Water**: dry farmland slows medium-water crops (0.6) and stops high-water ones (lettuce, cucumber). Rain counts.
- **Soil fertility**: 0 to 100. Each harvest takes some; peas, beans and lentils give some back.
- **Rotation**: a different family from the last crop harvested there gives ×1.15 and a chance of extra yield. The same family again gives ×0.85.
- **Fallow**: empty farmland regains 6 fertility per day (20 minutes), up to 80.

Read it all with the **Soil Probe**, or sneak and right-click farmland or a crop with any hoe.

### Fertiliser
- **Compost**: right-click a full composter to get 2 Compost (and maybe bone meal).
- **Manure**: right-click a cow, pig, sheep, horse, goat, chicken... with a shovel (10 min cooldown per animal).
- Right-click farmland (or the crop on it) to add +20 / +30 fertility. Bone meal still speeds a crop but costs a little fertility.

### Tools (crafting, shapeless)
- **Scythe**: iron hoe + 2 iron ingots + stick. Break a ripe crop to reap the 3x3 around it and replant from your seeds.
- **Seed Bag**: 3 leather + string. Sneak + right-click air fills it from your pack, right-click farmland sows 3x3, sneak + left-click air empties it.
- **Watering Can**: bucket + 2 iron ingots + copper ingot. Right-click water to fill, farmland to water 3x3.
- **Soil Probe**: stick + iron nugget + copper ingot.
- **Farmer's Almanac**: book + wheat seeds. A clickable guide (same as `/farm`).

### Stations (signs)
Write the header on line 1 of a sign, and `public` on line 2 if anyone may use it. Hold the goods and right-click the
sign to load batches. Right-click again later to collect. Right-click empty-handed for the recipe book.
- `[Mill]`: a grindstone within 3 blocks. Wheat/barley → flour, rye → rye flour, oats → oatmeal, rice → polished rice, mustard → mustard paste.
  Mills inside a town count toward town production (`farming_mill` in kingdoms.yml).
- `[Press]`: a piston and a cauldron within 3 blocks. Grapes → must, apples/pears → juice, olives → oil, cherries → juice.
- `[Drying Rack]`: 2 fences within 2 blocks. Barley → malt, hops → dried hops, grapes → raisins, plums → prunes, saffron → threads,
  woad → blue dye, madder → red dye, flax/hemp/cotton → string, peppers → dried peppers.

### Kitchen
24 foods are crafted (shapeless) from the new crops and goods: rye bread, white loaf, oatcakes, porridge, pottage,
onion soup, pease pottage, bean stew, lentil stew, garden salad, spinach pie, root mash, squash soup, stuffed peppers,
rice pudding, saffron rice, strawberry tart, blueberry pie, cherry pie, apple pie, berry crumble, focaccia, raisin bun
and ploughman's lunch. Each gives extra food and saturation on top of its base item, and some give a short effect.
The almanac's Kitchen chapter lists the ingredients.

## Commands
- `/farm` or `/farm guide`: open the almanac.
- Admin (`medievalrealms.admin`): `/farm give <player> <item> [amount]` (ids `farm_*`, also via `/realm give`),
  `/farm ripen` (crop or tree you look at), `/farm info`, `/farm reload`.

## Admin notes
- Everything is in `farming.yml`: crop table (kind, host block, seed/produce look, yield, grow minutes, seasons,
  tender, temperature, water, fertility drain, overlay, wild biomes), soil, frost, greenhouse, tools, stations,
  recipes, goods and foods. Add a crop by adding an entry. Its items `farm_seed_<id>` and `farm_<id>` appear automatically.
- Performance: `growth.crops-per-batch` crops are processed every `growth.tick-interval` ticks. Growth is time-based,
  so larger farms are only checked less often. Unloaded crops catch up at most `unloaded-catch-up-minutes`.
- Data: `data/farming/crops.yml` and `data/farming/soil.yml` (sparse: only farmed soil that differs from the start value).
- Overlays and hanging fruit are non-persistent ItemDisplays tagged `medievalrealms:farming_display`. They respawn as needed and are removed on disable.
- Custom items use vanilla looks (names and lore). With `resource-pack.custom-item-models: true` in config.yml and the heraldry pack,
  each item gets the model `medievalrealms:<item_id>`. Drop PNGs in `heraldry/item_textures/` to retexture them.
- Farm items cannot be placed, fed to animals, smelted, or used in vanilla recipes. Only the farming recipes accept them.
- **Taverns**: there is no ingredient API, so brewing is not wired in. To brew with farm goods, add the ids to drink specs in
  `taverns.yml`, e.g. `"WHEAT|farm_barley|farm_malt": 6`, `"farm_dried_hops": 2`, `"farm_grape_must": 3`, `"farm_apple_juice": 3`.
- Recipes use exact item matching. Renaming goods in the config makes items made before the change stop matching the recipes.
- Garlic and other herbs are left to the herbalism module.

## API calls to double-check at compile time
- `com.destroystokyo.paper.event.block.BlockDestroyEvent#setWillDrop` (physics drops of tracked crops).
- `org.bukkit.Tag.REPLACEABLE`, `Tag.DIRT`, `Tag.FENCES`, `Tag.WALLS`.
- `Block#getTemperature()`, `Block#getLightFromSky()`, `Block#breakNaturally(ItemStack)`.
- `org.bukkit.block.data.type.Farmland#getMoisture/setMoisture/getMaximumMoisture`, `Levelled` for the composter, `Leaves#setPersistent`.
- `ItemDisplay` with `setTransformation`, `setBillboard(Display.Billboard.VERTICAL)`, `setPersistent(false)`.
- `RecipeChoice.ExactChoice`, `ShapelessRecipe#addIngredient(RecipeChoice)`, `HumanEntity#discoverRecipes(Collection)`,
  `PrepareItemCraftEvent#getRecipe`, `BlockCookEvent`.
- `LootGenerateEvent#getLoot/setLoot/getLootTable/getInventoryHolder`, `WanderingTrader#getRecipes/setRecipes`, `MerchantRecipe(ItemStack,int)`.
- `PlayerInteractEvent#setUseInteractedBlock(Event.Result)`, `PlayerBucketFillEvent#getHand`.
- Sounds: `BLOCK_SWEET_BERRY_BUSH_PICK_BERRIES`, `BLOCK_COMPOSTER_EMPTY`, `BLOCK_ROOTED_DIRT_PLACE`, `BLOCK_MUD_BREAK`,
  `BLOCK_AZALEA_LEAVES_BREAK`, `BLOCK_BAMBOO_WOOD_PLACE`, `ITEM_BUNDLE_INSERT`, `ITEM_BUNDLE_REMOVE_ONE`.
- Season detection calls the seasons service's `isSeasonal(World)` by reflection (falls back to overworld-only).
