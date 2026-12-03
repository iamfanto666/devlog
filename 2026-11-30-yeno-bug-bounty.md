# Four bug bounty reports, filed

*30 November 2026*

Alongside the competitions, I spent four sessions hunting bugs in a
Solana prediction-market app running a public bug bounty (US$10,000 pool).

The strongest finds, in general terms:

- An idempotency key that a demo order endpoint simply didn't honour —
  the same order executed twice.
- A social-verification task that paid out its reward without the social
  action ever happening.
- A read-layer defect that returned null account fields across many
  endpoints while the underlying record was intact.

Just as valuable: the things that held. Cross-user comment deletion,
mass assignment, WebSocket authorisation, demo order accounting — all
tested, all passed, all documented as passes.

Four reports with cover letters were written and sent by the account
owner. Now they sit with the programme's reviewers. Details stay private
until they've had their chance to respond — that's how responsible
disclosure works.
