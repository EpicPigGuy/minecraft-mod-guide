# Bards (`bards`)

Instruments, songs, ensembles, inspiration buffs, war-horn rallies and tips. Package `com.medievalrealms.bards`,
config `modules/bards.yml`, data in `data/bards/` (`bards.yml` skills, `songbooks.yml` lectern songs).

## Player guide

### Instruments
Craft them (recipes in your recipe book): **Lute** (regeneration), **Harp** (regeneration + absorption),
**Recorder** (speed), **War Drum** (speed; marching speed for soldiers), **Bagpipes** (strength, with a drone),
**War Horn** (strength + rally), **Hurdy-Gurdy** (haste), **Shawm** (resistance). Each plays a note block sound.

### Free play
Hold an instrument:
- **Right-click** toggles play mode. In play mode, **keys 1-9 (or scrolling)** play the notes of your scale. Your
  hotbar selection doesn't change. **Sneak** plays one octave higher. **Left-click** repeats the last note. **Sneak + left-click** plays a chord.
- **Sneak + right-click** opens your songbook: choose a scale (major, minor, dorian, pentatonic), play a bundled
  tune or a song from your own Song books, join an ensemble that is about to start, or stop playing.
- **War Horn:** outside play mode, **sneak + left-click** sounds the rally. Nearby allies and allied soldiers get speed, strength and
  resistance. Your own soldiers run to you. 90 s cooldown.

### Songs
Bundled tunes: Greensleeves, Scarborough Fair, Tempus Adest Floridum (the Good King Wenceslas tune), Veni Emmanuel,
Drunken Sailor, Auld Lang Syne, Hymn of Joy (Beethoven), plus two originals, The Gilded Tankard (a jig) and March of
the Banners (a drum march). Most of them have two or three parts for ensembles.

**Write your own** in a Book & Quill. Rename it "Song..." on an anvil, or sign it with a title starting with "Song"
(e.g. "Song: The Miller's Ballad"):
```
title: The Miller's Ballad
tempo: 120
[part Melody: lute]
E4 G4 A4:2 | G4 E4 D4:2 | C4+E4+G4:4 | R:2
[part Bass: drum]
C4:4 | G3:4 | C4:4
```
Each note is a letter, then an optional `#` or `b`, then the octave. Add `:beats` for the length (the default is 1 beat). `R` is a rest. Join chord notes with `+`.
`|` is ignored. Songs are transposed into the note-block range (F#3 to F#5) automatically. Notes outside that range are folded back in by octave.

### Stages, songbooks, ensembles and tips
- **`[Stage]` sign:** line 2 is the name, line 3 the radius (default 8, max 16). Right-click it to pick a song. **Every
  player on the stage holding an instrument joins.** Each player gets a part in turn, and the song starts after a 3 s countdown, so all
  parts stay in sync. The menu also lists songs from Songbook lecterns near the stage and the Song books you carry.
- **"Songbook" lectern:** sign a written book titled `Songbook` with songs in it (one or more, each starting with
  `title:`) and place it on a lectern. Anyone can play from it. The owner can copy in a held Song book.
- **Tips:** while a bard performs on a stage, a listener with empty hands (no instrument) right-clicks the bard and picks a tip amount.
  The stage sign menu shows the total tips earned there.

### Inspiration and skill
While you play (a song, or free play within the last 4 s), players within 12 blocks (+0.5 per level) get your
instrument's effects every 3 s. Allied soldiers (UnitService units that `Factions.areAllies` with you) get its morale
effects. From bard level 6 the effects are one level stronger. Free play gives only the first effect.
Bard XP comes from finished songs (more for longer songs, listeners and ensembles) and a little from free play. Higher levels mean fewer
sour notes, more radius and stronger buffs. `/bards skill` shows your level. Every finished song fires `song_played` (key: song id).

## Admin
- `/bards give <player> <instrument>`, `/bards songs`, `/bards setxp <player> <xp>`, `/bards reload` (all need `medievalrealms.admin`).
  `/realm give` works with `bards_<instrument>`.
- Song files are copied to `plugins/MedievalRealms/bards/songs/`. Add any `*.txt` there and run `/bards reload`.
- Instruments, sounds (any sound key), effects, recipes, radii, XP and tip amounts are all in `bards.yml`.

## API to double-check at compile time
- `World#playSound(Location, String, SoundCategory, float, float)` (string sound keys).
- `RegistryAccess.registryAccess().getRegistry(RegistryKey.MOB_EFFECT).get(NamespacedKey)`.
- `PlayerItemHeldEvent#setCancelled` to keep the instrument in hand. The client may briefly show the other slot.
- `PlayerInteractEvent#setUseItemInHand/setUseInteractedBlock(Event.Result.DENY)` (stops goat horn / bowl use).
- `BookMeta#title()` (Paper Component), `ItemMeta#displayName()`, `FileConfiguration#getLongList`.
- `Particle.NOTE` with count 0 and offsetX = colour.
- I'm not sure a LEFT_CLICK_AIR `PlayerInteractEvent` fires for every arm swing. If it doesn't, "repeat note" and the rally may need
  `PlayerAnimationEvent`.
