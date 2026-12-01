# Custom Enchantments (`enchants` module)

Settings: `plugins/MedievalRealms/modules/enchants.yml`. Enchantments are stored on items as data (lore lines with
roman numerals + glint), not as vanilla enchantments, so they survive alongside vanilla ones.

## Getting them
- **Enchanting table** - each enchant has a chance (10% + 0.6% per level spent) to add a custom enchantment too.
- **Tomes in loot** - vanilla structure chests (15%, doubled in rich structures); clearing a dungeon (50%), slaying a
  dungeon boss (35%), forging a masterwork (50%). Dungeon loot tables can also list `custom:cenchant_book`.
- **[Arcanist]** - write `[Arcanist]` on a sign within 4 blocks of an enchanting table and 8 bookshelves. Right-click
  to buy level I tomes (price by rarity) or a Mystery Tome.
- **Anvil** - put an item on the left and a tome (or another item of the same type) on the right. Two equal levels
  make the next level; tome + tome combines too. Costs experience by rarity and level (max 39).

## The enchantments
| Enchantment | Max | Rarity | Items | Effect |
|---|---|---|---|---|
| Lifesteal | III | Rare | swords, axes, spears | heal 5%/level of damage dealt (conflicts Vampiric) |
| Cleave | III | Uncommon | axes | 20%/level of the hit to up to 4 nearby foes |
| Bleed | III | Uncommon | swords, axes, spears | chance to bleed 1 dmg/s |
| Venom | III | Uncommon | swords, spears, bows, crossbows | chance to poison |
| Frostbite | II | Uncommon | swords, axes, tridents, bows, crossbows | chance to slow and freeze |
| Blessed | III | Common | melee weapons, bows | +15%/level vs undead, may set them alight |
| Executioner | III | Rare | swords, axes | +12%/level vs targets under 30% health |
| Berserk | III | Rare | swords, axes, maces | more damage the lower your health |
| Vampiric | II | Rare | melee weapons | heal on kill (conflicts Lifesteal) |
| Thorns of Briar | III | Uncommon | armour | attackers may take damage (levels add up) |
| Featherstep | III | Common | boots | -34% fall damage per level, III = none |
| Swiftness | II | Uncommon | boots, leggings | +8% speed per level |
| Vitality | III | Rare | chestplates, leggings | +1 heart per level |
| Guardian | III | Uncommon | armour | -4% damage per level, max 32% |
| Lumberjack | I | Rare | axes | fells the whole tree (96 logs max) |
| Vein Miner | I | Rare | pickaxes | mines the whole ore vein (48 max; conflicts Excavator) |
| Smelting Touch | I | Uncommon | pickaxes, shovels, axes | drops come out smelted (not logs; conflicts Silk Touch) |
| Excavator | I | Legendary | pickaxes, shovels | 3x3 digging (conflicts Vein Miner) |
| Harvester | II | Common | hoes | replants crops; II reaps 3x3 |
| Telekinesis | I | Uncommon | tools, melee weapons | drops and xp go straight to your inventory |
| Magnet | III | Uncommon | leggings | pulls items within 5/7/9 blocks |
| Owl's Sight | I | Common | helmets | night vision |
| Aqua Lungs | II | Common | helmets | water breathing; II adds Dolphin's Grace |
| Archer's Volley | II | Rare | bows | 2 extra arrows per level (conflicts Explosive) |
| Explosive Arrows | II | Legendary | bows, crossbows | small blast on impact |
| Grappling | II | Rare | fishing rods | reel in a grounded hook to fly to it (no fall damage after) |
| Soulbound | I | Legendary | anything | kept on death, returned on respawn |
| Wisdom | III | Uncommon | weapons, mining tools, bows | +25% xp per level |

Sneak to switch off Lumberjack, Vein Miner, Excavator and Harvester II. Area mining stops before the tool breaks.

## Commands (admin)
`/cenchant list` (everyone), `/cenchant give <player> <id|random> [level]`, `/cenchant apply <id> [level] [force]`,
`/cenchant remove <id|all>`, `/cenchant reload`. Custom items: `cenchant_book` (random) and `cenchant_book_<id>`.

## Admin notes
- Each enchantment: `enabled`, `max-level`, `weight`, `vanilla-conflicts` and tuning keys under `enchants.<id>`.
- Extra blocks are broken with `Player#breakBlock` after a `Protection.canBuild` check, so claims, drops events,
  durability and other modules all see normal breaks; a guard stops chain reactions. Explosive arrows use
  `Combat.explode` (PvP/faction rules; block damage only with `break-blocks` + `combat.block-damage` + build rights).
- Enchantment damage (Cleave, Bleed, Briar, explosions) is dealt with a guard so it never re-triggers enchantments.
- Vitality/Swiftness are player attribute modifiers (`medievalrealms:cenchant_vitality/_swiftness`), removed on quit
  and disable. Soulbound items waiting for a respawn are saved in `data/enchants/soulbound.yml`.
- Fires `custom_enchant / <id> / level` progress events (table bonus, anvil result taken).

## API to double-check at compile time
- `PrepareAnvilEvent#getView()` returning `org.bukkit.inventory.view.AnvilView` with `getRenameText()`,
  `getRepairCost()`, `setRepairCost(int)`; result pickup relies on vanilla allowing a plugin-set result with cost > 0.
- `Player#breakBlock(Block)`, `Block#isPreferredTool(ItemStack)`, `Damageable#hasMaxDamage/getMaxDamage`.
- `AttributeModifier(NamespacedKey, double, Operation, EquipmentSlotGroup)`, `AttributeModifier#getKey()`.
- `Item#canPlayerPickup()`, `Item#getThrower()` (UUID), `World#spawnArrow(Location, Vector, float, float)`,
  `PlayerFishEvent.State.IN_GROUND`, `LootGenerateEvent#getLoot()` (mutable), `PersistentDataContainer#getOrDefault`.
- `ItemMeta#setEnchantmentGlintOverride(Boolean)`.
