# Medieval Weapons (`weapons`)

Seven medieval weapons with their own recipes, material tiers (iron, diamond, netherite), a forging
quality rolled at crafting, and a damage bonus while mounted. Vanilla already has spears and maces, so this
module doesn't add them.

Package `com.medievalrealms.weapons`. Config: `plugins/MedievalRealms/modules/weapons.yml`.

## Player guide

### Getting weapons
Craft them at a crafting table. All recipes are added to your recipe book when you join. In the default
recipes, `M` is the tier material (iron ingot, diamond or netherite ingot) and `S` is a stick.

| Weapon | Recipe (default) | Base item |
|---|---|---|
| Halberd | ` MM` / ` SM` / `S  ` | hoe |
| Warhammer | `MMM` / `MSM` / ` S ` | axe |
| Flail | `  M` / ` C ` / `S  ` (C = chain) | shovel |
| Longsword | ` M ` / ` M ` / `MSM` | sword |
| Throwing Axe | `MM` / `MS` (2x2, works in the inventory grid) | axe |
| Longbow | ` WS` / `WLS` / ` WS` (W stick, S string, L leather) | bow |
| Arbalest | `IBI` / `STS` / ` P ` (iron ingot, iron block, string, tripwire hook, planks) | crossbow |

### Forging quality
The recipe preview shows "Its quality is revealed at the forge". When the weapon reaches your inventory,
its quality is rolled:

| Quality | Chance | Damage | Durability |
|---|---|---|---|
| Crude | 20 % | x0.88 | x0.75 |
| Common | 50 % | x1.00 | x1.00 |
| Fine | 23 % | x1.10 | x1.20 |
| Masterwork | 7 % | x1.22 | x1.50 (glows, announced to the server) |

The quality appears in the name ("Fine Diamond Halberd") and in the lore as stars.

### What each weapon does
- **Halberd** - +1.25 block reach, slow and heavy (5 % slower walking while held). Sneak and land a full
  swing for a **sweeping blow** that hits up to 4 more enemies in front of you for 60 % damage.
  Deals +25 % to riders.
- **Warhammer** - deals more damage the more armor the target wears (+3 % per armor point, up to +60 %).
  Extra knockback. Disables shields like an axe.
- **Flail** - its head swings around shields, so **shield blocking doesn't stop it**. A full swing has a
  25 % chance to **stagger** the target (Slowness II for 2 s).
- **Longsword** - fast (1.7 attacks/s), sweeps like a sword. **Sneak + right-click to parry**: for 0.6 s,
  melee hits from the front deal 75 % less damage and the attacker is slowed. 4 s cooldown.
- **Longbow** - takes 1.5 s to draw fully instead of 1 s. Arrows fly 30 % faster and hit 25 % harder
  (quality also counts). A full draw always crits.
- **Arbalest** - bolts fly 25 % faster, hit 50 % harder and **pierce** 2 targets. After each shot it needs
  2.5 s to reload. This cooldown also blocks your other crossbows, because Minecraft cooldowns apply per item type.
- **Throwing Axe** - **right-click to throw** it (sneak + right-click to throw at doors, chests and other
  usable blocks). It deals 130 % of its melee damage and drops where it lands; only you can pick it up.
  With `return-mode: return` it flies back into your inventory instead. Each throw costs 1 durability.

### Mounted combat
While riding a horse (or any mount or vehicle), your medieval weapons deal **+20 %** damage. This covers
melee, longbow and arbalest arrows, and thrown axes. Set `mounted.all-weapons: true` to apply it to vanilla
weapons as well.

### Commands
| Command | Permission | |
|---|---|---|
| `/weapons list` | - | List weapons and their item ids |
| `/weapons inspect` | - | Show quality and stats of the weapon in hand |
| `/weapons give <player> <item> [quality\|random]` | `medievalrealms.admin` | Give a weapon, e.g. `halberd_diamond masterwork` |
| `/weapons reload` | `medievalrealms.admin` | Reload weapons.yml, re-register items and recipes |

