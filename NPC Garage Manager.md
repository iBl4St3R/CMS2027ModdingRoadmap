# NPC Garage Manager

> NPC mechanics hired through a job agency website: they walk around the garage and do jobs on cars, like a second player.

**Status:** Idea, no date set yet. Successor to the old NPCGarageHelper mod (CMS 2026, not ported to 2027)

**Updated:** 17 Dec 2026

## Ideas

### Job agency
- A website with a job agency: the player hires NPCs, and they walk around the garage
- NPC management panel on the website or in an interactive UI: the player walks up to a working NPC, presses E and the NPC's tasks open

### Tasks
- The player gives an NPC a task or turns on automation, e.g.:
  - take the suspension apart
  - take out the engine and put it on the stand
  - change the oil and the basic items from a template
  - change the tires

### Busy car, like in multiplayer
- In multiplayer only one person can work on a car, and the other gets a message that someone is already working on it. Same with NPCs
- Tools probably work the same way

## Done

### First research (17 Dec 2026)
- **Old NPCGarageHelper mod (0.1.4, CMS 2026):** the NPC is a clone of the player model. It takes parts from the INPUT storage, repairs them and puts them in OUTPUT. It has levels, XP, skills and a daily wage
- **Walking through walls:** the old NPC moves in a straight line to its target, with no collision and no pathfinding
- **Poor walking:** the old mod only sets `MotionZ`, `MotionX` and `Crouch`. It does not set `Speed` and `Rotation`, and the NPC stands idle while working
- **Model in 2027:** the old mod looks for a `casual-m-` model, but in 2027 the player model is under `ModelParent` (e.g. `Woman 1(Clone)`), so spawning needs a rework
- **Animations in 2027 (checked in game):** the player animator has the parameters `Crouch`, `Speed`, `MotionZ`, `MotionX`, `AnimationIndex`, `Rotation` and 31 clips: walking and jogging in 8 directions, turning in place, crouching and two table work animations (`WrenchTable` with a wrench, `TinkerTable` tinkering)
- **Work animation:** `AnimationIndex` 1 = working on a car, 2 = working at a machine. The player also has a wrench model (`PlayerWrench`). So better walking and work animations are already in the game
- **Collisions:** the player walks on the `SimpleKCC` controller (Photon Fusion, a networked object), so the NPC probably cannot use it directly
- **No NavMesh:** the Unity AI module is in the game, but stripped (no `SamplePosition`, and `NavMeshBuilder` only has `Cancel` and `CollectSources`). Pathfinding has to be written by hand, e.g. a grid over the garage floor and collision tests (`Physics.CapsuleCast`). The garage has about 9800 colliders
- **Busy car in the game:** `CarLoader` has per-player interactions (`AddInteraction`, `IsInteractedBySomeone`), parts have `IsWorkedOnByOtherPlayer`, and the engine crane, engine stand, spring clamp, tire changer and wheel balancer have `IsUsedBySomeone`. All of it works on a networked player (`PlayerRef`), and an NPC is not a player
- **Actions in the game:** `PartScript.StartUnmountProcess`, `MountItem`, `MountGroup`, `CarLoader.MountBodyPart` and the tools `OilDrainer`, `EngineCrane`, `EngineStand`, `TireChanger`, `WheelBalancer`

## To research next
- Model clone without networking: does the animator work, and do `AnimationIndex` 1 and 2 play the work animations without the network components
- Pathfinding: a garage grid built from collisions, avoiding cars, lifts and tools. What happens when the player blocks the way
- NPC and player collision: can the player walk through the NPC, or should the NPC block
- Car lock for NPCs: a fake `PlayerRef`, or our own lock with patches on the game's checks
- Taking parts off and putting them on without a player (no UI, minigames or player input), starting with one part
- Oil change (`OilDrainer`, car fluids), engine onto the stand (`EngineCrane`, `EngineStand`), tires (`TireChanger`, `WheelBalancer`) without a player
- Multiplayer: does the NPC run only on the host, and how do other players see its moves and the changes to the car
- Saving hired NPCs and their tasks per save slot (the old mod had one file for all slots)
