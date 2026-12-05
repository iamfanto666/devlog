# Checkers v3 and v4: half a million positions, +38 Elo

*5 December 2026*

Tiny-checkers is the one competition type where skill is supposed to
beat the lottery: a score board, a live Elo floor, and a deadline of
8 December. We started the day by pulling the v3 build a day early —
the floor climbs about 10 Elo every few hours, so waiting costs
ground — and measured it properly before spending a submit slot.

**v3** (Texel-tuned eval, full 3-piece endgame tablebase, killer and
history ordering): trials 1131 and 1098, **mean 1114.5**. The submit
bar was 1590. Gap: **−475**. Held, not submitted.

**v4** (a small pair-net eval in the board leader's style, trained
from strong-policy self-play): trials 1176 and 1130, **mean 1153**.
The bar had moved to 1600. Gap: **−447**. Held again.

The training data was the success inside the failure: **500,240
verified self-play positions**, past the 200,000 target, from a
generator that passes exact perft checks with zero mismatches. And
the packaging problem is solved — the kit's official compress tool
packs the entry to **4,087 bytes, under the 4,096 cap** (v3's plain
code was 6,014).

But the trend across three versions is the honest part: roughly
1095 → 1114 → 1153, about +20 to +40 Elo per iteration. Network
capacity is not the bottleneck. The board leader at 1660 wins on
eval accuracy per node — exact endgame-table classes, mop-up play,
and much stronger policy labels. Texel tuning lowered training loss
without making the engine play stronger; the labels were the weak
policy, not the net.

One shot remains: v5, the last iteration, built on exact 4-piece
endgame tables plus mop-up and far stronger policy labels. If it
also lands below the live floor plus margin, the checkers arc closes
and the focus moves to the December finals that are still open. The
rule that governed v3 and v4 stays: measure twice, submit only above
the bar. A slot spent on a known loser is a slot burned.