`/realm give <player> <id>` also works for every weapon. It gives Common quality.
Item ids: `halberd_iron|diamond|netherite`, `warhammer_*`, `flail_*`, `longsword_*`, `throwing_axe_*`,
`longbow`, `arbalest`.

## Admin notes
- Every number is in `weapons.yml`: damage, attack speed, reach, special-effect values, quality weights,
  tier bonuses and recipes. Recipe ingredients can be `TIER` (the tier's ingot), a material, or alternatives
  such as `"IRON_CHAIN|CHAIN"`.
- Turn a weapon off with `enabled: false`. Don't delete its section: missing sections fall back to the jar
  defaults. Turn tiers off with `material-tiers.enabled: false` or `tiers.<id>.enabled: false`. The base tier
  always exists.
- Weapons carry their own `ATTACK_DAMAGE`/`ATTACK_SPEED`/`ENTITY_INTERACTION_RANGE`/`MOVEMENT_SPEED`/
  `ATTACK_KNOCKBACK` modifiers (main hand), so their stats work without the plugin. Only the special effects
  need the plugin. Changing config numbers does not update weapons that already exist.
- Vanilla repairing in the crafting grid and the netherite smithing upgrade are blocked for these weapons,
  because both would strip their identity. Anvils and grindstones still work.
- Quality is stored in the item PDC (`medievalrealms:weapons_quality`, `weapons_mult`). An unforged weapon,
  e.g. from an autocrafter, is rolled when it reaches a player's inventory: on pickup, inventory close,
  join, or first use.
- Thrown axes that are still in flight when the server stops go back to their owner, or drop where they are.
- Recipes are removed on disable.

## API calls to double-check at compile time
- `new AttributeModifier(NamespacedKey, double, AttributeModifier.Operation, EquipmentSlotGroup)` and
  `Attribute.ENTITY_INTERACTION_RANGE`, `Attribute.ATTACK_KNOCKBACK`, `Attribute.ARMOR`, `Attribute.MOVEMENT_SPEED`.
- `Damageable#setMaxDamage(Integer)`, `hasMaxDamage()`, `getMaxDamage()` (1.20.5+ item components).
- `EntityDamageEvent#isApplicable/getDamage/setDamage(DamageModifier.BLOCKING)` for the flail's shield
  bypass. This API is deprecated. If it is gone or does nothing, the flail falls back to being blocked
  normally (wrapped in try/catch). I am also not 100 % sure a fully shield-blocked hit still fires an
  uncancelled `EntityDamageByEntityEvent`.
- `LivingEntity#clearActiveItem()` and `HumanEntity#setCooldown(Material, int)` (warhammer manual shield
  disable, only used when the base item isn't an axe).
- `Snowball#setItem(ItemStack)` (ThrowableProjectile), `Item#setOwner(UUID)`.
- `AbstractArrow#setPierceLevel/getPierceLevel/setCritical/setDamage`.
- `Bukkit.getCurrentTick()`, `Bukkit.updateRecipes()` (only used by `/weapons reload`), `Bukkit.getEntity(UUID)`.
- `SmithingInventory#getInputEquipment()`, `PrepareSmithingEvent#setResult`.
- `ShapedRecipe#setCategory(CraftingBookCategory.EQUIPMENT)`, `RecipeChoice.MaterialChoice(List<Material>)`.
- `Material#isInteractable()` (possibly deprecated).
- `Tag.ITEMS_AXES`.
- Sounds used: `ITEM_TRIDENT_THROW/HIT_GROUND/RETURN`, `ITEM_SHIELD_BLOCK/BREAK`, `ENTITY_PLAYER_ATTACK_*`,
  `ITEM_ARMOR_EQUIP_IRON`, `BLOCK_ANVIL_USE/PLACE`, `ENTITY_ITEM_BREAK`, `UI_TOAST_CHALLENGE_COMPLETE`.
- Vanilla resets attack strength before the damage event. The code therefore detects a "full swing" by
  comparing the event's base damage with the player's `ATTACK_DAMAGE` attribute (>= 84 %), not with
  `getAttackCooldown()`.
