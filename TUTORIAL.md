# MedievalRealms: Player Tutorial

This guide covers the features included in MedievalRealms and how to get started with them. The plugin is for a **Paper 26.3 server**. It is not a Fabric or Forge mod. Some features can be turned off by the server owner in `plugins/MedievalRealms/config.yml`; commands and signs for a disabled feature will not work.

## Start here

### How this plugin works

MedievalRealms uses Minecraft signs, lecterns, books, custom items, and chat commands. Unless a guide says otherwise:

1. To found a place, put down a sign and write its exact bracketed header on line 1, such as `[Stable]` or `[Stall]`.
2. Right-click the sign to open its menu. Many menus are books; click their highlighted options and follow the prompts.
3. To make a named document, write a Book & Quill, choose **Sign**, and enter the exact title the feature asks for. Place signed books on lecterns when instructed.
4. Prices use the plugin's coins (copper, silver, gold) or the server's Vault economy if configured.

If a sign does not become a station, check its header spelling, the nearby block requirements in that feature's section, and whether the module is enabled.

### Useful commands

- `/realm balance` — check your balance. `/realm pay <player> <amount>` — pay a player.
- `/realm modules` — see which modules are loaded. `/realm` opens the realm menu.
- `/town`, `/kingdom`, `/war` — open town, kingdom, and war menus.
- `/fish`, `/ship`, `/caravan`, `/army`, `/workers`, `/contracts`, `/bards` — open feature menus or show feature commands.
- Most admin commands require the `medievalrealms.admin` permission. Do not use `/realm give` as a normal player; it is an admin tool for custom items.

## Bards: instruments and songs

### Play a song by yourself

1. Craft an instrument using its recipe in your recipe book, or ask an admin for one. Instruments are **Lute**, **Harp**, **Recorder**, **War Drum**, **Bagpipes**, **War Horn**, **Hurdy-Gurdy**, and **Shawm**.
2. Hold the instrument in your hand and **sneak + right-click** to open your songbook.
3. Choose a bundled tune. The built-in songs are *Greensleeves*, *Scarborough Fair*, *Tempus Adest Floridum*, *Veni Emmanuel*, *Drunken Sailor*, *Auld Lang Syne*, *Hymn of Joy*, *The Gilded Tankard*, and *March of the Banners*.
4. Keep the instrument in hand while it plays. Use the menu's stop option if you want to stop early. `/bards skill` shows your bard level.

### Play notes freely

Hold an instrument and **right-click** to toggle play mode. Press hotbar keys **1–9** or scroll to play notes without changing your selected slot. **Sneak** raises the notes by an octave. **Left-click** repeats the last note; **sneak + left-click** plays a chord. **Sneak + right-click** opens the songbook menu again. Free play gives small inspiration effects to nearby players and allied soldiers.

The **War Horn** also has a rally: while not in play mode, **sneak + left-click**. This buffs nearby allies and allied soldiers and calls your own soldiers to you. It has a cooldown.

### Play together on a stage

1. Build a stage sign with `[Stage]` on line 1, a name on line 2, and an optional audience radius on line 3 (default 8 blocks, maximum 16).
2. Have each performer stand within the stage area holding an instrument.
3. Right-click the stage sign and choose a song. Performers are assigned different song parts and start together after a short countdown.
4. A listener with empty hands can right-click a performer to leave a tip.

### Make a songbook or write a song

To make a shared **Songbook**, write and sign a book titled `Songbook`, with one or more songs in it, then put it on a lectern. The stage menu can play songs from nearby Songbook lecterns.

To create your own song, write a Book & Quill with this format, then sign it with a title beginning with `Song` (for example, `Song: The Miller's Ballad`). You can also rename the book on an anvil to start with `Song`. Keep the signed Song book in your inventory; it will appear in the instrument's songbook menu when you sneak + right-click.

```text
title: The Miller's Ballad
tempo: 120
[part Melody: lute]
E4 G4 A4:2 | G4 E4 D4:2 | C4+E4+G4:4 | R:2
[part Bass: drum]
C4:4 | G3:4 | C4:4
```

