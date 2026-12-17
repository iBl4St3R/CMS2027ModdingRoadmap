<p align="center">
  <img src="idea-modular-engines.png" width="660" alt="">
</p>

> Convert the engines of CMS 2021 cars into modular engines.

**Status:** On hold until the full game is out. The developer is building modular engines right now, so work done on the demo could go to waste. Once the full game ships, [[Import Any Car]] will plug into the developer's modular engines or switch over to them completely.

**Updated:** 17 Dec 2026

## Ideas

### Modular engines
- Turn CMS 2021 engines that are already variants of one block into one family with engine types, e.g. the old V8 with one carburetor, two carburetors or a supercharger, or the LS3 with and without a supercharger
- The player changes the engine type from the radial menu, like in CMS 2027, using real CMS 2021 data
- Splitting a single engine into modules without new types gives the player nothing, so it is not planned
- Full game: 29 of the 105 imported CMS 2021 engine families have a CMS 2027 family with the same name. Where the full game has that engine, use it instead of our own build

### Tuning
- Import the CMS 2021 tuning parts for imported engines. CMS 2027 already has their power values, but the mod does not import the parts yet
- This does not need modular engines, so it can come earlier

## Done

### Research (17 Dec 2026)
- **Engine family:** a different block and different parts. Changing the family means taking the engine out with the crane
- **Engine type:** one set of modules, one in each slot: cylinder head, intake, exhaust, crankshaft, gearbox, belt. The game works out the type from the modules that are fitted
- **Every type has its own power and torque.** Example from the demo V6: base 285 Nm, stroker crankshaft 335 Nm, supercharger 420 Nm, turbo 450 Nm. The drive type (FWD, RWD, 4x4) does not change the torque
- **Part quality and condition:** a tuning part gives power x condition x (1 + 0.1 x quality), so each quality star adds 10%. Worn engine parts lower the torque, down to half at zero condition
- Converting CMS 2021 engines is possible, but costly: every module is a separate networked object, and CMS 2021 has no module data
