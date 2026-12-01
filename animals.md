# Horses & Hounds (module `animals`)

Real horse and dog breeds with genetics and pedigrees. Breed them, keep records, and refine your bloodlines over generations.

## For players

### Breeds
Every horse is born with a breed. Wild horses get one from the biome they spawn in, so you'll find Arabians in deserts, Icelandics in snow, Friesians in swamps and so on.
**Horse breeds:** Arabian, Andalusian, Friesian, Shire, Clydesdale, Percheron, Spanish Jennet, Barb, Thoroughbred, Akhal-Teke, Mongolian, Icelandic, Fjord, Lipizzaner, Connemara, Exmoor Pony, Haflinger, Marwari.

A wolf turns into a dog of a breed when you tame it, again picked by biome. Wolves that were already tamed get a breed when their chunk loads.
**Dog breeds:** Irish Wolfhound, Mastiff, Greyhound, Bloodhound, Alaunt, Talbot, German Shepherd, Saint Bernard, Beagle, Border Collie, Dalmatian, Great Dane.

**Named crosses** get their own name. The rest are shown as "Arabian × Friesian", and more than 3 lines becomes "Mixed-blood" or "Cur":
Anglo-Arab (Arabian×Thoroughbred), Warlander (Andalusian×Friesian, warhorse), Irish Draught (Connemara×Clydesdale),
Irish Sport Horse (Irish Draught×Thoroughbred), Destrier (Barb×Percheron, warhorse), Courser (Barb×Spanish Jennet),
Lurcher (Greyhound×Border Collie), Staghound (Greyhound×Irish Wolfhound), Boarhound (Great Dane×Mastiff).

### Stats & genetics
- Horses have Speed, Jump, Health, Stamina and Temper. Dogs have Health, Attack, Speed, Nose and Loyalty. All use a 0–100 scale, and good breeding can push them past 100.
- Each stat comes from two alleles, one from each parent, and the animal shows the average of the two. There is also a hidden size gene and a hidden **Promise** (potential). Animals with high Promise tend to mutate upward.
- Foals can mutate. Crossbreeds get **hybrid vigour**, a small bonus.
- Every animal is a stallion or mare (dog or bitch), and you need one of each to breed.
- **Inbreeding:** the pedigree is checked 3 generations back. A foal of full siblings is 25% inbred, which lowers its stats by about 20%. Heavily inbred blood also mutates downward.
- Stats set the vanilla attributes: speed, jump strength, max health and attack. Each breed also has its own body size.
- **Temper** sets how hard a wild horse is to tame. **Bond** from feeding raises Temper and Loyalty by up to +15.

### Stamina (horses)
Galloping and jumping use up stamina, and walking or resting brings it back. The stamina bar shows on your action bar while you ride.
- Below 25% the horse is tired and slows down. Below 5% it's spent: it crawls and jumps badly.
- A spent, hot-tempered horse may throw you off.
- Desert breeds tire less in hot biomes, and northern ponies tire less in snow and taiga.
- Horses resting in their own stable recover 3× faster.

### Items (crafted, shapeless)
| Item | Recipe | Use |
|---|---|---|
| Breeder's Ledger | book + feather + ink sac + leather | Right-click a horse or dog to see its stats, alleles, Promise and a pedigree you can click through. Owners can rename the animal here. |
| Oats ×2 | wheat + 2 wheat seeds | Horse: +35% stamina, faster recovery for 2 minutes |
| Carrot Mash | 2 carrots + apple + bowl | Horse: builds bond (Temper) and helps tame wild horses |
| Dog Treat ×3 | bone meal + wheat + cooked beef | Dog: heals it and builds bond (Loyalty) |
| Marrow Bone | bone + cooked beef + cooked porkchop | Dog: heals it, and it deals +30% damage for 90 s |

An animal can gain bond once every 5 minutes.

### Dogs: breed gifts
To open the dog menu, **sneak and right-click your dog with an empty hand.**
- **Tracker** (Bloodhound, Talbot, Beagle, German Shepherd): choose *Track a scent* and write a player's name or a creature (`zombie`, `deer`, or a mob's name tag). The hound leads you toward it, leaves a particle trail, and your action bar shows the distance and compass direction. Range is 24 blocks plus 1.5 per point of Nose. Dogs with low Loyalty sometimes lose the trail.
- **Herder** (Border Collie, Lurcher): turn on *Herd flocks* and the dog drives nearby sheep, cows, goats and pigs toward you.
- **War dog** (Mastiff, Alaunt, Great Dane, Boarhound): +40% damage against monsters and players.
- **Hunter** (Greyhound, Irish Wolfhound, Beagle, Staghound...): +60% damage against animals, and a chance of double drops.
- **Guardian** (German Shepherd): +50% damage against whatever hurt you in the last 10 s.
- **Rescuer** (Saint Bernard): in cold biomes it warms and heals you. It also saves you from death once every 10 minutes.
- **Carriage** (Dalmatian): runs fast beside your horse, and your horse tires 15% slower.
- Dogs near their owner regenerate health, faster with higher Loyalty.

