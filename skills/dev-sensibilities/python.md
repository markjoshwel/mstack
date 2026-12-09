# python

Read [samples.md](samples.md) before writing yours. It is his own code.
Loosely: "extrapolate my coding stylography loosely rather than naively
follow to a tee".

His rules, said outright:

- `path.joinpath("a/b/c")` with one string. Never `path / "a" / "b"`.

- [mares](https://pypi.org/project/mares/) for results, if the code
  needs one. The `map`, `bind` and `wrap` methods are optional.

- Fully typed, and the strict type checker passes. An ignore is fine where
  the code stays readable.

- One CLI per project that runs every task, checks included.

- The current stack, looked up: today that is uv, ruff and a strict checker.

- Ask about the licence. Do not assume one.

In some repos, not all. Follow what the repo does:

- Docstrings in the meadow docstring format where a docstring exists.
  `meadoc check` holds it.

- Generic standard library names carry their module:
  `from time import monotonic as time_monotonic`.

From his hand-written code. He has not stated these, so weigh them lighter:

- `from x import y`, hardly ever `import x`.

- With `joinpath`, a part held in a variable goes into one f-string.

- Constants are `Final[...]`. A local is annotated when the right-hand side
  does not show its type.

- A program with many options parses them once into one typed value,
  `Behaviour`, and passes it down. A tiny CLI just reads `argv`.

- The result goes to stdout and everything else to stderr. The entry point
  returns the exit code.

- Small programs stay in one file with few dependencies.
