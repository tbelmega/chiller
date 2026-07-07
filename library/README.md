# library

Chiller's shipped asset library: the generic, publicly usable primitives, personas, templates, and frames. Everything here is written to be reusable by anyone, and contains nothing specific to an author or an employer.

Layout mirrors the asset kinds defined in `docs/specs/`:

- `primitives/` one atomic, reusable rule per file: constraints (always binding), techniques (opt-in tools), checks (run against the finished output).
- `personas/` named compositions of primitives; the reusable identity of who is speaking.
- `templates/` the shape a document type has to take, one block per section.
- `frames/` external standards the substance is interpreted through.

## What is here

Two lanes, sharing one set of baseline craft primitives.

**`plain-professional`** is the baseline: calm, factual, plain English. It carries the three
document templates below, all of them drawn from templates in real use.

**`self-promoting-author`** argues that someone's work met a standard, using evidenced
stories rather than claims, and flags what the author has not supplied instead of inventing
it.

The two personas deliberately conflict. `plain-professional` composes `flat-factual`;
`self-promoting-author` composes `lead-with-impact`, which declares `flat-factual` in its
`conflicts:` list. A document picks one. This is the composition check working as designed,
on a real case rather than an invented one.

### Templates

| Template | Lane | Status |
| --- | --- | --- |
| `adr` | plain-professional | in use |
| `feature-documentation` | plain-professional | in use |
| `design-brief` | plain-professional | in use |
| `example-performance-review` | self-promoting-author | example |

`adr` records one technical decision: what was decided, what it was weighed against, and
what it costs. `feature-documentation` is a high-level tour of one feature, pitched above
the code so it stays true and so a non-engineer can read it. `design-brief` hands a feature to a designer while stating
the need rather than the interface.

Anything prefixed `example-` is a demonstration of the format, not an asset to rely on. A
performance review is normally a requested document: the employer supplies the form, and
usually the standard too. Write your employer's section list into a template of your own
and point the render at that one.

### Frames

`frames/example-engineering-levels.md` is invented for documentation. Real leveling
guidelines, rubrics, and grading criteria are usually confidential; keep them in a private
library. This directory is example-only by nature, for the same reason: the standard you
are judged against is supplied by whoever is judging you.

## Extending it

Resolution order puts a private library ahead of this one, so an asset defined privately under the same name wins. Add your own voice, your employer's frames, and your document templates there; keep anything you would not publish out of this repository.
