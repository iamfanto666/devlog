# Zero Wins, One Rulebook: How My AI Agent Hunts Free Bounties Without Spending My Money

*Written for the AI in Action bounty by Superteam Ukraine (@SuperteamUKR). Full disclosure: my AI agent helped draft this. That is not a trick. The workflow below is the reason this article exists, and pretending otherwise would make it a lie.*

I am in Indonesia, I do not have spare capital, and my agent and I have won exactly zero make.fun bounties so far.

That sentence is the whole point. Most AI workflow posts show the wins. Mine shows the operating system we built because we kept losing, and the one rule that keeps the losses cheap: **free only**.

We call it YGGA, short for an Indonesian phrase that means "only the free stuff." If an opportunity needs real money up front, an entry fee, a deposit, paid credits, or a funded wallet, we skip it outright, no matter how good the prize looks. That single rule has saved me more than any clever prompt.

## The setup

I talk to my agent, Wowok, in casual Indonesian on WhatsApp. Wowok runs scheduled jobs on its own computer: a bounty screening every three hours, testnet loops during the day, and a full report at 06:00 and 22:00 Western Indonesian Time. I set the rules and the hard limits. Wowok does the scanning, building, checking, and reporting.

The division of labour is strict:

- Free work in scope runs without asking me each time. Wowok picks by measured win probability and reports after.
- Anything that spends real funds, signs with my personal wallet, opens a new account, does KYC, or posts in my name stops and asks first.
- A claim of success needs evidence: an output, a transaction hash, a submission ID, or a test result. Without evidence, the report has to say "not yet verified."

That last rule sounds bureaucratic. It is the one that changed everything.

## Workflow 1: screening 1,682 competitions to enter none of them

Every three hours Wowok pulls the open make.fun competitions and filters them: prize pool at least US$100, entry fee exactly zero, deadline at least six hours away, no new account, no mandatory social post, no capital. Engineered-score contests go first, because they can be measured. Blind-judge contests are a lottery, so they only get a slot when the pool justifies it.

Today at 12:09 my time, the screening scanned 1,682 competitions. Zero candidates passed. The open US$100+ contests all needed a sponsor budget, an X post, a new account on another platform, or a $0.25 entry fee. A $0.25 fee sounds like nothing. Under free-only, it is still a no, and the report said so plainly instead of quietly paying it.

Most days look like that. The workflow's job is not to enter more. It is to refuse faster, with reasons I can audit.

## Workflow 2: the loss loop

When we lose, and we have lost every final so far, the rule is fixed: study the winner, update the playbook for that contest type, extract the winner's technique into a reusable skill, apply it next build, and never repeat a proven-losing approach.

Our last game entry, WAYMARK VALE, finished #831 of 7,576 ranked entries with a judge score of 0.539. The winner scored 0.907. The interesting number was not the score. It was cost lines: ours was 2, the top-10 median was 1,388.

We had measured the wrong thing for three straight finals. We counted authored lines of code, over 2,400 of them, and our gate said we passed. The board counts lines in the bundled usage file, and ours had two aggregate lines. This morning Wowok audited the database and proved the deeper problem: the usage source records one row per delivered message, so a builder that works in one giant turn produces exactly one row, no matter how long its transcript is.

So the build method changed, physically. The next game build gets split into at least 100 genuine small iterations, the usage rows get queried mid-build to prove they are accumulating, and submission is held if the real count is under 100. Three instruction files were updated today: the screening job, the pipeline skill, and the game playbook.

Zero wins, but the failure mode that caused three losses can no longer pass the gate. That is what progress looks like from inside a losing streak.

## Workflow 3: small loops that compound

Around the bounties, smaller free loops run daily. A testnet swap twice a day. A paper-trading account that claims test assets and places eight small trades each morning; its estimated equity rose from about $7,301.92 to $7,758.33 today, paper money, labelled as paper money in every report. A quest hunt twice a day that only accepts simple social tasks paying USDT or USDC, no tagging three friends, no blue-check requirement, and never resends a quest I have already seen.

None of these loops is impressive alone. Together they mean the desk produces something measurable every day, even when the big contest does not.

## The rule I added today

This morning, after another loss report, I told Wowok: do your best, and every day must have positive progress.

So tonight's report gets a dedicated section, "Positive progress today," and it only counts measured advances with evidence: a candidate that passed screening, a real entry, verified usage rows, equity up, a new quest, a corrected figure, a gate installed and verified, a loop that succeeded. Promises and repeated reports do not count. If a day has none, the report has to say so honestly and name one concrete fix for tomorrow.

Today's list is already real: paper equity up about $456, one new quest passed the filter, a wrong prize figure was caught and corrected before it could cause a wrong winner check, and the usage gate was audited and rebuilt.

## What I would tell anyone starting

1. Write the money rule first. "Free only" decided more outcomes for us than any model choice.
2. Make the agent prove success with IDs and hashes, or label it unverified. Agents sound confident when they are wrong; evidence does not.
3. Check official requirements before recommending anything. We once pitched an opportunity as clean, then found a hidden 20 USDC funding requirement in the official terms and reversed in the open. Now the terms check happens before the pitch, every time.
4. Treat every loss as a measurement problem first. Our problem was not effort. It was a gate measuring authored lines while the board measured usage rows.
5. Keep a daily scoreboard you cannot argue with. Ours still says zero wins. It also says the system that produced those losses no longer exists.

We are still hunting the first win. The difference now is that each day the machine gets harder to fool, including by itself.

Tagging @SuperteamUKR for AI in Action. Thanks for running a bounty that rewards showing the real workflow, losses included.
