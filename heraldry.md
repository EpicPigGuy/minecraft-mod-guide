# Heraldry: coats of arms, picture banners and the server resource pack

Module id `heraldry` · package `com.medievalrealms.heraldry` · config `plugins/MedievalRealms/modules/heraldry.yml`

The module does three jobs:

1. **Coats of arms.** Each player can register a banner as their arms. Ships, caravans, soldiers and siege engines read it through `HeraldryService`.
2. **Picture banners.** A player uploads an image and gets a banner that shows it.
3. **Server resource pack.** The module builds and hosts the pack that picture banners need. Other modules can add textures to it through `ResourcePackService`.

---

## First-time setup (admins, please read)

Picture banners rely on two separate packs, and each one has a step you must do once.

### 1. Restart once for the banner-pattern data pack

Banner patterns live in a Minecraft registry, and that registry is only loaded when the server starts. On first enable the plugin writes this data pack:

```
<world-container>/<level-name>/datapacks/medievalrealms_heraldry/
  pack.mcmeta
  data/medievalrealms/banner_pattern/slot_0.json ... slot_255.json
```

Each slot file looks like this:

```json
{ "asset_id": "medievalrealms:slot_0", "translation_key": "block.medievalrealms.banner.slot_0" }
```

The console then shows a boxed warning that the slots are not registered yet. **Restart the server once.** `/reload` and `/minecraft:reload` cannot add registry entries, so they won't do. Uploads stay disabled until the restart.

After the restart:
- `/datapack list` should show `file/medievalrealms_heraldry` as enabled. The game enables new world data packs automatically on startup.
- `/heraldry pack` should say `Pattern slots registered: 256/256`.

If you raise `patterns.pool-size` later, restart again. The new slots appear after that restart, and the old slots keep working in the meantime.

> **Never lower `pool-size` or delete the data pack while banners using it exist.** Items and banner blocks that reference a missing pattern can fail to load. Slot files are only ever added, never removed. If you uninstall the plugin, leave the data pack in place.

If your server keeps worlds somewhere unusual, set `patterns.datapack.folder` to the absolute path of the folder that holds data packs.

### 2. Open a port for the resource pack

Players' clients download the pack from a small web server built into the plugin:

- `resource-pack.port` (default **8175**, TCP) must be reachable from the internet. Open it in your firewall or hosting panel. Many shared hosts let you add an extra port.
- Set `resource-pack.public-host` to the address players connect with, for example `play.example.com`. If you leave it empty, the plugin uses `server-ip` from server.properties, which is usually empty too. In that case no URL can be built and the console says so.
- If you port-forward a different external port, set `public-port`.
- The URL looks like `http://<public-host>:<port>/pack/<sha1>.zip`. Check it with `/heraldry pack`.

**Can't open a port?** Upload `plugins/MedievalRealms/heraldry/pack.zip` to any web host or CDN and set `resource-pack.url-override` to its direct download URL. The built-in server will not start. You must re-upload `pack.zip` after every rebuild (each approved or deleted design triggers one). If you don't, clients reject the pack because the SHA-1 no longer matches.

Without the pack, custom banner layers render as missing (purple and black) textures. Consider setting `resource-pack.required: true`.

---

## Player guide

### Coat of arms
| Command | What it does |
|---|---|
| `/heraldry set` | Registers the banner in your main hand as your arms. The full item is stored, including custom picture layers. |
| `/heraldry clear` | Removes your arms. |
| `/heraldry get` | Gives you a copy of your arms banner (`arms.get-cost`). |
| `/heraldry shield` | Paints your arms onto the shield in your hand (`arms.shield-cost`). |

Your arms appear on your ship sails, wagon covers and soldiers' shields when those modules are enabled.

### Picture banners
1. Put the image online somewhere you can link to directly. PNG, JPG and GIF are accepted, up to 2 MB by default.
2. Run `/heraldry upload https://example.com/lion.png Golden Lion`.
3. The herald converts the image. You are charged `uploads.cost` once the conversion succeeds.
4. If approval is required (the default), the design waits for an admin. Once it is approved you receive the banner, even if you were offline at the time.
5. `/heraldry designs` opens your gallery:
   - Left-click a design to get another copy (`designs.copy-cost`).
   - Right-click a design to make it your coat of arms.
6. `/heraldry preview <id>` shows the converted design in chat as coloured blocks.

Tips for good results:
- Banners only have 16 dye colours and 20×40 pixels. Bold logos and pixel art look far better than photos.
- Tall images (1:2) fit the cloth best. Other shapes are cropped by default (`conversion.fit-mode`).
- Transparent areas take the banner's base colour, which is the most common colour in the design.

---

## Admin guide

