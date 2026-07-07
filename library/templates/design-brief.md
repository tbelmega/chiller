---
name: design-brief
summary: A handoff that asks a designer for a feature, stating the need without prescribing the interface.
---
The document that starts design work. Product or engineering writes it to ask a designer
for a feature.

Three rules govern the whole document, not any one section.

**Describe the need, never the interface.** Say what people have to accomplish and what
information is in play. Do not specify layout, navigation, which components to use, visual
style, or how an interaction should work, unless someone has genuinely already decided it
and can say why. If a requirement reads like an interface decision, restate it as the need
underneath. Anything that still implies an interface is accidental, and the designer
should push back on it.

**It has to stand on its own.** Assume the designer cannot read your code, your other
documents, or your issue tracker. Everything they need is in this file or it does not
reach them. A reference to a deeper document is fine for background; it is not a
substitute for saying the thing.

**Make the constraints explicit.** The ones that quietly shape a design are trust,
permissions, auditability, safety, cost, speed, and consistency with what already exists.
A constraint the designer learns late is a redesign.

Where the input does not settle something, report the gap. A brief that guesses at a user
need produces a design for a user who does not exist.

## Section: Problem and goal
- required: yes
- expects: why this exists and the outcome wanted, in two to four sentences; the outcome, not the interface

## Section: Who this is for
- required: yes
- expects: the roles involved, how expert they are, and the judgement they are expected to exercise; what job they are hiring this feature to do

## Section: What people need to do
- required: yes
- expects: the tasks, grouped by workflow rather than by screen; for each, the information needed while doing it, the actions taken, and the review steps or failure cases; if knowing a case exists would change the shape of the main flow, it belongs here rather than in the state checklist

## Section: Things the design has to understand
- required: yes
- expects: the concepts and objects involved, with who owns each one, how long it lives, whether it can be changed or deleted, and how it relates to the others

## Section: Constraints
- required: yes
- expects: trust, permissions, auditability, safety, cost, speed, and consistency limits that shape what can be designed; explicitly not interface direction

## Section: Data and permissions
- required: no
- expects: what data is available to show, who is allowed to see and do what, and a checklist naming the states that must exist, such as empty, loading, failed, and not permitted

## Section: First cut at the pieces
- required: no
- expects: a starting vocabulary for discussion, marked as challengeable; the designer may merge, split, rename, or replace these, and this is not a commitment

## Section: Out of scope
- required: no
- expects: what this deliberately does not cover now, later possibilities that must not distort the current design, and decisions still open that should be designed for rather than around

## Section: Acceptance criteria
- required: no
- expects: the observable outcomes the feature has to satisfy, written so someone can check them

## Section: Decisions handed to the designer
- required: no
- expects: choices deliberately delegated because they affect what the product means or how the workflow is structured; not ordinary interface choices, which are the designer's anyway, and not a bucket for unresolved work
