# Fishing (module id `fishing`)

A full fishing overhaul: 70 species (24 common, 22 uncommon, 11 rare, 6 epic, 7 legendary), each with its own habitat, time and weather. Catches have a real weight and length, trophy specimens, and a reeling minigame for rare fish. The module also adds custom rods and bait, junk and treasure tables, treasure maps that lead to buried chests, filleting, a journal, fish mounted on walls, tournaments and fishmonger NPCs.

Config: `plugins/MedievalRealms/modules/fishing.yml` (heavily commented). Data: `plugins/MedievalRealms/data/fishing/*.yml`.

---

## Player guide

### Catching fish
Fish with any rod. What bites depends on:
- **Habitat at the bobber.** `river`, `ocean`, `warm_ocean`, `cold_ocean`, `deep_ocean`, `swamp`, `lake` (still water in other land biomes), `jungle`, `mountain` (cold or high biomes, or water above Y 110) and `cave` (below Y 40 with no sky light; cave water counts as cave only).
- **Time.** dawn / day / dusk / night.
- **Weather.** clear / rain / thunder. Rain fish also bite in thunder.
- **Moon phase.** Some legendaries only bite at a full or new moon.
- **Your rod tier.** Big fish need a strong rod.
- **Your bait.**

Use `/fish here` to see the habitat tags, conditions and how many kinds of fish could bite where you stand.

Every catch is fish, junk or treasure. Luck of the Sea and rod luck move the odds from junk toward treasure.

### Weight, length and trophies
Each fish rolls a weight on a bell curve around its species' mean, between the species' minimum and maximum. Length grows with weight. Now and then a catch rolls high on that curve and becomes a **TROPHY**: it gets a gold tag, a glint and a sell bonus. The fish's lore shows its rarity, weight, length, who caught it, the date and its value. All of this data is also stored in the item itself.

### The reeling minigame (rare, epic and legendary fish)
When a strong fish bites, the hook stays in the water and a fight begins:
- The **action bar** shows a tension bar: blue = slack, green = safe, red = strain, dark red = snap. The white block is your line.
- The **boss bar** shows the fish's stamina.
- **Release SNEAK** to reel in. Tension rises and the fish tires, fastest while you're in the green zone.
- **Hold SNEAK** to give line. Tension falls, but the fish recovers a little.
- *"It's running!"*: the fish pulls hard, so give line. *"It's swimming at you!"*: tension drops, so reel.
- If tension reaches the rod's break point, or stays in the red too long, the line **snaps** and your rod loses durability. If it stays slack too long, or the fight drags on, the fish **escapes**.
- Better rods widen the green zone, raise the break point, survive strain longer and tire fish faster.

### Rods
| Rod | Tier | Notes | Recipe (shapeless) |
|---|---|---|---|
| Fishing Rod (vanilla) | 0 | base stats | vanilla |
| Willow Rod | 1 | +5% zone | rod, 2 string, 2 sugar cane |
| Ash Rod | 2 | +10% zone | rod, 2 iron ingot, 2 string, birch log |
| Yew Rod | 3 | +15% zone, +1 luck | rod, 2 gold ingot, dark oak log, cobweb, string |
| Angler's Masterwork Rod | 4 | +20% zone, +2 luck | rod, 2 diamond, 2 prismarine crystals, nautilus shell, cobweb |

You can upgrade a custom rod by using it as the "fishing rod" ingredient in a higher recipe.

### Bait
One bait is used per catch. The off hand is checked first, then your inventory.
- **Earthworm**: sometimes found when you break grass or dirt with a shovel or bare hand. Helps common and freshwater fish.
- **Bread Ball** (1 bread gives 4): carp, bream, roach, tench.
- **Glowberry Lure** (2 glow berries + string gives 3): cave and deep fish, rare and better tiers. The Abyssal Lanternmaw only bites on this lure.
- **Swamp Leech**: found in mud, mangrove roots and swamp dirt. Helps eels, catfish and swamp fish.
- **Shiny Spinner** (3 iron nuggets + gold nugget + string gives 2): predators such as pike, perch, zander, trout and sea bass. Less junk, more treasure.