Notes use a letter `A`–`G`, optional sharp `#` or flat `b`, and an octave number. `:2` means two beats; without a length, a note lasts one beat. `R` is a rest, `+` joins notes into a chord, and `|` is only a visual separator. The plugin moves notes into the playable note-block range automatically. Keep each song in a book titled `Song...` to play it from your personal songbook.

## All features

### Horses, dogs, and breeding (`animals`)

Horses and dogs have breeds, inherited stats, pedigrees, and (for horses) stamina. Tame wild horses and wolves as usual; the plugin assigns breeds based on biome. Craft a **Breeder's Ledger** and right-click an animal to view its stats, pedigree, and rename options. Feed horses **Oats** or **Carrot Mash**; use **Dog Treats** or **Marrow Bones** for dogs.

To manage breeding, build a `[Stable]` sign with a name and `public` or `private` on line 3. It needs at least 12 fences/gates and two hay bales nearby. For dogs, build a `[Kennel]` sign with eight fences and a bone block, cauldron, barrel, or composter nearby. Right-click the station, register your nearby tamed animals, then use **Pair** to choose an adult male and female in the yard. Pairing costs one hay bale for horses or two bones for dogs. The station also manages stud fees and registered animals. A signed book titled `Stud Book` on a lectern shows breed and stud records.

### Pets and falconry (`pets`)

Find a wild companion and feed it its matching treat to tame it. Right-click your pet with an empty hand for its book: rename, sit/follow, send home, pack into a tradeable egg, or use its special abilities. Sneak + right-click to raise its mood; keep it fed so it will use its gift. A **Pet Whistle** opens your roster and calls pets back. Species gifts include a raven fetching items, a barn cat controlling pests while sitting, an owl spotting hostiles at night, and a truffle pig finding loot.

For falconry, wear a **Falconer's Glove** in your off hand and tame a bird with a **Falconer's Lure**. With an empty main hand, right-click to send it after the creature you are looking at; right-click again to call it home. Sneak + right-click toggles its **Falcon Hood**. Feed and train birds, and house them at a `[Mews]` sign (needs fence perches and a roof).

A `[Pet Shop]` sign is a player-run shop: its owner stocks an item held in hand and sets a price through the book menu; other players right-click to buy.

### Worker villagers (`workers`)

Run `/workers hire` to choose a job and hire a worker, or use a Worker Contract. Right-click the worker to choose its job, open its pack, equip a tool, pause/resume it, follow/send home, set orders, pay wages, or dismiss it.

Use the **Survey Wand** to assign its work area: right-click the worker to select it, left-click a block for corner one, then right-click a block for corner two. With the selected worker, right-click a chest/barrel to mark supplies, sneak + right-click a chest for output, and right-click a bed to assign a bed. Give workers food, the right tool, and any required seeds or materials. The jobs are Farmer, Miner, Lumberjack, Builder, Hauler, Fisher, and Herder. Builders can preview a blueprint before confirming; Haulers move items between linked chests. Workers need wages and food and can strike if unpaid.

Useful commands: `/workers list`, `/workers wand`, `/workers locate [name]`, and `/workers dismiss [name]`. Keep the worker's zone loaded and protected so it can work safely.

### Fishing (`fishing`)

Fish with any fishing rod. Species depend on the water's habitat, time, weather, moon, rod tier, and bait. `/fish here` reports conditions where you stand. Craft better rods and bait; use the right bait for the target species. Rare, epic, and legendary fish trigger a reeling minigame: release **sneak** to reel in, hold **sneak** to give line, and keep the tension in the green zone. Sell catches with `/fish sell hand` or `/fish sell all`, or at a Fishmonger. Use `/fish journal` and `/fish records` to track discoveries and records.

Other fishing activities: craft a **Fillet Knife** to fillet fish; craft a **Trophy Plaque** to mount a fish on a wall; find a Message in a Bottle and follow its Treasure Map; join server tournaments when an admin starts one. `/fish value` checks a catch's price.

### Medieval weapons (`weapons`) and blacksmithing (`forging`)

Weapons are crafted at a crafting table from the recipes shown in your recipe book. The set includes halberds, warhammers, flails, longswords, throwing axes, longbows, and arbalests, with iron, diamond, and netherite tiers. A weapon receives a quality roll when crafted. Use `/weapons list` and `/weapons inspect` to see item details. Longswords parry with sneak + right-click; throwing axes are thrown with right-click; bows and arbalests have enhanced projectile behavior.

