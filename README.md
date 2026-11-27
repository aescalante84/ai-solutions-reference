# AI Solutions Reference

How I'd handle the questions customers ask a solutions architect about AI products: where their data goes, whether the model makes things up, what it costs at scale, whether to build or buy, and how to scope a pilot that can fail honestly.

**Author:** Alberto Escalante · [LinkedIn](https://www.linkedin.com/in/albertoantonioescalante/)
Vendor-neutral. No employer, vendor, or customer material. Placeholders look like `[your product]`.

## Why this exists
Most AI demos go well and most AI pilots stall. The stall usually isn't the model. It's a question nobody answered in discovery: where the data goes, how we'll know it's right, what happens when it's wrong, who pays at volume. These notes make those answers specific before the customer asks.

## Contents
| File | The customer's real question |
|---|---|
| [`conversations/data-privacy-and-security.md`](conversations/data-privacy-and-security.md) | "What happens to our data?" |
| [`conversations/hallucination-and-evals.md`](conversations/hallucination-and-evals.md) | "How do we know it's right?" |
| [`conversations/cost-latency-and-scaling.md`](conversations/cost-latency-and-scaling.md) | "What will this cost when everyone uses it?" |
| [`conversations/build-vs-buy.md`](conversations/build-vs-buy.md) | "Why not just build this ourselves?" |
| [`pilot/ai-pilot-scoping.md`](pilot/ai-pilot-scoping.md) | "How do we try it without a big commitment?" |

## How to use it
1. Before a technical call, read the file for the question you expect.
2. In discovery, ask the "Ask first" questions. They find the real concern behind the stated one.
3. Answer with the "Strong answer" shape: specific, bounded, and honest about what you don't know yet.
4. Anything under "Verify before you say it" changes by vendor and over time. Check current documentation or contract terms. Don't answer from memory.

## Working example
[`call-coaching-webhook-demo`](https://github.com/aescalante84/call-coaching-webhook-demo) applies these ideas in code: a rubric as data, an LLM scorer next to a deterministic baseline, and a labeled eval set that measures agreement instead of asserting quality.

## Honest limits
These are a solutions architect's working notes, not legal, security, or compliance advice. Contract, regulatory, and certification questions belong with the customer's counsel and your security team.
