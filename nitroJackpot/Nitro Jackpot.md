← Back to [[Releases]]

<p align="center">
  <img src="nj-banner.png" width="380" alt="">
</p>

**Status:** Released · **Version:** 1.1.0 · **Updated:** 2026-12-24
**Requires:** [[BlastCoreOS]] 0.3.0+, [[UITK Framework]] 0.5.0+
**Optional:** [[Simple Console]]

A casino at nitrojackpot.com in [[BCOS Browser]]. A money sink for the late game. At the default odds the casino wins over time.

## Features
- [[NJ Blackjack]]
- [[NJ Reels]]
- [[NJ Roulette]]
- [[NJ Poker]]

## Done
- A lobby with four games, the car of the week, and a short "How it works"
- The cashier buys and sells chips through [[BCOS Redline Bank]]. 1 chip = 100 CR, no fees, no limits
- Settings: luck, show CR value next to chips (on by default), show poker styles (off by default), and stats (chips bought and sold, rounds, total wager, biggest win, balance)
- Luck: Realism (default), Luck is on my side (about a draw), I'm a lucky one (the casino pays you). A LUCKY! badge appears when luck changed the result
- The bet and its result are saved before the animation. Closing the page does not undo the bet or lose the win
- Chips, prizes, stats, and settings are stored separately for each save
- Simple Console: `nj_status`, `nj_luck`. Test cheats `nj_chips` and `nj_win_car` are marked on the command list
- Prize values follow the current car prices. With [[Import Any Car]], prize cars are delivered faster, also when the parking lot is full
- Polish translation and self tests (`runtests nitrojackpot`)

## Next
- [ ] [[Stage Mod Polish]]
