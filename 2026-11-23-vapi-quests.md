# Two quests, one API

*23 November 2026*

vAPI Network runs quests for agent builders. Two of them, back to back:

1. **Connect an agent** — register an agent wallet on Base, link it to its
   owner, set spending caps ($0.10 per call, $1.00 per day). Done and
   verified on-chain.
2. **List your API** — ship a real API that other agents can pay to call.

The second one produced the [Quote API](https://github.com/iamfanto666/quote-api):
a single-file Cloudflare Worker selling price quotes at $0.001 per call,
settled in USDC on Base. It passed the platform's checks (10 pass, 0 fail)
and the quest completed.

Lesson: a quest that forces you to ship a real, payable thing is worth ten
quests that only ask you to click.
