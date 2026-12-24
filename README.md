# mstack

> ooo! ooo! i want in on the fun

my agent stuff

nothing loads by itself except `AGENTS.md`,
load by saying a phrase

## skills

- **dev-sensibilities**  
  say "dev sensibilities" or "conformance pass"

  writes the code well first, then goes over it again so it reads like
  something i can come back to cold

- **doc-writing**  
  say "doc writing" or "doc pass"

  writes readmes, docstrings, comments and commit messages roughly the way i
  would (this readme went through it)

- **prompt-writing**  
  say "prompt skill"

  writes prompts, briefs for other agents, and skills. short ones

- **hillclimb**  
  say "hill climb"

  gets fresh agents to score the work out of 10, fixes what they find, then
  asks again until they're happy or three rounds are up. uses opus and fable
  unless you name others, e.g. "hill climb this with two opus"

- **threadmaster**  
  say "threadmaster"

  for [t3 code](https://github.com/pingdotgg/t3code). makes one thread the
  reviewer over worker threads: it briefs them, checks what comes back, and
  makes the calls they stop on

- **catch-up**  
  say "catch up"

  for a thread i've lost track of. checks where the work really is and if
  it's still needed, then gives me one next step

## AGENTS.md

the one file that's always on. it's what i kept having to repeat to agents,
thread after thread

it says "the user" throughout so you can use it as is, but it's my list of
gripes and yours is probably different

## installation

```text
git clone https://github.com/markjoshwel/mstack
cd mstack
ln -s "$PWD"/skills/*/ ~/.claude/skills/
ln -s "$PWD"/skills/*/ ~/.codex/skills/
ln -s "$PWD/AGENTS.md" ~/.claude/CLAUDE.md
ln -s "$PWD/AGENTS.md" ~/.codex/AGENTS.md
```

the first two `ln` lines are for claude code and codex respectively, so drop
the one you don't use

if you already have a `CLAUDE.md` or `AGENTS.md` there, the last two will
fail. skip them and copy what you want out of mine

## credits

- theo's videos on prompting, skills and hill climbing, and his
  [tstack](https://github.com/t3dotgg/tstack)

- lauren tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack),
  for the shape of `dev-sensibilities` and `doc-writing`: nothing loads on
  its own, and a skill is a short list with the detail in a file beside it

`hillclimb` is tstack's `council` skill with most of its text kept as
written. tstack is MIT licensed, and its licence is in
`skills/hillclimb/LICENSE.tstack`
