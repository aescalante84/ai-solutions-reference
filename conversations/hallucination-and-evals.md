# "How do we know it's right?"

## What they're really asking
"What happens when it's wrong, how often is that, and how would we find out?" The honest answer is never "it won't be." It's a measurement plan.

## Ask first
| Ask | Why it matters |
|---|---|
| What does a wrong answer cost: an embarrassing email, a bad refund, a safety problem? | Sets how much accuracy and review you need. |
| Who checks the output today, and how? | Your baseline is the human error rate, not zero. |
| What would "good enough" look like in numbers? | Without a threshold, no pilot can succeed or fail. |
| Do you have examples of correct outputs we can test against? | A labeled set is the single most useful thing a customer can provide. |

## Strong answer shape
1. **Don't promise zero.** Say the model can be wrong and sometimes confidently so, then say how you contain it.
2. **Measure on their data.** A public benchmark says little about their documents. Build a small labeled set from real cases, score the system against it, and report the result before launch. The webhook demo's [`evals/`](https://github.com/aescalante84/call-coaching-webhook-demo/tree/main/evals) folder is a working miniature.
3. **Compare against the baseline.** "Right 90% of the time" means little until you know the current process is right 85% or 97%.
4. **Design for being wrong.** Cite sources so reviewers can check, say "I can't answer that" when evidence is missing, and route low-confidence cases to a person.
5. **Keep measuring after launch.** Sample outputs weekly. Quality drifts when data, prompts, or the model change.

## Techniques, and what each does
| Technique | Helps with | Doesn't fix |
|---|---|---|
| Retrieval from the customer's documents, with citations | Fabricated facts, stale knowledge | Misreading a correct source; missing documents |
| Constrained output (fixed schema or allowed values) | Format errors | Wrong values in the right format |
| Human review of a sample or of low-confidence cases | Catching what you didn't predict | Cost at high volume |
| Refusal when evidence is missing | Confident guessing | Over-refusal, so you must measure that too |

## Strong vs weak
| Weak | Strong |
|---|---|
| "Our model is very accurate." | "We'll build a 50-case test set from your last quarter's tickets, score us against your team's answers, and agree a pass mark before we start." |
| "It rarely hallucinates." | "It will sometimes. Every answer cites its source passage, and answers with no supporting passage are declined and routed to a person." |

## Measure both kinds of error
A scorer that's too lenient tells people they did well when they didn't. One that's too strict teaches them to ignore it. Report false positives and misses separately, as the eval in the webhook demo does. A single "accuracy" number hides which one you have.

## Verify before you say it
Any accuracy figure for a specific model or task. Say how it was measured, on what data, and when, or leave it out.
