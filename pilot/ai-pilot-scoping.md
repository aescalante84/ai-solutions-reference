# Scoping an AI pilot that can fail honestly

A good pilot has a question, a test, and a rule for deciding, all written down before it starts. A bad one is a demo with a longer calendar.

## The one-page structure
| Section | What goes in it | Test |
|---|---|---|
| **Question** | The one thing the pilot must answer, e.g. "Can this draft correct first replies to tier-1 tickets faster than the team does now?" | One sentence. If it needs "and", it's two pilots. |
| **Scope** | One workflow, one team, a fixed data set, a fixed length (4 to 8 weeks) | You can name who is in and who is out. |
| **Baseline** | How the work is done today: time, cost, error rate, measured before the pilot | Measured, not estimated. |
| **Test set** | 30 to 100 real cases with answers the customer's experts agree on | Created before the pilot, never tuned against. |
| **Success metrics** | Numbers with a threshold, e.g. "at least 85% of drafts accepted with minor edits; median handling time down 30%" | A third party could check them. |
| **Decision rule** | What happens at each result: ship, extend, or stop. Agreed in advance. | Written and signed by the economic buyer. |
| **Owners** | A named person per side, for data, access, and the final call | No "TBD". |
| **Risks and exits** | Data access, security review, model changes, a named stop condition | Each risk has an owner and a date. |

## Sequence
1. **Week 0:** agree the one-pager. Start the security and data-access reviews in parallel, since they are the usual cause of delay.
2. **Weeks 1 to 2:** connect the data, run the system on the test set, and fix what the first results show. Share them with the customer.
3. **Middle weeks:** run it in real use with a small group, and review a sample of outputs weekly.
4. **Final week:** score against the metrics, compare with the baseline, and hold the decision meeting using the pre-agreed rule.

## What to measure
- **Quality:** agreement with the experts' answers, split into wrong-but-confident and declined-when-it-should-have-answered.
- **Value:** time or cost per task against the baseline.
- **Adoption:** whether the group actually used it, and when they overrode it. Overrides are the best product feedback.
- **Cost:** actual spend per task at pilot volume, and a projection at full volume.

## Red flags in a pilot request
- No one can say what success is. Fix this first, or decline to start.
- No access to real data, only to samples a vendor prepared.
- The economic buyer isn't named. Without them, a good result has no path to purchase.
- Success is defined as "the team likes it." Liking is useful and it isn't a metric.
- The pilot is open-ended. Without an end date, it stays a pilot forever.

## When the pilot says no
A clean negative is a good outcome if it's cheap and early. Write up what you learned: which cases failed and why, what the data would need, what would change the answer. A customer who watched you report an honest "not yet" will believe your next "yes".

## Related
- [`poc-scorecard`](https://github.com/aescalante84/poc-scorecard): score a deal's readiness before agreeing to a pilot.
- [`fleet-ops-workspace-demo`](https://github.com/aescalante84/fleet-ops-workspace-demo): a pilot plan with a pre-agreed decision rule, and a sourced ROI model.
