# Using chiller

How to get a usable document out of the engine, and how to iterate on it. This is the
practical companion to the founding brief in the repository README.

## What it does, and does not do

Chiller turns raw material you already have into a finished document in a defined voice
and, where one applies, a defined shape.

For free-form text it will:
- turn your input into a coherent narrative;
- select what is worth keeping, drop the rest, and put what survives in the order that carries the point;
- speak in the vocabulary, mood, and character of the persona you pick.

When composing a templated document, it will select the best pieces of content from your input to support the structure.
For example, when writing a performance review Chiller will:

- turn your notes into evidenced stories, structured as Situation, Task, Action, Result;
- select the strongest material for each criterion your provided frame evaluates against;
- align the narrative with that framework's vocabulary without pasting its sentences;
- tell you where the gaps are, and press you for the data that would close them.

It will not:

- **Gather data, research, add its opinion.** You still own gathering original, factual content.
- **Make anything up.** The engine is constrained to the information you provide. When a
  document needs something your input does not contain, it reports the gap instead of
  writing plausible filler.
- **Take accountability.** Chiller saves hours of assembly work and gets you most of the
  way. Finalizing and verifying the document is yours. **Review the output word by word
  before you submit it.**

## Running a render

This expands on Get Started in the README rather than replacing it. Work inside this
repository first; move to your own project once you are doing this regularly.

### Working inside this repository

1. Put your raw material in `input/<project-name>/`. Both `input/` and `output/` are
   gitignored here, so personal notes and drafts stay out of version control.
2. **Verify that your agent actually picked up the instructions**; harnesses differ in
   where they look. Claude Code is a safe choice because it discovers `CLAUDE.md`
   recursively across folders.
3. Pick a capable model. This is long-context judgement work, and a small model produces
   visibly worse documents.
4. Say what you are writing. A free-form text needs only a persona: "blog post in
   plain-professional voice". A structured document also needs a template, and a frame if
   it is judged against a standard: "performance review for a level 3 engineer".
5. If the document needs a template or a frame that is not shipped, add it under `library/`
   before you start. A frame you are evaluated against is usually confidential, so read
   the last section of this page before you put one anywhere.
6. Read the draft, then iterate.

### Working where the document belongs

Most documents already have a home. A decision record belongs in the repository whose
architecture it describes. A blog post belongs wherever you keep your posts. A performance
review belongs with the notes you have been collecting all year. Once you know where a
document lives, author it from there: the draft lands where it will be read, and the
substance sits next to the work it came from.

The render then reads substance from wherever you are, and resolves personas, templates,
and frames from the chiller library plus any private library of your own.

Starting inside this repository is the easy on-ramp, and moving later is fine. Move
deliberately, though: `input/` and `output/` here are gitignored, so nothing you leave in
them is versioned or backed up by this repository. A weekend of notes in `input/` has no
history and no second copy. Wherever you move it, pick a home that has a backup of its
own, whether that is git, a synced folder, or anything else you already trust.

How a project should declare its dependency on chiller, and keep it up to date, is not
settled yet. For now it means keeping the clone somewhere your agent can read and telling
it where.

## Iterating on your text

Three techniques work well.

**Ask to be interviewed about the gaps.** The engine raises the open points one at a time
and folds your answers back into the document. This is the highest-value pass for structured, 
template-driven documents, because gaps tend to be a missing outcome or a missing reason - the meat of your argument.

**Annotate the whole draft, then hand it back.** Read the file top to bottom, leaving
inline comments as you go, and only then tell the agent to act on your annotations. Then
re-read the updated document in full.

**Commit before every iteration.** That way `git diff` shows exactly what the agent
changed, which is far faster than re-reading the whole document to find out. If your
output file is normally ignored, un-ignore it only after you have confirmed there is no
remote you could accidentally push a personal document to.

One technique reliably fails: reading the draft from the top and prompting the agent each
time you hit something that needs changing. That rewrites the document while you are
trying to read it, so you either start over at the top each time or leave a change
unreviewed.

## Keeping private material private

The engine and this library are public. Your substance and your employer's frames are not.
Keep them in a separate private library or in your own project, and keep `input/` and
`output/` out of any repository that has a public remote. In this repository both are
already gitignored, but that protects you only here: the moment you copy a frame or a set
of notes somewhere else, the protection does not travel with it.
