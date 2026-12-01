# Pets & Falconry (module `pets`)

Medieval companion animals and birds of prey. Everything works through items, book menus and signs.
There are no player commands. (Horses and dogs belong to the `animals` module.)

## Companions

| Pet | Body | Treat (tames it) | Useful gift | Cosmetic |
|---|---|---|---|---|
| Ferret | small white fox | Ferret Mince | hunts rabbits (drops go to you), digs loot out of burrows | war dance |
| Barn Cat | cat | Saucer of Cream | kills silverfish, endermites and rats. While **sitting** it stops pest spawns and farmland trampling within ~16 blocks | purrs |
| Raven | parrot | Carrion & Trinket | fetches loose items to you. Menu **[Scout]** lists travellers, hostiles and game nearby | caws, smoke |
| Goat | goat | Salt Lick | saddlebags (9 to 27 slots as it levels), jump boost | bleats, hops |
| Hedgehog | armadillo | Beetle Grubs | pricks hostile mobs that come close to you | snuffles |
| Owl | parrot | Field Mouse | at night or in the dark, hoots out nearby hostiles (only you see the markers), night vision from level 5 | turns its head |
| Truffle Pig | pig | Acorn Mash | roots up truffles and other finds on grass, podzol, moss | mud |
| Tortoise | small turtle | Dandelion Greens | stand still beside it to regenerate. Sneak beside it for resistance | naps |
| Jester Monkey | small ocelot | Candied Fig | japes: luck and haste for everyone near, and your other pets cheer up | juggles |
| Hart | brown llama | Honeyed Apple | speed while it is near, and it rams mobs that hunt you | bellows |

**Taming:** wild versions spawn near players in fitting biomes (shown as "Wild Ferret" and so on). Feed one its
treat to try taming it. Each try costs one treat. Cats, goats, armadillos, pigs, turtles and ocelots can also be
tamed from ordinary, unowned vanilla mobs using the matching treat. After taming you get a clickable
**[Give it a name]** prompt, which opens a book.

**Right-click your pet:** with an empty hand you get the pet book (stats, rename, sit/follow, send home,
saddlebags, scout, pack in egg, release). Holding food feeds it. Sneak and right-click to fuss over it (raises mood).

**Needs:** food (0 to 100) drops while a pet is out. A hungry pet grows unhappy, and a sulking pet (mood under 25)
won't use its gift or gain XP. Feed it its treat (best) or its usual diet. Pets at home slowly settle back to normal.
**Levels 1 to 10:** XP comes from time out, using gifts and feeding. Each level adds health and strength to its gift.
**Fainting:** a pet never dies. It faints and recovers at home after 5 minutes.

**Pet Whistle:** right-click opens your roster (call, sit, send home, open menu). Sneak and right-click calls every
pet that is out back to heel. By default you may keep 12 animals and have 3 companions out at once.

**Pet Eggs:** use **[Pack in egg]** to turn a pet into a tradeable egg item. Whoever hatches it (right-click)
becomes its owner. Each egg is tied to its pet by a serial, so copied eggs crumble.

## Falconry

Birds: Peregrine (fastest, small game and birds), Goshawk (accurate, bonus in forests, 2 strikes),
Golden Eagle (takes foxes and hostile mobs, 3 strikes), Gyrfalcon (strong all-rounder), Merlin (weak, learns fast).
Each bird is tamed with a **Falconer's Lure** while you wear a **Falconer's Glove** in your off hand.

* Wear the glove in your off hand and your bird perches on your shoulder.
* **Right-click with an empty main hand:** launch the bird at the creature you are looking at. It climbs, stoops,
  strikes and brings the drops back to you. With no target in view it takes a training flight. If the bird is
  away, the same click calls it back.
* **Sneak and right-click:** put on or take off the **Falcon Hood**. A hooded bird stays calm on the glove. An
  unhooded bird with low obedience may fly off. Launching while it is still hooded makes it flail, and a disobedient
  bird may bolt.
* A bird that flew off sits somewhere nearby. Right-click a **Falconer's Lure** within 64 blocks to recall it.
  Unrecalled strays go home after 20 minutes and lose obedience.
* **Training:** speed, accuracy and obedience (0 to 100) improve with hunts, strikes, returns and training flights.
  A well-fed bird may refuse to hunt, and a starving one obeys less. Feed it raw meat or a lure while it is perched.
