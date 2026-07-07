---
name: feature-documentation
summary: A high-level tour of one feature: what it does, roughly how it works, and what it does not do.
---
An entry point, not a manual. One file per feature, so that the list of filenames is
itself the catalogue of what the system does, and each file is somewhere a reader can
start before they go digging.

The readers are a new hire, a support engineer, a salesperson, a product manager who
just arrived, and the person who built it and has since forgotten which of three
iterations they left in place. Some of them will never open the code. The ones who do
should arrive already knowing what they are looking at.

**Pitch it above the code, deliberately.** The code is the perfect and current account of
how the feature really works, and an engineer or a coding agent can read it. This document
does not compete with that and must not try. Its job is orientation: enough for a reader to
know what exists, roughly how the pieces fit, and where to look next. Detail copied out of
the code is the part that rots first, and a stale description is worse than no description,
because someone will believe it.

Present tense, current state. What was planned belongs in a plan; why it was decided that
way belongs in a decision record.

The substance is the system itself. Where the input does not establish how something
currently behaves, say so rather than describing how it probably behaves.

## Section: Overview
- required: yes
- expects: what the feature does and why it exists, in a paragraph of plain language that a non-engineer can follow; this is the part most readers will read instead of the rest

## Section: How it works
- required: yes
- expects: the main moving parts and how they relate, named the way they are named in the system so a reader can find them; the path a request or a piece of data takes, at the level of the parts rather than the functions; enough to orient someone, not enough to rebuild it; a diagram only where a picture genuinely helps

## Section: What can be changed
- required: no
- expects: the settings, switches, and per-customer or per-environment differences that change how the feature behaves, described by what they do rather than by where they live; omit if there are none

## Section: What it does not do
- required: no
- expects: the deliberate non-goals and the cases it does not handle, in the terms someone fielding a question would need; this is often the most useful section for support and sales; omit only after checking

## Section: Related
- required: no
- expects: links to the decision records behind it and to the neighbouring feature documents; use paths rather than line numbers