For role-play forging, build a `[Forge]` sign near an anvil, heat source, water cauldron, and grindstone. Put a signed book titled `Pattern Book` on a lectern to pick a weapon, armor, or tool pattern. Heat the metal, strike when the marker enters the sweet spot, reheat as needed, quench in the cauldron, and finish at the grindstone. `/forging skill` shows smith skill.

### Ships and naval combat (`ships`)

Buy a ship deed, ammunition, or repairs from a Shipwright (or an admin-placed shipyard), then right-click the deed on open water while facing the direction you want to sail. Right-click the hull or a station to board; at the helm use **W/S** to set the sail and **A/D** to steer. Wind and your angle to it affect speed. Use `/realm dismount` to leave your seat. Right-click a gun station, aim with the mouse, and left-click to fire; shot and gunpowder are taken from your inventory or hold. Right-click the deck hatch for cargo. Anchor near a trading post and use `/ship trade` to trade from the hold.

Repair an anchored ship by right-clicking its hull with planks or a Repair Kit, or pay a Shipwright. At `/ship`, use `list`, `locate`, `info`, `trust`, `rename`, and `store` to manage ships. Pirates can appear at sea; sinking one can yield a Pirate Sea Chest.

### Caravans and trade (`caravans`)

Buy a wagon deed from a Cartwright and right-click the ground to place it. Right-click the front shafts to hitch a handcart or an animal-drawn wagon; right-click the rear to open cargo. Sneak + right-click to unhitch. `/caravan pack` turns an empty, unhitched wagon back into a deed.

At a trading post, left-click a good to buy and right-click to sell; shift-click buys a stack or sells all. Prices move as the post's stock changes, so buy where goods are plentiful and sell where they are wanted. With a wagon nearby, the trade menu uses its cargo. Record a route by driving between two posts with `/caravan route record <name>` and `/caravan route stop`; then hire a teamster with `/caravan hire <route>` and set orders with `/caravan orders`. Fund the wagon ledger so the teamster can buy goods and pay wages. `/caravan escort` sends nearby soldiers to guard a caravan.

### Soldiers and bandit camps (`soldiers`)

Buy a Barracks Charter with `/army charter`, then right-click a solid block to found barracks. Right-click the barracks to recruit soldiers. Get a Command Baton with `/army baton`. Right-click soldiers with it to select them, then right-click the ground to move them, an enemy to attack, or a sign post to assign a standing order. Sneak + right-click air selects nearby soldiers; press **F** (swap hands) for the Orders menu. There you can choose formations, stances, squads, patrols, and follow/hold/charge orders. Right-click a soldier empty-handed to view its info or equip it with armor, weapons, shields, or a banner.

Build `[Rally Point]`, `[Guard Post]`, or `[Patrol]` signs to give soldiers persistent positions and routes. A signed book titled `War Table` on a lectern manages squads and saves named arrangements. Soldiers have wages and morale. Bandit camps may appear in wilderness; kill the guards to unlock their chest.

### Siege engines (`siege`)

Buy an engine deed and ammunition at `/siege shop`, a Siege Engineer, or a player-built `[Siege Workshop]` (crafting table and anvil nearby). Right-click the top of flat open ground with the deed to place it. Right-click the operator seat to man it, aim with your mouse, then left-click to fire. Trebuchets must be wound with **S**; cannons require gunpowder; ballistae fire bolts; battering rams roll and swing into walls. Repair by right-clicking the engine body with planks, logs, iron, or an iron block. Use `/siege list`, `/siege info`, `/siege trust`, and `/siege pack` to manage your engines.

Block damage is off by default on this server. Siege shots may hit entities and engines, but only server settings and land protections permit them to break blocks.

### Towns, kingdoms, land, and nobility (`kingdoms`)

Found a town with a `[Town]` sign and its name, or `/town create <name>`. Founding claims your starting land. Open `/town` or right-click a town sign to manage members, roles, taxes, plots, claims, flags, bank, and spawn. Use `/town claim` to claim adjacent land if your town chest and role permit it. A Surveyor's Rod sets two corners for plots; use the Plots menu to name and manage one. `[For Rent]` and `[For Sale]` signs in plots let you offer them to other players.

