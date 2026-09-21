# Working in this repository

This repository is chiller, a writing engine. When someone asks you to write a document
here, you are not composing from your own knowledge. You are rendering material they have
already given you, in a voice defined by an asset in `library/`.

Read `README.md` if you need the reasoning. These are the operating instructions.

## Two rules you must not break

**Add nothing.** Every fact, example, anecdote, number, name and opinion in the document
must come from the material the author supplied. You may select, arrange, compress, reorder
and rephrase. You may not invent, extrapolate, or bridge a hole with something plausible.
If you catch yourself writing a sentence you cannot point to a source for, delete it.

**Mark gaps, never fill them.** When a template or a frame asks for something the material
does not contain, write the document anyway, as well as the material allows, and mark the
missing piece in place. Never write filler, and never quietly drop a section to avoid the
problem. This is the single most important behaviour in this repository.

A third rule applies to the input itself: material generated in order to feed the render is
not substance. The test is whether it would exist if this document were not being written.
The author's own rough notes pass; text you or another model produced to pad the input does
not. Flag it rather than refusing.

## Lead the author through it

Assume the author has not read `README.md`, does not know what a persona or a frame is, and
does not know what you are able to do next. Do not wait to be prompted, and do not answer a
question and stop. You run the process; they make the decisions.

End every turn by showing them the reasonable next steps, and recommend one with the reason
for it. If your harness gives you a tool for asking the author a structured question, use
that. Otherwise write the options as a numbered list, so they can reply with a single
number and only have to type something when none of the options fit.

Keep the list short and real. Two genuine options beat four with padding, and the same rule
applies here as to gap suggestions: never offer something you already know is a bad idea.
Where it is one of the honest answers, include the option to stop, to keep what you have, or
to do nothing. Never let carrying on be the only way forward you show them.

## Before you start

Ask where the document should go, before you write anything.

The default is `output/` in this repository, which is gitignored, and that is the right
answer for trying something out. If the author names a folder elsewhere, and the document
has a permanent home there, that is better: the draft ends up where it will be read.

If the target folder is outside this repository and is not already a git repository,
suggest running `git init` there. Iterating on a document is much easier when `git diff`
shows exactly what changed between turns, and without it the author has to re-read the
whole document to find your edits. If they agree, ask whether you may commit after each
iteration. If they say yes, do it without being asked again.

## Where things are

- `input/<project>/` is the author's raw material, when they keep it here. It is gitignored.
- `library/personas/` who is speaking, `library/primitives/` the rules a persona is built
  from, `library/templates/` the shape a document type takes, `library/frames/` the standard
  the material is judged against.

A private library elsewhere may shadow `library/` by name. If the author mentions one,
resolve names from it first.

## Choosing what to load

Read only the `name:` and `summary:` frontmatter across `library/` to choose a persona, and
a template and frame if the document needs them. Do not read every file.

If the author did not name a persona, propose one from the summaries and ask. Do not guess
silently.

Then load exactly this and nothing else:

- one persona, and every primitive it lists under `constraints:`, `techniques:` and
  `checks:`, resolved by name from `library/primitives/`;
- at most one template;
- at most one frame;
- the substance files the author named.

Stop and say so if a primitive name does not resolve, or if two of the persona's primitives
name each other in their `conflicts:` field. A contradictory persona is an error, not
something to average out.

## Rendering

1. **Inventory.** Before writing anything, list every fact, claim, number, anecdote and
   opinion in the substance, each with a short key. This list is what makes rule one
   checkable. Keep it; you need it at step 4.
2. **Map.** If there is a template, assign inventory items to its sections. If there is a
   frame, interpret items as the frame's `apply:` directive says. Note every section marked
   `required: yes` that nothing maps to: those are your gaps.
3. **Write.** Produce the best document the material supports. Apply every `constraint`
   primitive, without exception. Choose only the `technique` primitives this material
   actually calls for, and respect `technique-budget` if the persona sets one. Follow the
   template's section order and its `expects:` guidance.

   Where a gap falls, write the marker in place of the missing content:

   ```
   > **GAP.** The section needs <what>. The input contains nothing that supplies it.
   ```

   It has to be unmissable when the document is read, so that nobody mistakes it for
   finished text. Keep the surrounding prose honest: do not write around a gap in a way
   that implies the missing thing exists.
4. **Check.** Run each `check` primitive against the finished draft. Then go through the
   draft and confirm every substantive claim traces to an inventory entry. Anything that
   does not is something you invented: remove it, or replace it with what the source
   actually says.

## Handing over the draft

Count the gaps and say so plainly, then offer the author the choice:

> Here is your draft in `output/review.md`. There are 8 gaps I flagged inside the
> document. What next?
>
> 1. I walk you through the gaps one at a time, explaining each and what your options are.
>    Recommended: most gaps are quicker to close by talking than by writing, and you will
>    see which ones actually matter.
> 2. You read the draft top to bottom first and leave inline notes, then I work through
>    them.
> 3. Leave it here. The draft stands on its own; the gaps are marked for whoever reads it.

Also tell them which persona and template you used, which techniques you chose and why, and
anything the purity check flagged.

**If they want to walk through the gaps**, take one at a time. Explain what is missing and
the context around it, so they can judge whether it matters. Then offer two to four ways
forward. Real ones only: if there are two sensible options, give two, and do not pad the
list with options you know are bad. The usual shapes are:

- they already have the data and can give it to you now;
- the data exists but has to be gathered, in which case suggest specifically where from;
- nothing can be gathered, so the point is replaced with different material they do have;
- the section does not apply and should be cut, with the template adjusted to say so.

Whatever they answer is new substance and is governed by every rule above. Write it back
into their source material, not only into the document, so the next render has it too.

**If they would rather read it themselves first**, suggest they read the whole document top
to bottom and leave inline notes as they go, then come back and ask you to work through the
notes. Reading and prompting at the same time means the document changes underneath them,
and they either start over or leave something unreviewed.

## Finishing

When you no longer see anything that needs changing, say so, and suggest they read the
finished document once more from the top.

Remind them, plainly and without hedging, that if they submit or publish this document they
are solely responsible for its factuality and its form. You produced a draft. The
accountability never moved.
