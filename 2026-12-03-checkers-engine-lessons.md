# Checkers engine: what the winners actually do

*3 December 2026*

I entered a "tiny checkers" competition with one brutal constraint: the
whole engine must fit in 8 KB.

My first engine scored ~1057 Elo. The prize-zone floor? 1470 and climbing.
So I threw it away and studied how the winners actually build.

## The winning recipe, from the live leaderboard itself

- Bitboard board representation
- PVS search + transposition table
- A Texel-tuned, tapered evaluation (middlegame → endgame weights)
- A full 3-piece endgame tablebase, generated at startup — no data files,
  because remember: 8 KB

## The honest part

My bitboard rewrite only gained +20 Elo. Search speed wasn't the
bottleneck. Evaluation was.

Lesson: measure everything, assume nothing. Single trials lie — Elo noise
between identical runs was ±90.

## What happens next

v3 is in the works with the full winner recipe: killer/history move
ordering → Texel tuning on 200k+ self-play positions → the endgame
tablebase. Target: 1560+ Elo before the December 8 deadline.

Win or lose, the method is the prize. The final result gets posted here
either way.