### Junk, treasure and treasure maps
Junk includes soggy boots, driftwood, lily pads and leeches. Treasure includes copper, silver and gold coins, enchanted books, nautilus shells, gems, pearls and the **Message in a Bottle**.
Right-click a bottle to read the letter and get a **Treasure Map**. The map marks a spot on dry land 150–600 blocks away. Hold the map to see the distance and direction on your action bar; right-click it to see the coordinates. Break any block within 3 blocks of the mark with a **shovel** and a treasure chest appears, full of loot. Unclaimed maps expire after 14 days.

### Filleting
Craft a **Fillet Knife** (iron ingot over stick). Then do one of these:
- Hold the knife in your main hand and a fish in your off hand, and right-click.
- Hold a fish, carry the knife anywhere in your inventory (or in your off hand), and **sneak-right-click**.

You get about one fillet per 0.6 kg (between 1 and 16). Sometimes you also find a **River Pearl**, a **Lost Gold Ring** or a few coins inside. Pearls and rings sell to the fishmonger.

### Trophies on your wall
Craft a **Trophy Plaque** (8 oak planks around an item frame). To mount a fish:
- Hold the fish in your main hand and the plaque in your off hand, then **sneak-right-click a wall**, or
- Look at a wall and type `/fish mount` (the plaque can be anywhere in your inventory).

The fish hangs on the wall, sized by its weight, with a plaque showing the species, weight, catcher and date. Right-click it as the owner to take it down; you get the fish back and, by default, the plaque too. Anyone else who right-clicks sees who caught it.

### Journal and records
- `/fish journal`: every species, paged. Undiscovered fish show as `???` with a habitat hint (legendaries show a riddle). Discovered fish show your catch count, personal best and the server record.
- `/fish records [page]`: the server record holder for each species.

### Selling
- `/fish sell hand` or `/fish sell all`. If `selling.require-fishmonger` is on, you must be near a fishmonger.
- Right-click a **Fishmonger** NPC to open the sell menu. Put fish, pearls or rings in the slots and press **Sell**, or use **Sell all fish in my bags**. Anything left in the menu is returned when you close it.
- `/fish value` price-checks the item in your hand.
- Price = weight × price per kg × rarity multiplier (× trophy bonus) × the global multiplier.

### Tournaments
While a tournament runs, a boss bar shows the time left and the current leader. The heaviest single fish wins. The top 3 are announced and split the prize pool (60/30/10 by default). Winners who are offline are paid when they next join.

---

