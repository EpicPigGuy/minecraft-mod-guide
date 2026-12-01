# Taverns & brewing

All places are built by players with signs (line 1 = header in brackets).

| Sign | What it does |
|---|---|
| `[Brewery]` | Next to a cauldron over a fire, with barrels nearby. Add ingredients to the cauldron, let it boil, then bottle. |
| `[Cellar]` | Marks aging barrels. Bottles aged in them gain quality; barrel wood matters. |
| `[Still]` | At a brewing stand. Distils spirits (whisky, brandy). |
| `[Tavern]` | Founds a tavern (needs a bar, seats and a barrel). Owner names it and sets drink prices from a linked stock chest. |
| `[Bar]` | Patrons right-click to buy drinks; money goes to the tavern owner. |
| `[Room]` | On a bedroom door. Rent it for a number of days; only the renter can enter and sleep there. |
| `[Dice Table]` | Hazard dice wagers between two players. |
| `[Rumours]` | Shows hints about camps, dungeons and other news. |

Drink quality depends on ingredients, boil time, aging time and barrel wood. Drinks give effects; too many cause drunkenness and a hangover.

Admin: `/taverns` (alias `/tavern`). Config: `modules/taverns.yml`.
