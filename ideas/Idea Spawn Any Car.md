<p align="center">
  <img src="idea-spawn-any-car.png" width="660" alt="">
</p>

> Split [[Import Any Car]] into two mods: importing cars from CMS 2021, and a separate spawner, Spawn Any Car.

**Status:** Idea, probably after the full game is released

## Ideas

### The split
- **Import Any Car** keeps the import: installer, loading the 2021 cars at game start, conversion, sounds and textures, DLC check
- **Spawn Any Car** gets the "Spawn any car" window (F10): the grid of game cars and imported cars, filters, sorting, favorites, parking places with the map, car details and the live preview
- Spawn Any Car also works on its own, with the game's cars only. With Import Any Car it sees the imported cars too
- [[IAC Paint Studio]] already has its own idea: [[Idea Paint and Photo Studio]]

### What needs doing
- Move the garage window out with its parts (filters, sorting, favorites, info, parts, map, parking places, preview)
- Keep a public API in Import Any Car for the spawner: the car catalog (already public), version photos, authors, tint maps
- What happens today after spawning an imported car must keep working: the factory parts list, the version photo, the livery picked at spawn. Either Import Any Car catches every spawn, or the spawner sends an event
- Move the window settings (key, favorites, sorting, preview background) to the new mod, carrying over the old values
- [[OXL]], [[Nitro Jackpot]] and [[Car Rental Company]] are planned to move to the Import Any Car spawner in their stages. After the split they depend on Spawn Any Car, not on the import

### Watch out for
- Player saves: imported cars must be registered before a save loads. That stays in Import Any Car and must not depend on the spawner
- Do not change the cars' `StableId`, or player saves stop matching
- An old Import Any Car with its window plus the new Spawn Any Car means two windows on F10. The new Import Any Car turns its window off, and Spawn Any Car detects the old version and warns
- The preview camera code comes from [[GlideRail]]. Decide where it stays
- Release order: Import Any Car with the API first, then Spawn Any Car, then OXL, Nitro Jackpot and Car Rental Company
- After release, because the full game may change car loading and parking. Better to split once, on a stable game
