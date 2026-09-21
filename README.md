# chiller

A writing engine. The name honors classical German playwright Friedrich Schiller, who wrote well without any of this.

## What this is

Chiller turns raw, human-originated material into finished documents: software documentation, blog posts, talks, performance reviews, whatever has a defined voice and, sometimes, a defined shape. It is not a content generator. It is a renderer: it selects, arranges, compresses, and phrases what you give it, and it is forbidden from adding substance you did not provide.

## The principle

AI slop happens when a model expands thin input into a long document. The missing words have to come from somewhere, and the only place they can come from is the model's prior: the statistical average of everything written on the topic, which is platitudes by construction. The inverse operation is safe. When a model condenses a large collection of original thought, the information in the output is still the author's; the model only chose what to keep and in what order.

Chiller is built around that asymmetry. The engine only ever compresses, never inflates, and all substance must be human-accountable. That means three things: the material existed before the render, it is specific to its subject, and a human made it or reviewed it.
A text isn't slop because an AI model picked the words; it is slop because of a lack of originality in thought, voice, style.
To craft an original, noteworthy text, there is no path around putting in the effort and actually writing it. 
But for certain real-world situations, defining a characteristic voice and dumping your original, crude notes into Chiller may just be good enough.

## The model

Every document is the product of four independent inputs:

1. **Substance**: what is being said. The raw content dump. Human-accountable (see the principle above), per document, and the only permitted source of information.
2. **Voice**: who is saying it. A persona, composed from reusable primitives: traits, mechanics, avoid-lists, tone rules.
3. **Form** (optional): what shape the artifact takes. A template. Free-form texts like a blog post need none, because its structure emerges from its content. A performance review needs one, because its structure is imposed from outside.
4. **Frame** (optional): against what standard the substance is interpreted. A calibration document, such as a leveling guideline or a rubric. A frame is not a shape; it is a semantic lens. A template says "the document has these sections"; a frame says "this raw fact counts as evidence of senior scope".

Generation is a pure function: `document = render(substance, persona, template?, frame?)`.


## Get Started

(for more detail, see [using-chiller.md](docs/using-chiller.md))
1. Put your raw material into `input/<PROJECT_NAME>/`
2. Invoke Claude Code at chiller's project root, so it picks up the instructions
3. Say what you are writing, for example 
    - "blog post in plain-professional voice": a free-form text, pick an available persona from `library/personas/`
    - "performance review for a level 3 engineer": a structured document, based on a template and frame you add to `library/` beforehand

## Vocabulary

- **Primitive**: an atomic, reusable style constraint. A trait, a mechanic, an avoid-list, a tone rule.
- **Persona**: a named composition of primitives. The reusable identity of who is speaking.
- **Template**: the imposed structure of a document type.
- **Frame**: an external standard the substance is mapped through.
- **Substance**: the author's raw material, or any human-accountable original work standing in for it. The scarce resource; everything else is machinery around it.


## Browse and customize

The shipped library is a starting set, not the value proposition. 
The point is the four slots the engine reads, and your own assets that you are adding.

- `library/personas/` who is speaking. Two shipped: `plain-professional` for documentation
  and analysis, `self-promoting-author` for arguing that work met a standard.
- `library/primitives/` the rules a persona is built from. Constraints always bind,
  techniques are chosen per document, checks run against the finished draft. A persona is a
  named list of these, which is why two personas can share most of their rules and still
  sound different.
- `library/templates/` the shape a document type has to take. `adr`,
  `feature-documentation` and `design-brief` are templates in daily use.
- `library/frames/` the standard the substance is judged against.

Anything named `example-` demonstrates the format rather than being an asset to rely on.
Frames are example-only by nature, and so is the performance review template: both are
normally supplied by whoever is judging you, so the real ones are yours to bring.

To make your own, copy the closest shipped asset and change what differs; that is easier
than composing from scratch, and it keeps you from reinventing rules that already exist.
Assets added under `library/` are found automatically. If you would rather not keep them
here, a private library elsewhere takes precedence over this one, which is where anything
confidential belongs.


## Core rules

- **Purity.** The renderer may select, arrange, compress, and phrase. It may not invent facts, examples, anecdotes, numbers, or opinions. If it is not in the substance, it does not appear in the document.
- **Gap reports over filler.** When a template or frame demands something the substance cannot supply, the engine does not produce plausible filler. It reports the gap: "the template wants evidence of cross-team impact and the input contains none; go get some or cut the section." This rule is the product. Everything else a plain prompt can approximate.
- **Personas must compose cleanly.** Primitives will conflict ("confident" versus "hedged, diplomatic"). A persona that composes contradictory primitives is invalid and gets flagged, not averaged into mush.


## Licence

MIT. See `LICENSE`. The library is meant to be forked and extended; keep your own substance and any confidential calibration frames in a private library of your own, which takes precedence over this one.
