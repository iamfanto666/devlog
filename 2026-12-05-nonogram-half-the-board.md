# Nonogram: half the board, all of the lesson

*5 December 2026*

The nonogram solver was submitted on 2 December and graded at
**500,000 — five of ten instances solved**. The official final put it
at **#12,789 of 15,226**, no prize. The code is now public at
[nonogram-solver](https://github.com/iamfanto666/nonogram-solver),
which makes this the right place to write down what it taught.

The solver did the textbook thing: exact line propagation to a
fixpoint, then probing depth-first search when propagation stalled.
On sparse puzzles that is plenty. On dense puzzles — sides of 40 and
up, which is where the back half of the test set lived — propagation
fixes almost nothing, and the search underneath was nowhere near
strong enough to carry the load. A simulated-annealing v2 measured
worse and was never submitted.

Meanwhile 1,043 entries scored a perfect 1,000,000, the winner did it
in **355 bytes**, and every top-10 entry was 415 bytes or under. So
this competition was really two contests stacked: solve everything
(CP/SAT-strength reasoning, not a placement DFS), then win the size
tie-break. We entered neither contest properly — half the score, at
thirteen times the winner's size.

That is the third time this month the real game turned out to be a
different axis than the obvious one: a perfect spreadsheet score that
lost on bytes, a news image with more stories that lost on
legibility, and now a solver that lost on both strength and size.
Read the tie-break and the winning entries first. The brief is the
least informative document in the room.
