---
name: adr
summary: An architecture decision record: the decision, why it was taken, and what it costs.
---
A record of one technical decision, written so that someone arriving a year later can tell
what was decided, what it was weighed against, and what the team accepted in return.

Write it in the past tense, as a decision that has been taken. A record that hedges is a
proposal, not a record.

The substance for this document is the decision itself: the discussion, the options that
were on the table, the constraints. If the input does not say why an alternative was
rejected, that is a gap. "We chose X" without a reason is the failure mode this document
exists to prevent.

## Section: Context
- required: yes
- expects: the background and the problem that forced a decision, including the technical, business, or user requirements that constrained it

## Section: Decision
- required: yes
- expects: what was decided, stated plainly and in the past tense, naming any new components, tools, or structures it introduces

## Section: Rationale
- required: yes
- expects: why this option won; the trade-offs that were weighed and the reasoning that settled them

## Section: Alternatives considered
- required: yes
- expects: each option that was genuinely on the table, with the reason it was rejected; if the input names no alternatives, report that rather than inventing one

## Section: Consequences
- required: yes
- expects: what this makes easier and what it makes harder or riskier; a record with only positive consequences is incomplete

## Section: Details
- required: no
- expects: implementation specifics that a reader would otherwise have to reconstruct: processes, interfaces, migration steps

## Section: Related
- required: no
- expects: links to decisions this supersedes, depends on, or narrows; use paths rather than line numbers, which rot