## Commands
| Command | Permission | Description |
|---|---|---|
| `/fish journal [player]` | – (other players: admin) | Journal GUI |
| `/fish records [page]` | – | Server records |
| `/fish sell <hand\|all>` | – | Sell fish |
| `/fish value` | – | Price check |
| `/fish mount` | – | Mount the held fish on the wall you look at |
| `/fish here` | – | Habitat and conditions at your position |
| `/fish tournament start <minutes> [prize]` / `stop` / `cancel` / `status` | `medievalrealms.admin` | Tournaments (`stop` pays prizes, `cancel` doesn't) |
| `/fish fishmonger [remove]` | `medievalrealms.admin` | Place a fishmonger at your position, or remove the nearest one within 5 blocks |
| `/fish give <species> [player] [kg\|trophy]` | `medievalrealms.admin` | Give a specific fish |
| `/fish reload` | `medievalrealms.admin` | Reload fishing.yml (species, rods, bait, recipes) |

Alias: `/fishing`.

## Custom item ids (`/realm give <player> <id>`)
Rods: `willow_rod`, `ash_rod`, `yew_rod`, `anglers_masterwork_rod`.
Bait: `earthworm`, `bread_ball`, `glowberry_lure`, `swamp_leech`, `shiny_spinner`.
Other items: `fillet_knife`, `trophy_plaque`, `message_in_a_bottle`, `treasure_map` (blank), `river_pearl`, `lost_ring`, `fish_fillet`, `cooked_fish_fillet`.
Fish: `fish_<speciesId>` (random weight), for example `fish_northern_pike`.

---

## Admin notes
- **Species, rarities, rods, bait, loot tables** all live in `fishing.yml`. Add a species by copying a block under `species:`. Optional species conditions: `moon`, `min-y`, `max-y`, `min-rod-tier`, `bait: [ids]`, `hint`.
- **Custom biomes**: use `habitats.biome-overrides` to map a biome key to habitat tags.
- **Minigame balance**: global settings are under `minigame:`, per-tier settings under `rarities.<tier>.difficulty`. Turn `minigame: false` on a tier to make its fish instant catches.
- **Data files** (`data/fishing/`):
  - `players.yml`: per-player stats
  - `records.yml`: server records
  - `trophies.yml`: mounted fish, with the item stored as Base64
  - `treasure.yml`: active treasure spots
  - `fishmongers.yml`
  - `tournament.yml`: the running tournament (it survives restarts) and unpaid prizes
- **Persistent entities**: wall trophies (ItemDisplay + TextDisplay + Interaction, tagged `mr_trophy`) and fishmongers (Villager, tagged `mr_fishmonger`) are persistent. The data files are the source of truth. When a chunk's entities load, missing entities are re-created and orphaned ones (ids not in the data) are removed. Fishmongers are invulnerable and can't be turned into other mobs (for example by lightning).
- **FishService**: `rollCatch(angler, loc)` uses vanilla rod stats and no bait, and never starts the minigame. If `angler` is non-null, the catch is recorded (journal, records, tournament, `fish_caught`). If `angler` is null, nothing is recorded and the lore reads "Caught by: a village fisher".
- **Progress events**: `fish_caught` (speciesId, kg) for every landed fish. `fish_sold` (speciesId, copper) per fish stack sold; pearls and rings sold as extras don't fire it.
- **Crafting guard**: fishing items can't be used as plain vanilla ingredients, and the fishing recipes refuse other custom items (for example silver coins used as iron nuggets). Custom rods are allowed in the rod recipes so you can upgrade them.
- When treasure maps search for land they load chunks asynchronously (`World#getChunkAtAsync`), up to `treasure-map.attempts` tries.
- If the trophy plaque text faces into the wall on your client version, set `trophies.flip-text: true`.

## API calls to double-check at compile time
These were written from memory against Paper 26.x and could not be compiled here:
- `PlayerFishEvent`: cancelling `CAUGHT_FISH` / `REEL_IN` keeps the bobber in the water. Also `getCaught()` as `Item` + `Item#setItemStack`, and `setExpToDrop` / `getExpToDrop`.
- `FishHook#getMinWaitTime/setMinWaitTime/getMaxWaitTime/setMaxWaitTime`, `FishHook#setVelocity`.
- `Player#getCurrentInput().isSneak()`.
- `Biome#getKey()` (`Habitats.biomeKey`). It may be deprecated in favour of a registry lookup on newer builds.
- `Damageable#setMaxDamage(Integer)`, `hasMaxDamage()`, `getMaxDamage()` for custom rod durability.
- `PlayerInventory#getItem(EquipmentSlot)` / `setItem(EquipmentSlot, ItemStack)`.
- `RegistryAccess.registryAccess().getRegistry(RegistryKey.ENCHANTMENT).get(NamespacedKey)`.
- `EnchantmentStorageMeta#addStoredEnchant`.
- `World#getChunkAtAsync(int,int)` (assumed to complete on the main thread), `World#getHighestBlockAt(x, z, HeightMap.MOTION_BLOCKING_NO_LEAVES)`.
- `ItemDisplay#setItemDisplayTransform(ItemDisplayTransform.FIXED)`, `TextDisplay#text/setBackgroundColor/setShadowed/setLineWidth/setAlignment`, `Interaction#setInteractionWidth/Height/setResponsive`.
- `Chunk#isEntitiesLoaded()`, `EntitiesLoadEvent#getEntities()`.
- `Villager.Profession.FISHERMAN` (a registry-backed constant), `Villager#setVillagerLevel`.
- `HangingPlaceEvent#getItemStack()`, `EntityTransformEvent`.
- `Inventory#getHolder(false)`.
- Particles `SPLASH`, `FISHING`, `ITEM` (with ItemStack data), `HAPPY_VILLAGER`, `TOTEM_OF_UNDYING`.
- Sounds `EVENT_RAID_HORN`, `ENTITY_FISH_SWIM`, `ENTITY_COD_FLOP`, `ITEM_BOTTLE_EMPTY`, `ENTITY_ITEM_FRAME_ADD_ITEM/REMOVE_ITEM`, `ENTITY_VILLAGER_TRADE`.
- `Bukkit.addRecipe` / `removeRecipe`. After `/fish reload`, clients may need to rejoin to see changed recipes (or call `Bukkit.updateRecipes()`).
