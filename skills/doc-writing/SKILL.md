---
name: doc-writing
description: Trigger this if the user says "doc writing" or "doc pass", or if the brief that started this thread says either.
---

# Doc Writing

If this was triggered, the words are for people to read: a README, usage docs,
docstrings, comments, commit messages, error text. Write them in the style of
[samples.md](samples.md), and roughly is enough.

If nobody asked for this, do not apply it.

The usual failure is an impression of the samples: a catchphrase, an emoticon,
a joke or a question for every heading, over sentences their author would never
write. The style sits lower than that. It is how long a paragraph runs, where
an aside goes, what is left out, and that it never sells. So write it plain. A
little play is fine.

## Whose words

- **Technical docs:** write them, then show the user the draft before it ships.

- **Sentences the user wrote:** fix a fact that is out of date. Do not smooth
  the wording.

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

- If the thing is unfinished or not worth using, say so.

- A section that belongs to another tool's docs goes there.

## Second pass: how to say it

Read [samples.md](samples.md) first. Read it for rhythm and do not lift a
phrase from it.

The points below suit a personal project. For a work repo keep the bones and
drop the play. Formal writing takes a capital I and full stops. Where the
document or the project already has its own standard, that wins.

They describe a style. They are not a list of edits to make. If a passage
already reads plainly, leave it, and do not rebuild a section so that it fits
a bullet.

The file gets read raw as well as rendered. Leave a blank line between
bullets once they run past a line. A short list does not need it.

- **Short paragraphs.** Typically 10 to 18 words, one idea each.

- **Lowercase,** headings and "i" included. No full stop to end a paragraph.
  Names often go lowercase too (google, android, microsoft). A name with its
  own casing keeps it (iPhone, iOS).

- **Asides go in parentheses, after the useful sentence.** A caveat or an
  afterthought, not a gloss like "uv (a Python package manager)". Do not add
  one for its own sake.

- **Spoken joins:** so, but, and then, however, and/or, e.g. Let a sentence
  run on through them. Chopped into short ones, it reads like a manual.

- **Ordinary words,** in headings and sentences alike. No slogans.

- **"you" and "i".** Never "we" for a project one person made.

- **No selling.** No "powerful", "seamless", "robust". The one-line
  description under the title is honest, often a downgrade: "a fast enough
  .gitignore-respecting large file finder".

- **Headings say what the section is about,** in a few ordinary words:
  "installing a binary", "workflow for python code", "as a command line
  tool". One word is for the sections every readme has (usage,
  installation, licence). A bare label ("ci", "knowledge", "levels") makes
  the reader open the section to find out what it is. "using it within ci"
  does not. A question the reader would ask ("how does it know what
  raises?") beats a terse label, but not every heading should be one.

- **Commands** go in `text` fences with no `$`. Pasting the real `--help` is
  fine. Keep worked examples, and do not turn three commands into a numbered
  list.

- **Reference material is dry.** No jokes in an API reference, a changelog or
  a warning about real damage.

- **Singaporean spelling:** British by default (licence, colour,
  standardise). Leave an American form the user wrote (recognize, customize).
  A name everyone spells one way keeps that spelling (a `LICENSE` file, an
  API's `color`).

- **Commits:** `scope: what changed`, lowercase, mostly under 40 characters.
  The scope is a place in the repo. A body is rare and short.

- **No planted typos.** The ones in the samples are accidents.

## Limits

The second pass rewrites, renames and cuts. It does not add sections. On a
document that already exists, change what reads wrong and leave the rest. A
pass that touched most of the lines went too far. One round, then find the
sentence that sounds least like the samples. Fix that kind and stop.

Follow the reason, not the wording. If a line here makes a document worse,
leave the document and say which line.

## Report

Show the draft itself, not a description of it, in the chat. Say what you
left unsure. No walkthrough.
