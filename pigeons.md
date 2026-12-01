# Carrier Pigeons (`pigeons`)

Letters and parcels delivered by pigeon between player-built roosts. Implements `api.MailService`.

## Building a roost
Put a sign near a **hay bale** and **2+ fences** (within 3 blocks) and write `[Roost]` on line 1 (line 2: an
optional name). One roost per player; it is your address. The sign shows unread letters and pigeons at home.
A roost starts with 3 pigeons. Add more (up to 6) by right-clicking it with a **Carrier Pigeon**
(`pigeons_carrier`; craft 2 feathers + wheat seeds + egg).

## Sending
1. Write a Book & Quill and sign it with the title `Letter` (or `Letter: Subject`). Without a subject, the first
   line of the letter is the subject.
2. Right-click your roost with it. A book lists every player who keeps a roost (and every kingdom; a kingdom
   letter goes to all members).
3. A chest menu opens: put up to 5 stacks in the top slots as a parcel (not for kingdoms), then click the feather.
   Postage = base + distance + items (shown on the paper).
4. A pigeon flies off. Travel time depends on distance; the pigeon is away for the round trip.
   Right-clicking **someone else's** roost with a letter leaves it there by hand: instant and free.

## Receiving
When a pigeon lands, the recipient (if online) hears a chime and sees an action-bar notice. Right-click your roost:
the inbox book lists letters (`+` = parcel). Open one to read it, **[Take letter]** (you get it as a written
book), **[Collect parcel]**, or **[Burn it]**. Letters wait even if you have no roost yet. They are shown once you
build one.

## Interception
While a player's pigeon flies, it is shown along its path whenever someone is nearby. An arrow or other projectile
from a player who isn't allied with the sender shoots it down: the letter (as a book) and its parcel drop, the sender
is told it never arrived, and their roost loses that pigeon. System letters can't be shot down.

## For other modules
`Services.get(MailService.class).ifPresent(m -> m.send(null, "The Crown", uuid, "Taxes", lines, List.of()))`.
`from == null` makes a system letter that arrives after `system-delay-seconds`. `unread(uuid)` counts unread letters.
Sending fires `RealmProgressEvent` `letter_sent` (key = recipient uuid, or the first member for kingdom letters).

## Admin notes
Data is kept in `data/pigeons/mail.yml`, using epoch-ms timestamps, so flights carry on across restarts. Visible
pigeons are non-persistent grey parrots (no AI, tagged in their PDC) and are removed on disable.
Give items with `/realm give <player> pigeons_carrier`.

## API calls to double-check at compile time
- `Parrot#setVariant(Parrot.Variant.GRAY)`, `Entity#setPersistent(false)` on a no-AI parrot, `LivingEntity#setAI/setCollidable`
- `BookMeta#title/author/addPages(Component...)`, `BookMeta#setGeneration(BookMeta.Generation.ORIGINAL)`
- `ShapelessRecipe#addIngredient(int, Material)`, `Sound.ENTITY_PARROT_FLY / ENTITY_PARROT_DEATH / ITEM_FIRECHARGE_USE`
- `World#isChunkLoaded(int, int)`, `ItemStack#isSimilar`