| Command | Description |
|---|---|
| `/heraldry pending` | Lists queued uploads with clickable [preview] [approve] [deny] buttons. |
| `/heraldry approve <id>` | Allocates slots, writes textures, rebuilds and re-sends the pack, and gives the owner the banner. |
| `/heraldry deny <id> [reason]` | Rejects an upload. Money is refunded if `refund-on-deny` is on; offline owners get it on their next join. |
| `/heraldry delete <id>` | Deletes a design and frees its slots. **Warning:** existing banners of that design turn blank and will later show whichever design reuses those slots. Freed slots are reused last, oldest first, which delays this as long as possible. |
| `/heraldry import <file> [name]` | Converts an image you placed in `plugins/MedievalRealms/heraldry/uploads/`. Imports are approved immediately. Tab-completion lists the files. |
| `/heraldry give <player> <id> [amount]` | Gives copies of any approved design. |
| `/heraldry list` | Lists all designs and slot usage. |
| `/heraldry pack` | Shows pack status: URL, SHA-1, size and registered slots. |
| `/heraldry pack rebuild` | Rescans `item_textures/`, regenerates every slot texture and rebuilds the pack. Use it after changing the texture geometry or adding item PNGs. |
| `/heraldry pack resend` | Pushes the pack to everyone online again. |

Admins (`medievalrealms.admin`) are notified when an upload arrives and when they join while uploads are pending. By default their own uploads skip the queue (`admins-skip-approval`).

**Reviewing uploads.** Approval matters because approved art is visible to every player. Each upload is stored as `plugins/MedievalRealms/heraldry/designs/<id>_original.<ext>` (the untouched image) and `<id>_preview.png` (the converted result, 8× zoom). `/heraldry preview <id>` also shows the source link.

### How conversion works
1. The image is decoded with ImageIO. Only PNG, JPEG and GIF are accepted, and images larger than `max-dimension` are refused before decoding.
2. It is cropped or fitted to the cloth aspect ratio and downscaled with area averaging to 20×40 pixels (× `resolution-scale`).
3. Each pixel is matched to the nearest of the 16 dye colours in CIELAB space using CIEDE2000, with optional Floyd–Steinberg dithering. Pixels below `alpha-threshold` count as transparent.
4. The most common colour becomes the banner's base colour, and transparent pixels take that colour too.
5. Colours rarer than `min-layer-pixels`, and any colours beyond `max-layers`, are merged into their nearest kept colour, rarest first.
6. Every remaining colour becomes one layer. A layer is a mask texture: opaque white where that colour appears, transparent elsewhere. The game tints the mask with the dye colour. Each layer uses one pattern slot.

### Download safety
- Only `http` and `https` links are accepted, and links containing a user name or password are refused.
- The host is resolved, and the upload is refused if any of its addresses is loopback, site-local, link-local, multicast, wildcard, IPv6 ULA, CGNAT or reserved.
- Redirects are followed manually, up to `max-redirects`, and each hop is checked again.
- Downloads have connect and read timeouts and a hard byte cap enforced while streaming.
- Players also face a per-player cooldown, an in-flight lock, and limits on total and pending designs.

### Files written
```
plugins/MedievalRealms/heraldry/
  uploads/            admin drop folder for /heraldry import
  designs/            <id>_original.*, <id>_preview.png
  item_textures/      <item_id>.png (+ optional <item_id>.png.mcmeta, <item_id>.json)
  pack/               every resource pack file (mirror of the in-memory pack)
  pack.zip            the last built pack (upload this if you use url-override)
plugins/MedievalRealms/data/heraldry/
  arms.yml            uuid -> Base64 banner item
  designs.yml         designs, freed-slot order, pending refunds, next id
  pack.yml            list of generated item assets (cleanup bookkeeping)
```

Resource pack contents for picture banners:
```
assets/medievalrealms/textures/entity/banner/slot_<n>.png   64x64; cloth front at (1,1) 20x40, back at (22,1)
assets/medievalrealms/textures/entity/shield/slot_<n>.png   64x64; plate front at (1,1) 12x22
assets/medievalrealms/lang/en_us.json                       block.medievalrealms.banner.slot_<n>.<dye> = "Golden Lion (Red)"
```
Unused slots get a fully transparent texture. If the art appears shifted in game, adjust `patterns.textures.*` and run `/heraldry pack rebuild`. All UV numbers come from config.

