# Travel: town spawns, waystones, signposts and web maps

Module id `travel` (`modules.travel` in config.yml). Settings: `plugins/MedievalRealms/modules/travel.yml`.
Money is in copper. Admins (`medievalrealms.admin`) skip warmups, cooldowns, fares and war rules.

## Every journey
- When you set out you must **stand still** through the warmup (5s by default). Moving a block, taking damage,
  getting combat-tagged or logging out cancels the journey. Nothing is paid until you arrive.
- **War rules:** you can't travel while combat-tagged (wars module), never into a town held by your war enemies,
  and by default visitors can't travel into a town whose side is fighting an active war (its own folk can).
  `journey.siege-blocks`: `everyone`, `visitors` (default), `enemies` or `none`.

## Town spawns
- `/tspawn` takes you to your own town's spawn; `/tspawn <town>` to another town's. Visiting needs that town's
  **teleport** flag for your relation (visitor, trusted, kingdom, ally). Lords set it in `/town` → flags.
- `/tsetspawn` moves your town's spawn to where you stand. Needs the **set_spawn** role flag (lords always) and you
  must stand inside your town's claims on solid ground.
- Fares: own town `cost-own` (free by default), other towns `cost-visit` (200), paid into the visited town's chest.
  Cooldown 60s.
- **Without commands:** write `[Signpost]` on a sign. Right-click it for a book listing every town you may travel
  to, with fares. Write a town name on line 2 to make it point to that one town only. Sneak + right-click a signpost
  inside your own town to set the town spawn where you stand.
- Where the spawn lives: the town API has no spawn accessor, so travel stores its own spawn on the town as the extra
  value `travel-spawn` (saved with the town, removed with it). A town that never used `/tsetspawn` uses the spawn the
  kingdoms module keeps (charter centre or `/town setspawn`), read from `data/kingdoms/towns.yml`.
  Note: kingdoms' own `/town spawn` and the town menu's spawn button still use the kingdoms spawn; once a town uses
  `/tsetspawn` the two can differ. Servers that want one system can tell players to use `/tspawn`.

## Waystones
1. Place a **lodestone**. Put a sign on top of it, on its side, or up to 3 blocks above it.
2. Write `[Waystone]` on line 1, the **name** on line 2 (2-24 letters, unique), and the access on line 3:
   `public` (anyone who has found it), `town` (townsfolk) or `private` (only you). Empty = `public`.
3. It costs `build-cost` (500 copper). Limits: 3 per player, 5 per town.
- Inside your town's claims the waystone belongs to the **town** (needs the set_spawn role flag); you can't raise
  one in another town's land. In the wilds it is yours.
- **Discovering:** walk within 6 blocks of a waystone (or use it). You can only travel to waystones you've found.
- **Travelling:** right-click a waystone sign. The book lists your discovered waystones you may use; hover for the
  distance and fare, click to travel. You arrive next to the destination lodestone.
- **Fares:** `cost-mode` coins (20 + 0.25 per block, max 2000), xp (1 level + 1 per 500 blocks, max 10) or both.
  Other worlds only with `allow-cross-world` (flat fare). `free-own` makes trips to your own/your town's free.
