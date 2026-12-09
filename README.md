# mstack

Agent skills I use, and the `AGENTS.md` I give every agent. They work in Claude Code and Codex. `hillclimb` uses
[T3 Code](https://github.com/pingdotgg/t3code) delegates when they are
available and falls back to the harness's own subagents when they are not.
`threadmaster` is for T3 Code, where one thread can start and message others.

| Skill | Say | What it does |
|---|---|---|
| `prompt-writing` | "prompt skill" | Writes prompts, subagent briefs, and skills that say the outcome, the proof, and the edges. |
| `hillclimb` | "hill climb" | Improves something against a score in a loop: a program or a panel of judges, a bar, a budget, a stop. |
| `threadmaster` | "threadmaster" | Makes a thread the reviewer over worker threads: it briefs them, checks what comes back, and makes the calls they stop on. |
| `dev-sensibilities` | "dev sensibilities" | Writes code well first, then passes over it so it reads like code I would keep. |
| `doc-writing` | "doc writing" | Writes docs, comments and commit messages the way I would, without the costume. |

Each loads only when you say the phrase. `AGENTS.md` is the one file that is
always on: what I kept having to repeat, in about forty lines.

## Install

```bash
git clone https://github.com/markjoshwel/mstack
cd mstack
ln -s "$PWD"/skills/*/ ~/.claude/skills/  # Claude Code
ln -s "$PWD"/skills/*/ ~/.codex/skills/   # Codex
ln -s "$PWD/AGENTS.md" ~/.claude/CLAUDE.md
ln -s "$PWD/AGENTS.md" ~/.codex/AGENTS.md
```

## Delegates

`hillclimb` uses the delegates you name in the request: "hill climb this with
one Opus and one Fable". To set a default panel, put it in your `CLAUDE.md` or
`AGENTS.md`. With neither, it uses Opus and Fable. It stops after three
rounds unless you give another number.

## Credit

Based on Theo's videos on prompting, skills, and hill climbing, and on his
[tstack](https://github.com/t3dotgg/tstack) skills. `dev-sensibilities` and
`doc-writing` take their shape from Lauren Tan's
[pstack](https://github.com/cursor/plugins/tree/main/pstack): nothing loads
on its own, and a skill is a short list with the detail in a file beside it.

`hillclimb` is tstack's `council` skill with most of its text kept as
written. The changes: any number of delegates from any providers, and a
score bar to climb to. tstack is MIT licensed; its license is in
`skills/hillclimb/LICENSE.tstack`.