As a town lord, found a kingdom with `/kingdom create <name>` or a signed book titled `Royal Charter` on a lectern in town. Invite other towns with `/kingdom invite <town>`; their lord accepts from `/town` or `/kingdom accept`. Kingdom members can manage ranks, treasury, diplomacy, taxes, fiefs, titles, laws, and writs through the charter book. A town joins a kingdom as a whole; its lord is part of the kingdom.

Players without a town can pitch a temporary `[Camp]` near a campfire in the wilderness. `/town map`, `/town borders`, `/town info`, `/town spawn`, and `/kingdom info` are useful navigation and status commands.

### Wars (`wars`)

Only a kingdom ruler/court member with war rights or a free-town lord can declare war. Use `/war` → **Declare war**, `/war declare <kingdom or town>`, the kingdom charter, or a signed book titled `Declaration of War` on a lectern in your land. Wars have a preparation period followed by an active phase. Allies can choose whether to join. During an active war, earn points by defeating enemy players or soldiers, landing qualifying siege hits, and capturing land with a War Banner. Buy a banner with `/war banner`; right-click it on an enemy claim during the active phase and stay near it until capture completes. The war room shows status, score, truce, surrender, peace, and chronicle. `/war hud` toggles the war boss bar.

### Castles and defenses (`castles`)

Found a castle with a `[Castle]` sign, name, optional radius, and optional `kingdom` pledge, or use a signed book titled `Castle Charter` on a lectern. Founding costs coins. The castle book manages operators, alarm, gates, repairs, and defense status.

Build gates from supported blocks and put a `[Gate]`, `[Portcullis]`, `[Drawbridge]`, or `[Secret Door]` sign on the wall beside them; right-click the sign to toggle the gate. Sneak + right-click opens gate controls. Other signs add `[Alarm Bell]`, `[Brazier]`, `[Murder Hole]`, and `[Arrow Slit]` defenses. Gate switches must be linked through the gate book; redstone alone does not operate gates. Castle ownership and kingdom roles determine who can use or manage defenses.

### Contracts and renown (`contracts`)

Right-click a Notice Board to browse contracts and click one to accept. Progress updates as you play: fishing, trading, sailing, recruiting, building, clearing camps, and fighting can all count. `/contracts` shows active jobs; delivery contracts are turned in from the board menu. Complete jobs for coins and renown; renown advances your title from Peasant through Lord. A player can also put `[Notice Board]` on a sign and post a paid notice for other players. `/contracts renown`, `/contracts ranks`, and `/contracts top` show standing and leaderboard.

### Law, crimes, and bounty hunting (`law`)

Law applies in kingdom claims and around a `[Watchhouse]` built with a nearby bell and light source. Witnesses must see a crime for it to be recorded. Crimes can create infamy, fines, and bounties. A signed book titled `Book of Laws` on a lectern lets authorized lawkeepers set crimes, fines, pardon wanted players, or banish them. A `[Bounty Board]` lists wanted players and accepts escrowed bounty offers.

To capture a wanted player, use **Shackles** on them when their health is low enough, then bring them to a `[Gaol]` or `[Stocks]` sign. Bounty hunters can claim the posted reward; prisoners can serve their sentence or pay bail. Do not shackle players outside your server's role-play rules.

### Heraldry and picture banners (`heraldry`)

Hold a banner and run `/heraldry set` to register your coat of arms. `/heraldry get` gives a copy; `/heraldry shield` applies it to the shield in your hand. The coat of arms can appear on ships, wagons, soldiers, and siege equipment.

To make a picture banner, upload a direct image URL with `/heraldry upload <url> <name>`. Images must be PNG/JPG/GIF and within the configured size limit. If player uploads require approval, an admin must approve the design before the banner is delivered. `/heraldry designs` opens your gallery; click a design to get a copy or right-click it to make it your arms. Picture banners need the server's heraldry data pack and client resource pack; if textures are missing, ask an admin to check `/heraldry pack` and the server resource-pack URL.

### Carrier pigeons (`pigeons`)

