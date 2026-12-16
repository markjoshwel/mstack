---
name: dev-sensibilities
description: Trigger this if the user says "dev sensibilities" or "conformance pass", or if the brief that started this thread says either.
---

# Dev Sensibilities

Code an agent wrote is a draft until it reads like something Mark can come
back to cold.

If nobody asked for this, do not apply it.

It runs as two passes, so that the second does not get in the way of the
first.

## First pass: write it well

Write the best code you can, the way the language is usually written. Hold
only these while you do:

- **Does it need to exist.** Before improving a module, setting, option or
  test, ask if it would be missed. If not, say so and propose removing it.
  Propose, do not delete: he may keep it once it is explained.

- **Small, and still good.** "smallest and cleanest/most readable it can be x
  as correct as it can be". An edge case may be refused. Reach for a library
  before handling cases by hand, and look up what people use today, because
  your training data may be old.

- **Build what was asked.** Something more you think he needs is one line in
  your report, not code.

- **Nothing assumed.** A guess stays labelled as a guess. Never write that he
  decided or agreed to something unless he said it.

- **Checkable.** Typed, with one command that passes or fails. A rule you are
  about to write down a second time should become a check.

## Second pass: make it read

Same code, same behaviour. This pass is about how it looks, because code can
be correct and still be something he does not want to read.

The test is his: "if i ever come back and forget, i just read the source
code that explains itself, and then i work on it". Can he?

- **Bodies in paragraphs.** One step per group of lines, a blank line
  between. `try`, `except` and the final `return` stand apart. A function of
  a few lines stays as it is.

- **Names say what the thing is.** Verbose and clear over short: `current_key`,
  not `cu_key`. Name a function for what it does, with the verb most
  developers would write: `set_toml_field`, `find_large_files`. A coined verb,
  or a name that reads as a thing, leaves him asking what the call does. A
  name he would have to ask about is wrong. Use a name the project already
  has before making one up.

- **Comments say why.** Lowercase, a fact and its reason: a constraint, a
  quirk of something outside, a thing the code cannot show. A reason you
  cannot confirm is not a comment. Do not add comments to decorate. Leave out
  who picked it, the date and what it was before, and take those out where
  you find them. To the next person reading the code, that is a diary.

- **A docstring says what the type cannot.** The range, the unit, the
  condition, the trap. A small obvious function needs none.

- **A failure you expect is a value.** Raising is for bugs and bad setup. An
  error message says where it came from and what to do next.

- **A closed set is an enum,** and a switch over it ends in a default that
  fails or logs.

- **A file reads in one order:** header, imports, constants, errors, data,
  functions, entry point last.

- **Repeated logic may stay.** Do not add a layer, an interface or a helper
  to remove it. Do make the form the same across the file.

- **Singaporean spelling** in names: British by default (`colour`,
  `initialise`), unless the context has its own standard: an API, a file
  name everyone expects, the project's existing names.

Read [samples.md](samples.md), his own code, for how this looks. For Python,
read [python.md](python.md) too.

## Limits

The second pass may rename, regroup, reorder, reword, annotate and cut dead
lines. It may not add features, tests, abstractions or handling, and it may
not change what a user sees. Where a rule above asks for one of those (a
missing default, a better error message, a branch to remove), propose it in
the report. One round, then stop.

Skip what the project's own checks already hold (formatter, type checker,
docstring and exception checkers). Run them.

Follow the reason, not the wording. Every rule here has a size below which it
stops applying. If one makes this code worse, leave the code and say which.

## Report

Short. Show a snippet of the code after the pass, since he judges by reading
it. Then: what you cut or propose cutting, anything you left against a rule
and why, and what you did not check. List any bug you found. Finding one is
not leave to fix it.