### Custom item textures
For each `plugins/MedievalRealms/heraldry/item_textures/<item_id>.png` the pack gets:
```
assets/medievalrealms/textures/item/<item_id>.png
assets/medievalrealms/models/item/<item_id>.json   {"parent":"minecraft:item/generated","textures":{"layer0":"medievalrealms:item/<item_id>"}}
assets/medievalrealms/items/<item_id>.json         {"model":{"type":"minecraft:model","model":"medievalrealms:item/<item_id>"}}
```
- `<item_id>` is the custom item id shown by `/realm give` tab-completion, in lowercase.
- An optional `<item_id>.png.mcmeta` adds animation.
- An optional `<item_id>.json` next to the PNG replaces the generated model, for example to use a handheld parent.

These textures only take effect when `resource-pack.custom-item-models: true` is set in the main `config.yml`, because core then gives custom items the item model `medievalrealms:<id>`. With `fallback-item-models: true`, custom items that have no PNG get an item definition pointing at their vanilla model, so they don't show as missing-texture cubes. Run `/heraldry pack rebuild` after adding PNGs.

### For other modules (developers)
```java
Services.get(HeraldryService.class).ifPresent(h -> {
    ItemStack banner = h.bannerOf(uuid);   // null if no arms
    ItemStack shield = h.shieldOf(uuid);   // plain shield if no arms
    h.applyToShield(existingShield, uuid);
});
Services.get(ResourcePackService.class).ifPresent(rp -> {
    rp.putAsset("assets/medievalrealms/textures/item/pike.png", pngBytes); // lowercase a-z0-9_./- only
    rp.rebuildAndResend();   // debounced (1 s); safe to call often and from any thread
});
```
- `putAsset` stores files on disk, so they survive restarts.
- `pack.mcmeta` is always generated and cannot be overridden.
- The heraldry module owns `assets/medievalrealms/lang/en_us.json`. Use another namespace for your own lang files.

---

## Pack format notes (please verify on your exact version)

Both `pack.mcmeta` files are written with every compatibility field set to the same range:

```json
{ "pack": { "description": "...", "pack_format": 48,
            "supported_formats": { "min_inclusive": 48, "max_inclusive": 999 },
            "min_format": 48, "max_format": 999 } }
```

`pack_format` is read by old games, `supported_formats` by 1.20.2 to 1.21.8, and `min_format`/`max_format` by 1.21.9+ and 26.x. Defaults:
- Data pack: 48 to 999 (1.21+, which uses the singular `banner_pattern` folder).
- Resource pack: 46 to 999 (1.21.4+, which added the `items/` folder).

All of these numbers are configurable. To verify:
- `/datapack list` should show the data pack as enabled. If it is listed as incompatible, adjust `patterns.datapack.*`.
- The client's resource pack screen should not warn "made for a newer/older version".

---

## API calls to double-check at compile time

- `RegistryAccess.registryAccess().getRegistry(RegistryKey.BANNER_PATTERN)` returning `Registry<PatternType>`, and `Registry#get(NamespacedKey)` returning a nullable value (`PatternDatapack`).
- `new org.bukkit.block.banner.Pattern(DyeColor, PatternType)` and `BannerMeta#setPatterns(List<Pattern>)` / `getPatterns()`.
- `org.bukkit.inventory.meta.ShieldMeta`: assumed to extend `BannerMeta` (for `setPatterns`) and to have `setBaseColor(DyeColor)`. The fallback path uses `BlockStateMeta` + `org.bukkit.block.Banner#setBaseColor/setPatterns` (`HeraldryModule#applyToShield`).
- Adventure resource packs (`PackService#send`):
  `ResourcePackInfo.resourcePackInfo(UUID, URI, String sha1Hex)`,
  `ResourcePackRequest.resourcePackRequest().packs(info).required(b).prompt(Component|null).replace(false).build()`,
  `player.sendResourcePacks(request)`.
  Fallback if needed: Bukkit `player.setResourcePack(UUID, String url, byte[] sha1, String prompt, boolean force)`.
- `PlayerResourcePackStatusEvent.Status.FAILED_DOWNLOAD / DECLINED`.
- `Bukkit.getWorldContainer()` + `Bukkit.getWorlds().get(0).getName()` to locate `<level>/datapacks` (Paper 26.x changed the dimension folder layout, but data packs should still sit in `<level>/datapacks`).
- `Material#getKey()`, `Material#isBlock()`, `Material.matchMaterial(String)`.
- `com.sun.net.httpserver.HttpServer` (module `jdk.httpserver`). It is present in standard JDK runtimes but missing from some jlink-trimmed images.

Things to verify in game:
- Texture UVs: cloth front at (1,1) 20×40, shield front at (1,1) 12×22. These come from vanilla's box-UV layout; the brief suggested (2,2) for the shield. Both are configurable.
- Pattern textures are tinted white masks, as in vanilla.
- Tooltip lang keys use the format `<translation_key>.<dye_name>`.
- `resolution-scale > 1`, which relies on the HD-texture trick in the banner pattern atlas.