- **Managing:** the owner (or the town's lord and members with the flag) see `[Rename]` and `[Access]` in the book.
- **Protection:** only the owner/town managers (or admins) can break the sign or the lodestone; breaking either
  removes the waystone. Explosions and pistons can't move them. A floating name (TextDisplay) and enchanting
  particles mark each waystone.

## Web maps (BlueMap, Dynmap, squaremap)
Install any of them; nothing else is needed (the hooks use reflection, no extra jars). Layers:
**Towns** (claim outlines coloured by the kingdom ruler's banner base colour, or the free town lord's; red outline
when at war; a pin at the town spawn), **Kingdoms** (label at the centre of the kingdom's land), **Camps**,
**Waystones** (private ones hidden) and **Wars** (towns fighting an active war, with their enemies).
- Redrawn every `maps.refresh-minutes` (5) and within `change-check-seconds` (30) of a change to towns, claim counts,
  kingdoms, wars, waystones or camps. `/travel maps` redraws now (admin).
- Claims are read from `data/kingdoms/towns.yml`; with `flush-kingdoms-before-read: true` the kingdoms module is
  saved first so new claims show. Every listed chunk is re-checked against the live town service.
- BlueMap forgets API markers when it reloads; travel redraws from BlueMap's enable listener. squaremap has no text
  labels, so names are tooltips and points are small circles.
- If a map plugin's API changed, travel logs one warning and keeps trying quietly.

## Commands & permissions
| Command | Who | What |
|---|---|---|
| `/tspawn [town]` (`/townspawn`) | everyone | travel to a town spawn |
| `/tsetspawn` | lord / set_spawn flag | set your town's spawn |
| `/travel maps` | `medievalrealms.admin` | redraw web maps |
| `/travel waystones` | `medievalrealms.admin` | list all waystones |

## Data
- Waystones are core sign stations (`travel_waystone`, data: name, access, town, lode); signposts `travel_signpost`.
- Discoveries: `data/travel/discovered.yml`. Town spawns: the town's `travel-spawn` extra (kingdoms save file).

## Admin notes / API to double-check at compile time
- Paper: `World#spawn(Location, Class, Consumer)`, `TextDisplay#text/setBillboard/setShadowed/setBackgroundColor`,
  `Color.fromARGB(int,int,int,int)`, `Player#teleport(Location, TeleportCause)`, `Particle.PORTAL/REVERSE_PORTAL/ENCHANT`,
  `Sound.BLOCK_BEACON_AMBIENT`, `BLOCK_AMETHYST_BLOCK_CHIME`, `BLOCK_RESPAWN_ANCHOR_CHARGE`.
- Reflection signatures (checked at runtime only):
  - BlueMap 2.x: `BlueMapAPI.getInstance()`, `onEnable(Consumer)`, `unregisterListener(Consumer)`, `getWorld(Object)`,
    `BlueMapWorld.getMaps()`, `BlueMapMap.getMarkerSets()`, `new MarkerSet(String, boolean, boolean)`, `getMarkers()`,
    `new ShapeMarker(String, Shape, float)` + `setLineColor/setFillColor(Color)`, `setLineWidth(int)`, `setDetail(String)`,
    `setDepthTestEnabled(boolean)`, `POIMarker.builder().label().position(double,double,double).build()`,
    `new Shape(Vector2d...)` (`com.flowpowered.math.vector.Vector2d`) or `Shape.createRect(double x4)`,
    `new Color(int, int, int, float)`.
  - Dynmap: `DynmapAPI#getMarkerAPI()`, `MarkerAPI#getMarkerSet/createMarkerSet(String,String,Set,boolean)/getMarkerIcon`,
    `MarkerSet#createAreaMarker(String,String,boolean,String,double[],double[],boolean)`,
    `createMarker(String,String,boolean,String,double,double,double,MarkerIcon,boolean)`, `getAreaMarkers/getMarkers`,
    `setMarkerSetLabel`, `setLayerPriority`, `deleteMarkerSet`, `AreaMarker#setLineStyle(int,double,int)/setFillStyle(double,int)`,
    `setDescription`, `deleteMarker`. Icons used: portal, house, king, redflag (fallback default).
  - squaremap: `SquaremapProvider.get()`, `BukkitAdapter.worldIdentifier(World)`, `getWorldIfEnabled`, `layerRegistry()`
    `register/unregister/hasEntry(Key)`, `SimpleLayerProvider.builder(String)...build()`, `addMarker/clearMarkers`,
    `Key.of`, `Point.of(double,double)`, `Marker.polygon(List)/rectangle/circle`, `MarkerOptions.builder()...`,
    `Marker#markerOptions(MarkerOptions)`.
