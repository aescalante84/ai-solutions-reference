# "What will this cost when everyone uses it?"

## What they're really asking
"Will the pilot's price survive contact with production volume, and will it be fast enough that people use it?"

## Ask first
| Ask | Why it matters |
|---|---|
| How many users, and how many requests per user per day, at full rollout? | Volume drives cost more than any other variable. |
| How long are the typical inputs: a sentence, an email, a 40-page document? | Cost and latency scale with the text sent and received. |
| Does a person wait for the answer, or does it run in the background? | Interactive use needs seconds. Batch work can take minutes at lower cost. |
| What's the cost of the work today? | The ceiling for any AI price is the current cost of the task. |

## Strong answer shape
1. **Build a cost-per-task estimate, not a per-seat guess.** Cost per task is roughly (input size x input rate) + (output size x output rate), plus any retrieval or hosting cost. Measure real token counts on a sample of their data, and multiply by current rates from the provider's pricing page.
2. **Show three volumes.** Pilot, expected, and 10x. Surprises at 10x are what kill budgets.
3. **Name the levers:**
   - Use a smaller, cheaper model for easy steps and a stronger one only where needed.
   - Send less: trim context, retrieve only relevant passages.
   - Cache repeated content where the provider supports it.
   - Run non-urgent work in batches.
   - Cap output length.
4. **Treat latency as a product requirement.** Decide what's acceptable (a number), measure it in the pilot, and design for it: stream the answer, show progress, and move slow work to the background.
5. **Plan for failure.** Rate limits, timeouts, and provider outages happen. Say what the user sees and how the system retries.

## Worked structure (use the customer's numbers, not these)
| Input | Source |
|---|---|
| Tasks per day at full rollout | Customer |
| Average input and output tokens per task | Measured on a sample |
| Provider rate per input and output unit | Provider's current pricing page |
| Cost per task, daily, monthly | Computed |
| Value per task (time or cost saved) | Customer's current cost |

If the value per task isn't comfortably above the cost per task, say so early. A pilot that proves the technology works but not the economics is a failed pilot.

## Weak vs strong
| Weak | Strong |
|---|---|
| "It's pennies per request." | "On 40 sample tickets it averaged [N] input and [M] output tokens. At the current rate that's [X] per ticket, or [Y] a month at your volume, against [Z] for the manual process." |

## Verify before you say it
Current per-unit prices, rate limits, and context-window sizes for any model. They change often. Quote them with the date you checked.