### Places you build
- **[Stable]**: put a sign with `[Stable]` on line 1, a name on line 2, and `public` or `private` on line 3. It needs at least 12 fences and gates and 2 hay bales within 6 blocks.
- **[Kennel]**: same idea for dogs. It needs 8 fences and 1 of: bone block, cauldron, barrel or composter.
- Right-click the sign to open the book menu:
  - *Register my horses/dogs*: adds your tamed animals that are standing in the yard (within 14 or 12 blocks).
  - A page for each animal with stats (hover to see alleles), plus Ledger, Name, Pair, At stud / Withdraw, and Unregister.
  - *Pair*: choose a male and a female. Both have to be in the yard, adult and rested. It costs 1 hay bale (2 bones for dogs), and inbreeding is shown before you confirm.
    A **matched pair** comes into love straight away, mutates more often and more upward, gets more Promise, has a 12% chance of twins, raises young that grow twice as fast, and recovers faster after the birth.
  - **Stud fees:** owners can put a male *At stud* for a copper fee. Other players with a female registered at the same stable can *Book this stud*. They pay up front and the pair is matched for 10 minutes.
    The foal belongs to the mare's owner. The stud's owner gets the fee, and the stable owner takes 10%. Owners who are offline get paid when they log in. If the pair doesn't breed in time, the fee is refunded.
  - If another player's animal tries to breed with yours without a booked stud, the breeding is refused.
- **Stud Book**: sign a Book & Quill with the title `Stud Book` and right-click a lectern with it. It shows server-wide leaderboards (overall, speed, jump, stamina, attack, nose), studs for hire with their locations, a breed census, and a ledger you can click for every animal.

### Breeding
Breed as in vanilla (golden carrots or apples for horses, meat for dogs). The breeder sees the foal's breed, sex, generation, how inbred it is and any mutations.
Every birth fires the progress event `horse_bred` / `dog_bred`, with the breed id as the key.

## Admin
- `/animals info | setbreed <breed> | stamina | reload` (needs `medievalrealms.admin`). These act on the animal you're looking at.
- Items for `/realm give`: `breeders_ledger`, `oats`, `carrot_mash`, `dog_treat`, `marrow_bone`.
- Config file: `modules/animals.yml`. It holds all breeds, stat ranges, colours, wolf variants, biomes, named crosses, genetics numbers, stamina, the stat-to-attribute mapping, structure requirements and fees.
- Data files: `data/animals/pedigree.yml` (records for every owned or bred animal) and `data/animals/payouts.yml`. Dead animals with no living descendants are pruned after 120 days.
- Animal data on the entity itself is stored in PDC keys `medievalrealms:animals_*` (`breed`, `genome`, `sire`, `dam`, `gen`, `inbred`, `owner`, `bond`, `stamina`, `herding`).

## For other modules (AnimalService)
- `breedOf(e)` returns a breed id such as `friesian`, a named cross such as `destrier`, or a composite of lines joined by `~` such as `arabian~friesian`. Use `breedName` to get the display name.
- `statsOf(e)` returns horse keys `speed jump health stamina temper` or dog keys `health attack speed nose loyalty`. Values are on a 0–100 scale (they can go above 100), already include inbreeding and bond, and the map is empty for untracked entities.
- `stamina(e)` is 0..1 for tracked horses, and 1 for everything else.
- `ownerOf(e)` returns the owner from our PDC key, falling back to the vanilla tame owner.
- Horses with the `warhorse` ability (Warlander, Destrier) get 0.6 knockback resistance.

## API calls to double-check at compile time
- `Attribute.JUMP_STRENGTH`, `Attribute.SCALE`, `Attribute.KNOCKBACK_RESISTANCE`, `Attribute.MOVEMENT_SPEED`, `Attribute.ATTACK_DAMAGE`, `Attribute.MAX_HEALTH`
- `RegistryAccess.registryAccess().getRegistry(RegistryKey.WOLF_VARIANT).get(NamespacedKey)`, `Wolf#setVariant/getVariant`, `Wolf#setCollarColor`
- `block.getBiome().getKey()` (it may be deprecated in favour of a registry key lookup)
- `EntityBreedEvent#getMother/getFather/getBreeder/getEntity`; `Animals#setLoveModeTicks`, `Animals#setBreedCause(UUID)`
- `AbstractHorse#setMaxDomestication/getDomestication/setDomestication`, `Tameable#setOwner(AnimalTamer)`
- `PlayerInputEvent#getInput().isJump()` (used for jump stamina cost)
- `Mob#getPathfinder().moveTo(Location, double)`, `Player#getTargetEntity(int)`, `Bukkit.getEntity(UUID)`
- `Player#getFreezeTicks/setFreezeTicks`, `ShapelessRecipe(NamespacedKey, ItemStack)`, `Bukkit.removeRecipe(NamespacedKey)`
- `EntitiesLoadEvent#getEntities`, `EntityTameEvent#getOwner`
