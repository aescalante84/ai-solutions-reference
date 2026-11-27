# "What happens to our data?"

## What they're really asking
Three separate things, which customers often blur together:
1. **Exposure:** who can see our data, including your staff and any model provider?
2. **Training:** will our data improve a model that competitors use?
3. **Control:** can we delete it, limit it, and prove what happened to it?

## Ask first
| Ask | Why it matters |
|---|---|
| What data would the AI see: documents, tickets, customer records, free text? | Sets the sensitivity. Free-text fields hold things nobody planned for. |
| Does any of it include personal, health, financial, or regulated data? | Changes which reviews and contract terms apply. |
| Who reviews vendor security, and how long does that take? | A security review that starts late is the most common pilot delay. |
| Are there data-residency or retention rules we must meet? | A hard constraint on architecture, better learned early. |

## Strong answer shape
1. **Draw the data path.** Show where data enters, where it is processed, where it is stored, and where it leaves. Name each party that touches it, including the model provider. A diagram answers more than a paragraph.
2. **Separate training from processing.** State plainly whether customer data is used to train models, and point to the contract clause. Do not say "we take privacy seriously."
3. **State retention and deletion in specifics.** What is kept, for how long, and how a deletion request works.
4. **Minimize what the model sees.** Send only the fields a task needs. Redact identifiers before the call where you can. This is the strongest control you actually own.
5. **Say what you don't control.** If a subprocessor handles data, say so and name them. Customers trust a vendor that lists its dependencies.

## Weak vs strong
| Weak | Strong |
|---|---|
| "Your data is secure and never shared." | "Records go from your system to our service over TLS, we pass the model only the fields it needs, and under our agreement the provider doesn't train on them. Here's the data-flow diagram and the clause." |
| "We're fully compliant." | "We hold [certification] and can share the report under NDA. For [specific regulation], here is what our design covers and what your team still has to decide." |

## Risks specific to AI
- **Prompt injection:** content the model reads (an email, a web page, a document) can contain instructions. Treat model input from outside your trust boundary as untrusted, and don't give the model more permissions than the task needs.
- **Over-broad retrieval:** a search over company documents can surface files a user shouldn't see. Enforce the user's existing permissions at retrieval time, not afterward.
- **Logs:** prompts and outputs often contain the sensitive data. Decide what is logged, who can read it, and how long it lives.

## Verify before you say it
Any provider's retention, training, and regional-processing terms. Certifications and their current scope. Subprocessor lists. These change, and a wrong answer in a security review is expensive.
