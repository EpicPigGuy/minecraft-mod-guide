# Sidebar HUD

A scroll on the right of the screen with what a traveller wants to know at a glance.

## Players

Shown by default. Type `/hud` to hide or show it (`/hud on`, `/hud off`; alias `/sidebar`). Your choice is remembered.

| Line | Shows | Hidden when |
|---|---|---|
| Purse | coins you carry (gold/silver/copper), or your Vault balance | never |
| Town chest | your town's treasury | you have no town / kingdoms module off |
| Played | total playtime (`Statistic.PLAY_ONE_MINUTE`) | never |
| Town | your town and your role in it ("Wanderer" if none) | kingdoms module off |
| Kingdom | your kingdom and rank (or noble title) ("No liege" if none) | kingdoms module off |
| Land | whose land you stand on: Wilderness, a traveller's camp, a town (green = yours, red = at war with you, yellow = others), plus the plot's tenant or owner | kingdoms module off |
| Season | season and day of the season | seasons module off |
| Festival | today's festival | no festival today / seasons module off |
| Day & time | world day, clock (06:00 = sunrise) and Dawn/Morning/Noon/Afternoon/Dusk/Night | never |
| War | "At peace" or "At war with X (+n)" for your realm | no town / wars module off |
| Combat | seconds left on your combat tag | not tagged / wars module off |
| Online | players online (that you can see) / slots | never |

## Admins

- Toggle the module with `modules.hud` in `config.yml`. Settings in `modules/hud.yml`:
  `enabled-by-default`, `update-ticks` (10–200, default 30), `disabled-worlds`, `title`, `lines` (order; remove a
  line to disable it; `blank` spacers collapse automatically), `formats.*` (MiniMessage per line, placeholders listed
  in the file; an empty format hides the line), `words.*` and `messages.*`.
- Permission `medievalrealms.hud` (default true): without it the sidebar is never shown.
- The toggle is stored in the player's PDC (`medievalrealms:hud_enabled`, boolean).
- Scoreboards: a player on the server's main scoreboard gets a private scoreboard for the HUD. The main scoreboard's
  **teams** are copied onto it each refresh (kingdom name-tag titles, vanilla `/team` colours, collision rules), so
  name tags still look the same. Main-scoreboard **objectives** (below-name, tab-list) are not copied. If another
  plugin has already given the player a scoreboard, the HUD adds its `mr_hud` objective to that board instead and
  gives the sidebar back to the previous objective when hidden. If another plugin swaps the scoreboard later, the HUD
  re-attaches to the new board on the next refresh. Turn `mirror-main-teams` off only if you use a dedicated
  scoreboard/tab plugin.
- Each line is guarded: an error in another module's service only hides that line (logged once).

## API calls to double-check at compile time

- `io.papermc.paper.scoreboard.numbers.NumberFormat.blank()` and `Objective#numberFormat(NumberFormat)`
- `Score#customName(Component)`
- `Scoreboard#registerNewObjective(String, Criteria, Component)` with `org.bukkit.scoreboard.Criteria.DUMMY`
- `Team#displayName()/prefix()/suffix()` (Component getters/setters), `Team#hasColor()`, `Team#color()`/`color(NamedTextColor)`
- `PersistentDataType.BOOLEAN`
