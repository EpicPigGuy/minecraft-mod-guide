# Herbalism

Wild herbs, herb gardens, apothecaries, remedies, new ailments and poisoned blades. Config: `modules/herbalism.yml`.

## Gathering herbs
Break grass, ferns, flowers, bushes, vines or leaves. Depending on the **biome** (and, with the seasons module, the **season**), you may find one of 16 herbs:
yarrow, comfrey, feverfew, chamomile, willow bark, mandrake, wolfsbane, nightshade, sage, rosemary, mugwort, lavender, garlic, foxglove, St John's wort, valerian.
Sometimes you also find **seeds**. Herb items can't be placed as blocks.

## Herb gardens
Till some farmland (at least 4) and put up a sign that reads `[Herb Garden]` (line 2 `public` lets anyone tend it). All farmland within 5 blocks belongs to the garden.
- Right-click the farmland with herb seeds to plant them. They grow over real time (faster in their season; bone meal helps). Farmland in a garden doesn't get trampled or dry out.
- Break a ripe plant to get 1-3 herbs and often seeds back. Only the owner can harvest, unless the garden is public.
- Right-click the sign to see what's growing.

## Apothecary
Place a **grindstone** (the mortar) and a **brewing stand or cauldron** near a sign that reads `[Apothecary]` (line 2 `public` lets anyone use it).
- **Grind:** right-click the grindstone with a herb to get *Ground <herb>*. Sneak to grind the whole stack.
- **Prepare:** right-click the sign. The book menu lists every remedy, with the ingredients you have in green. Click `[Prepare]` or `[×4]`. This fires `remedy_made`.
- **Draw seeds:** hold a herb and click `[Draw seeds]` to turn 1 herb and 1 bone meal into 2 seeds.
- `[Your health]` shows your ailments. `[Buy a Herbal]` sells *The Herbal*, a guide book. Use the Herbal on another player to diagnose them.

## Ailments
| Ailment | Cause | Cure |
|---|---|---|
| Bleeding | a heavy hit (≥6 damage) from a weapon or arrow | Bandage. It also stops on its own after about a minute |
| Broken leg | a bad fall: heavy slowness, no sprinting | Splint (mends in about 5 min). A Comfrey Poultice halves the remaining time. Unsplinted, it takes 30 min |
| Fever | rotten flesh, plain water bottles (unclean water), silverfish/endermite bites. It worsens in stages: hunger, then weakness and nausea, then damage | Fever Draught, or Willow Tincture to ease it one stage |
| Poison | spiders, witches, poisoned blades | Antidote. It also wards you against poison for 60s |

Ailments are saved, and they are cleared on death (configurable).

## Remedies
Bandage, Splint, Comfrey Poultice, Lavender Salve, Willow Tincture, Fever Draught, Antidote, Sleeping Draught (resets phantom insomnia), Clarity Tonic (cures hangovers from the taverns module), Mugwort Tea, Foxglove Tonic and Mandrake Elixir (both carry some risk). See `remedies:` in the config, or *The Herbal* in game.
- **Yourself:** potions are drunk. Other remedies are used with a right-click.
- **Physician play:** right-click another player while holding a remedy to treat them. A remedy that would do nothing is not used up.

## Poisoned blades
Nightshade Oil and Wolfsbane Oil: hold the oil in your main hand and a sword, axe, trident or mace in your off hand, then right-click. The blade is coated for 8 strikes, and each hit poisons the target. Wolfsbane also deals +4 damage to wolves. Drinking the oil is a bad idea.

## Commands (admin, `medievalrealms.admin`)
`/herbalism inflict <player> <bleeding|broken_leg|fever>`, `/herbalism cure [player]`, `/herbalism diagnose [player]`, `/herbalism reload`.
`/herbalism herbal` opens the guide for anyone. It's a convenience; the book is also sold at apothecaries.
Items for `/realm give`: `herb_<id>`, `ground_<id>`, `seed_<id>`, `remedy_<id>`, `herbal_book`.

## Stations
`herb_garden` (`[Herb Garden]`) and `herb_apothecary` (`[Apothecary]`). Plots are saved in `data/herbalism/gardens.yml`, ailments in `data/herbalism/ailments.yml`. Remaining ailment times are stored relative to now, so they pause while the server is offline.

## API calls to double-check at compile time
- `block.getBiome().getKey().getKey()` (Biome as Keyed; it may be deprecated in 26.x). It's wrapped in try/catch with a `toString()` fallback.
- `RegistryAccess.registryAccess().getRegistry(RegistryKey.MOB_EFFECT).get(NamespacedKey)`
- `Particle.DUST` with `Particle.DustOptions`, `Particle.HAPPY_VILLAGER`
- `PotionMeta.getBasePotionType()` / `PotionType.WATER`
- `PlayerInteractEvent.setUseItemInHand(Event.Result.DENY)`, `Player.setStatistic(Statistic.TIME_SINCE_REST, 0)`
- `EntityInteractEvent` for mob trampling, `BlockFertilizeEvent`, `BlockFadeEvent` on farmland
- `EntityType` names in `bonus-vs` are read with `EntityType.valueOf`.