Build one `[Roost]` sign near a hay bale and at least two fences. To send a letter, write and sign a book titled `Letter` (or `Letter: Subject`), then right-click your roost and choose a recipient. You can include up to five stacks in the parcel chest menu; postage is shown before sending. The recipient checks their roost inbox and selects **Take letter** or **Collect parcel**. A kingdom recipient sends to its members. An already-built roost can be used to deliver a letter by hand for free by right-clicking another player's roost with the letter.

### Taverns, brewing, and rooms (`taverns`)

Build feature signs as needed: `[Brewery]` by a cauldron over fire and nearby barrels; `[Cellar]` by aging barrels; `[Still]` by a brewing stand; `[Tavern]` with a bar, seats, and barrel; `[Bar]` for buying drinks; `[Room]` on a rentable bedroom door; `[Dice Table]` for wagers; and `[Rumours]` for local hints. Brew by adding ingredients to the cauldron, boiling, and bottling. Age bottles in a cellar to improve quality; distil spirits at a still. Drinks grant effects, but overindulgence causes drunkenness and hangovers. Rent rooms from their signs.

### Herbalism and medicine (`herbalism`)

Gather herbs by breaking vegetation; which herbs appear depends on biome and sometimes season. For a garden, till at least four farmland blocks and place `[Herb Garden]`; plant herb seeds by right-clicking the farmland. Build an apothecary with a grindstone and brewing stand or cauldron nearby, then place `[Apothecary]`. Grind herbs on the grindstone and use the sign's book menu to prepare remedies. Use remedies on yourself or right-click another player to treat them. Remedies address bleeding, broken legs, fever, poison, and other effects. Nightshade or Wolfsbane Oil can coat a blade for a limited number of poisoned strikes.

### Seasons and festivals (`seasons`)

Use `/seasons info` and `/seasons festivals` or an **Almanac** to check the current season and events. Seasons affect crop growth, weather, and winter cold. Build `[Festival Grounds]` and, optionally, `[Archery Butts]`; on festival days an organizer uses the grounds book to run harvest, maypole, pies-and-ale, archery, or strength contests. Entry fees contribute to prizes.

### Jousting (`jousting`)

Build a straight fence tilt at least 12 blocks long, leave clear riding lanes on both sides, and put a `[Lists]` sign nearby. Right-click it to proclaim a joust or melee tournament, set its fee/prize, and let riders enter. The host starts once at least two entrants have joined. Jousting riders need a horse and lance and must line up in their own start zones; charge on cue and aim at the opponent's helmet, shield, or body. `[Wager]` signs near the lists allow spectators to bet until the first charge.

### Player market stalls (`markets`)

Place a chest or barrel with a roof above it, then put `[Stall]` on a sign within two blocks. Stock the container and right-click the sign to set prices. Buyers right-click to browse and buy; proceeds go to the stall owner. A `[Market]` sign founds a market square. A lectern with a signed book titled `Market Ledger` lists stalls and compares prices. Kingdom sales taxes can apply to stalls on claimed land.

### Dungeons and ruins (`dungeons`)

Dungeons generate in newly explored land. Explore, listen for tavern rumours, or use a **Weathered Dungeon Map** from loot/fishing. Right-click a blank map to bind it to a nearby dungeon; right-click again to see direction and distance. Explore carefully: traps, puzzles, waves of guardians, spawners, and a boss protect each site. A dungeon counts as cleared only after its boss is killed and all spawners are broken; then its reliquary chests unlock. The admin command `/dungeon` manages generated sites.

## Admin quick reference

Admins can grant custom items with `/realm give <player> <item_id> [amount]`. Examples include `bards_lute`, `survey_wand`, `command_baton`, `ship_deed_sloop`, `wagon_deed_handcart`, `siege_deed_trebuchet`, `dungeon_map`, and `notice_board`. Each feature's built-in guide in `docs/` lists its exact item IDs and admin commands.

Most feature settings are in `plugins/MedievalRealms/modules/<feature>.yml`. Resource-pack features such as picture banners need extra server setup. Admin-only commands should be run by a trusted operator; do not give admin permissions to regular players just to let them use ordinary gameplay features.

## Song quick checklist

If you are holding an instrument and cannot find a song: **sneak + right-click** to open the songbook menu. For note-by-note playing: **right-click** once to enter play mode, then press hotbar keys **1–9**. For a group performance: stand on a `[Stage]` sign with the instrument in hand, then have someone choose the song from the stage menu.
