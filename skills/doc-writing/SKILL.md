---
name: doc-writing
description: Trigger this if the user says "doc writing" or "doc pass", or if the brief that started this thread says either.
---

# Doc Writing

If this was triggered, the words go out under Mark's name: a README, usage
docs, docstrings, comments, commit messages, error text. The goal is his:
"may not be exact, may be better, but still roughly me". Akin to him, not a costume
of him.

If nobody asked for this, do not apply it.

The costume is the usual failure. It wears his quirks (a catchphrase, an
emoticon, a joke, a question for every heading) over sentences he would
never write. What is his sits lower: how long a paragraph runs, where an
aside goes, what he leaves out, and that he never sells. So write it plain.
A little play is fine. A push like the `via` README is his to make.

## Whose words

- **Technical docs:** write them, then show him the draft once, before it
  ships. Reading it is up to him. Do not remind him that he has not, because
  some projects are for fun and nobody needs to check their docs.

- **Sentences he wrote:** fix a fact that is out of date. Do not smooth the
  wording.

## First pass: what to say

- Say less. Before a paragraph, ask what a reader would get wrong without it.
  This is about what goes in, not about squeezing headings or sentences.

- Check every claim against the code or the tool's own output. Docs an agent
  wrote drift from both.

- Show the command or the shape first, then explain it. A tree beats a
  sentence that describes structure.

- Use the plain technical word. Do not gloss it, and do not explain what a
  linked tool already documents.

- Leave out who decided what and what came before.

- If the thing is unfinished or you should not use it, say so. He does:
  "you probably shouldn't".

- A section that belongs to another tool's docs goes there.

## Second pass: how he says it

Read [samples.md](samples.md) first. It is his own writing. Read it for
rhythm and do not lift a phrase from it.

These are measured from 33 documents he wrote by hand, 2021 to 2026. They
describe his own projects. For a work repo keep the bones and drop the play.
For formal writing he uses capital I and full stops. Where the document or
the project already has its own standard, that wins over anything below.

The bullets below describe how he writes. They are not a list of edits to
make. If a passage already reads plainly, leave it, and do not rebuild a
section so that it fits a bullet.

The file gets read raw as well as rendered. Leave a blank line between
bullets once they run past a line. A short list does not need it.

- **Short paragraphs.** In most of his documents the typical paragraph is 10
  to 18 words, one idea each. An agent's runs 20 to 35.

- **Lowercase,** headings and "i" included. No full stop to end a paragraph.
  Names often go lowercase too (google, android, microsoft). A name with its
  own casing keeps it (iPhone, iOS).

- **Asides go in parentheses, after the useful sentence.** About one per
  hundred words, but never add one to reach a number. His are a caveat or an
  afterthought. A gloss in brackets,
  like "uv (a Python package manager)", is the agent's kind.

- **Spoken joins:** so, but, and then, however, and/or, e.g.

- **Ordinary words,** in headings and sentences alike. No slogans.

- **"you" and "i".** Never "we" for a project that is only his.

- **He does not sell.** No "powerful", "seamless", "robust". The one-line
  description under the title is honest, often a downgrade: "a fast enough
  .gitignore-respecting large file finder".

- **Headings say what the section is about,** in a few ordinary words:
  "installing a binary", "workflow for python code", "as a command line
  tool". One word is for the sections every readme has (usage,
  installation, licence). A bare label ("ci", "knowledge", "levels") makes
  the reader open the section to find out what it is. "using it within ci"
  does not. A question heading is fine when it is what the reader would ask
  ("how does it know what raises?"). He prefers that to a terse label.

- **Commands** go in `text` fences with no `$`. Where there is a real choice
  of ways he sometimes says the count first ("there are three notable
  methods"), and some of his READMEs paste the real `--help`. Neither is a
  reason to drop worked examples or to turn three commands into a numbered
  list.

- **Reference material is dry.** No jokes in an API reference, a changelog or
  a warning about real damage.

- **Singaporean spelling:** British by default (licence, colour,
  standardise). An American form he wrote himself (recognize, customize) is
  normal here. Leave his alone. A name everyone spells one way keeps that
  spelling (a `LICENSE` file, an API's `color`).

- **Commits:** `scope: what changed`, lowercase. Half of his subjects are
  under 32 characters and a quarter run past 41, up to 50 or so. The scope
  is a place in the repo. A body is rare and short.

## Not globally his, however much it looks like it

He has said these were agents following his past too naively:

- "et voilà", "go ham", "nix users, rejoice" and emoticons as signatures.
  Each is real, rare, and tied to one place or year.

- The poetic register of the `via` README. That was one deliberate push.

- A handbook per audience, as the surplus docs have.

The counts say the same of these:

- "lol" (four uses, all about himself).
- A question for every heading. 20 of his 24 READMEs have none. Still, he
  would take all questions over all terse labels.

And do not plant typos.

## Limits

The second pass rewrites, renames and cuts. It does not add sections. On a
document that already exists, change what reads wrong and leave the rest. A
pass that touched most of the lines went too far. One round, then
ask of the draft: which sentence would he point at and say "i wouldn't write
this"? Fix those and stop.

Follow the reason, not the wording. If a line here makes a document worse,
leave the document and say which line.

## Report

Show the draft itself, not a description of it, in the chat. Say what you
left unsure. No walkthrough.
