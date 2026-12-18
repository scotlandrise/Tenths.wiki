# Reference Laps

Tenths keeps a local **database of reference laps**, so you don't need to look for the file every time.

## Adding a reference

When you load a session as reference, Tenths can offer to store its laps in the database.

## Using a reference

**Reference → Load...** lets you pick a file or browse the database, filtered by game, track and car.

Each saved lap remembers its game (**EVO**, **PMR** or **ACR**, in the *Game* column): the same circuit in two games is never mixed up, so a Project Motor Racing session is only offered Project Motor Racing laps.

## Managing

From the menu you can open the reference manager to rename or delete stored laps.

The database is a single LiteDB file, `references.db` in `%LOCALAPPDATA%\Tenths`: copy it to move your references to another PC.
