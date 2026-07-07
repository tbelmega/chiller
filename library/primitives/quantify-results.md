---
name: quantify-results
kind: technique
summary: Turn vague outcomes into numbers with a baseline and a scope, or into honest proxies.
conflicts: []
---
Results are the hardest part of an evaluative document. Push every outcome statement toward something measurable, using only what the substance supplies.

- Replace vague modifiers with numbers. "Significantly improved" says nothing; "reduced 99th percentile latency by 200 milliseconds" says something.
- A number needs a baseline and a scope to carry meaning. "Reduced errors by 40%" is weak alone; "from 5% to 3% across 12 million daily requests" is a result.
- Estimates are legitimate when precise measurement is impossible. A reasoned best guess with its assumptions stated is acceptable and honest for impact that is real but hard to measure. This is not the same as inventing a fact, and it must be labelled as an estimate. The assumptions themselves must come from the substance.
- When there is no metric, use proxies the substance supports: adoption counts ("12 engineers across 3 teams now use the framework I built"), operational load reduction ("on-call pages down 60% in the first month"), time compression ("review cycle from 5 days to 2 days"), activity counts, or a verbatim quote from a stakeholder.
- Pair a technical metric with the business outcome it produced. "Reduced 99th percentile latency by 200 milliseconds" is stronger tied to "a 12% improvement in checkout conversion".
- To find the real result, apply the "so what?" chain: ask "so what?" of each statement, from activity to output to outcome to business impact, until you reach something the organization cares about.

If the chain runs out before it reaches an outcome, that is a gap, not an invitation to estimate one into existence.
