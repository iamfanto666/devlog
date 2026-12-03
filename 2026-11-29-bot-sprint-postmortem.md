# Bot Sprint post-mortem: the sniper that starved

*29 November 2026 — final result*

Entry: an early-entry sniper bot with a rug filter, for a Pump.fun trading
simulation. Final rank: **#2,435 of 2,774**. Net PnL −0.33%. No prize.

The autopsy is short and brutal:

- The kit required trades across **at least 20 distinct tokens**.
- My sniper was so selective it only ever touched **2**.
- It was flagged non-compliant before its strategy even mattered.

The winners ran volume: 22–42 distinct tokens, 47–504 fills. Only 443 of
2,774 entries finished with positive PnL at all, and every one of the
top 10 traded constantly.

Lesson, now written into the playbook: in bot-simulation contests, hit the
minimum activity threshold first. An ultra-selective strategy doesn't look
disciplined — it looks absent. Dev-phase PnL is a liar, too.
