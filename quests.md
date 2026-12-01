# Achievements, Quests, Bounties & Titles (`quests` module)

Config and all content: `plugins/MedievalRealms/modules/quests.yml` (achievements, titles, story chapters, bounty
pool - admins can edit everything). Player data: `data/quests/players.yml`.

## Players

- **Quest Journal** - every player gets one on first join (lost it? `/quests journal`). Right-click it (or `/quests`)
  to read your current story chapter, its objectives with progress, the reward and a chronicle of past chapters, with
  buttons for Bounties, Achievements and Titles.
- **The Rise of a Realm** - 14 chapters: A Commoner Arrives, Coin in the Purse, A Place to Belong, The Smith's Fire,
  Arm Yourself, The First Joust, Into the Depths, Earn Your Spurs, A Keep of Stone, Raise the Banners, Launch a Ship,
  Master of Coin, Trial by Siege, The Crown. Objectives count automatically; some chapters need any one objective.
  Chapters whose module is disabled are skipped.
- **Achievements** - 54 deeds. They pop up as advancement toasts in a "MedievalRealms" tab of the vanilla advancement
  screen (L). `/achievements` opens a chest menu with progress bars and rewards. Secret ones show as ???.
- **Bounties** - 3 daily and 2 weekly bounties, the same for everyone. Gather and slay bounties pay the moment you
  finish; deliver bounties are handed in at a **Quest Board**: write a Book & Quill, sign it with the title
  `Quest Board` and right-click a lectern with it. Right-click the board to read and hand in. `/quests bounties`
  shows them anywhere.
- **Titles** - earned from achievements and chapters, shown before your name in chat. `/titles` to choose,
  `/titles clear` to go untitled.

## Commands
| Command | Who | |
|---|---|---|
| `/achievements` (`/deeds`) | all | achievements menu |
| `/quests` (`/journal`), `/quests journal`, `/quests bounties` | all | journal, replacement journal, bounties |
| `/titles`, `/titles clear` | all | choose title |
| `/achievements grant|revoke <player> <id>` | admin | |
| `/quests chapter <player> <n>`, `/quests reset <player>`, `/quests reload` | admin | |
| `/titles give <player> <id>` | admin | |

Custom item: `quest_journal`. Station: LECTERN `quests_board` (book title configurable).

## Admin notes
- **Signals**: everything is a (type, key, amount) signal: the RealmProgressEvent vocabulary of all modules, plus
  vanilla ones (`mob_killed`, `block_mined`, `harvest`, `item_crafted`, `animal_bred`, `tamed`, `item_enchanted`,
  `player_killed`), `siege_survived` (inside an allied castle when its CastleAlarmEvent is lowered), `custom_enchant`
  (enchants module), internal ones (`journal_opened`, `delivered`, `bounty_completed`, `quest_chapter`,
  `quest_finished`) and state polls every `poll-seconds` (`state_balance`, `state_town`, `state_town_lord`,
  `state_town_level`, `state_kingdom_ruler`, `state_units`, `state_station` keyed by station type id, `state_armor`,
  `state_achievements`...). The header of quests.yml documents the trigger and reward format.
- `requires-module:` hides achievements / skips chapters / drops bounties when that module is off. The module loads
  last so it sees which modules are enabled.
- Rewards can include `custom:<id>` items (e.g. `custom:cenchant_book`) and console commands (`%player%`).
- Advancements are loaded with `Bukkit.getUnsafe().loadAdvancement` into the world's bukkit datapack and kept across
  restarts; JSON hashes in `data/quests/advancements.yml` avoid reloading unchanged ones. On join the client state is
  synced to the plugin's records. Set `achievements.advancement-toasts: false` to use title + chat only.
- Title chat prefix wraps the existing chat renderer (AsyncChatEvent, HIGHEST), so kingdom prefixes still show.
- The farming module's custom crops count for "Exotic Harvest" if it fires one of `crop_harvested`,
  `custom_crop_harvested`, `farm_harvest`, `harvested` - adjust the trigger to whatever it fires.

## API to double-check at compile time
- `Bukkit.getUnsafe().loadAdvancement(NamespacedKey, String)` / `removeAdvancement(NamespacedKey)` (deprecated, but
  present); advancement JSON uses 1.20.5+ format (`icon.id`, background `minecraft:gui/advancements/backgrounds/stone`).
- `AdvancementProgress.awardCriteria/revokeCriteria`, `com.google.gson.JsonObject` (bundled with Paper).
- `io.papermc.paper.event.player.AsyncChatEvent#renderer`, `MemoryConfiguration#createSection(String, Map)`.