* Prey: rabbits, chickens, bats and **pheasants**, a new game bird spawning in grassland that drops Raw Pheasant
  (roast it in a furnace, smoker or campfire). Eagles and gyrfalcons also take foxes, and eagles take hostile mobs.

## Stations

* **`[Mews]`** sign (falcon house): needs at least 2 fences with open air above them within 4 blocks of the sign,
  and a roof (a solid block, slab or stair) within 7 blocks above the sign. Right-click to house or take out birds
  (raptors, ravens, owls). Housed birds sit on the fence perches, are fed, heal (a fainted bird housed here
  recovers at once) and train slowly. Hunting within 64 blocks of your own mews trains 1.5x faster.
* **`[Pet Shop]`** sign (line 2 = shop name): the owner right-clicks while holding a pet egg, whistle, treat or
  falconry gear and presses **[Stock item in hand]**, then writes the price (in copper) in a book. Other players
  right-click to buy. If the owner is offline, earnings are paid when they next join. Breaking the sign drops the
  wares.

## Items (ids for `/realm give` or `/petsadmin give`)

`pets_ferret_mince, pets_cream_saucer, pets_carrion_morsel, pets_salt_lick, pets_beetle_grubs, pets_field_mouse,
pets_acorn_mash, pets_dandelion_greens, pets_candied_fig, pets_honeyed_apple, pets_falconers_lure, pets_whistle,
pets_falconers_glove, pets_falcon_hood, pets_truffle, pets_pheasant_raw, pets_pheasant_roast, pets_egg` and fresh eggs
`pets_egg_<species>` (for example `pets_egg_goshawk`). All but the truffle, pheasant and eggs have shapeless
recipes made from vanilla ingredients (see `PetItems.FOODS`).

## Admin

`/petsadmin give <player> <id> [n]`, `/petsadmin wild <species>`, `/petsadmin pheasant`, `/petsadmin egg <species>`,
`/petsadmin list [player]` (permission `medievalrealms.admin`). Every number is in `modules/pets.yml`.
Data is stored in `data/pets/pets.yml` and `data/pets/shops.yml`. Station type ids are `pets_mews` and `pets_shop`.

Pet bodies are **non-persistent** entities tagged `mr_pet`, carrying the pet id in their PDC and `Keys.OWNER`.
They are spawned from saved records when the owner is online (followers) or a player is near (sitting, mews and
strayed birds), and removed on disable. A stale entity whose id doesn't match the current body is deleted, so pets
never duplicate. Goats and hedgehogs (brain-AI mobs) are driven by an invisible pig navigator (tag `mr_pet_nav`),
with the visible body teleported onto it every tick. Raptors on the glove or in flight have AI and gravity off and
are moved along a steered path by per-tick teleports.

## API calls to double-check at compile time

* `Bukkit.getMobGoals().removeAllGoals(mob)`, `Mob#getPathfinder().moveTo(LivingEntity|Location, double)`, `Pathfinder#setCanFloat`
* `Attribute.SCALE`, `Attribute.MAX_HEALTH`, `Attribute.MOVEMENT_SPEED`
* `Cat.Type.TABBY/...` (registry-backed constants), `Cat#setCatType`, `Fox#setFoxType(Fox.Type)`, `Llama#setColor`, `Parrot#setVariant`
* `Breedable#setAgeLock/setBreed`, `Mob#setLootTable(null)`, `Item#getThrower()/getOwner()/setOwner(UUID)`
* `block.getBiome().getKey()` (possibly deprecated, same use as the fishing module)
* `PotionEffectType.JUMP_BOOST/HASTE/RESISTANCE`, `Sound.ENTITY_ARMADILLO_AMBIENT`, `Sound.ENTITY_GOAT_RAM_IMPACT`, `Sound.BLOCK_ROOTED_DIRT_BREAK`
* `FurnaceRecipe/SmokingRecipe/CampfireRecipe` with `RecipeChoice.ExactChoice`, `Bukkit.addRecipe/removeRecipe`
* `EntityEnterLoveModeEvent`, `EntityTransformEvent`, `PlayerLeashEntityEvent`, `Inventory#getHolder(false)`
* Off-hand right-click: this relies on the client sending a use-item packet for the off hand (glove) when the main
  hand is empty, which fires `PlayerInteractEvent` with `EquipmentSlot.OFF_HAND`. The glove also works in the main hand.
