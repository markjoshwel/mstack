# samples

All of this is Mark's own writing. It is trimmed and the links are taken out,
but no word is changed, typos included. Dates matter: he wrote Title Case
with full stops until early 2023. Write like the later ones.

## a readme opening (sidestepper, 2025)

```markdown
# sota staircase SideStepper

a fast enough .gitignore-respecting large file finder

made for me to find large files in my unity game repositories that wouldn't
fit github's 100mb limit, for when i'd push my repositories to github for
schoolwork submission

rewritten from python to rust, as a reason to learn rust
```

## a readme opening with a warning (tomlantic, 2024)

```markdown
# tomlantic

> [!WARNING]
> tomlantic is at 0.2.1 and currently, only i use it myself. it isn't battle tested,
> so issues may arise.
> if you're willing to run into potential bugs and issues, feel free to use it!

marrying pydantic models and tomlkit documents for data validated,
style-preserving toml files

- [usage](#usage)
  - [installation](#installation)
  - [quickstart](#quickstart)
  - [validators](#validators)
- [api reference](#api-reference)
- [licence](#licence)
```

## steps (tomlantic, 2024)

````markdown
there are three notable methods to use tomlantic with your project:

1. install from pypi

   ```shell
   pip install tomlantic
   ```

2. install from source

   ```shell
   pip install git+https://github.com/markjoshwel/tomlantic
   ```

3. directly include tomlantic.py in your project

   tomlantic is a single file module and is free and unencumbered software released
   into the public domain. so, use it however you please!
   see the [licence](#licence) section for more information.
````

## explaining how it behaves (sidestepper, 2025)

```markdown
it'll find for a `.git` directory in the current or parent directories, if you
want to use this not in the context i usually use this for (which is for git
repositories), pass in `--search-here` to treat the current working directory
as the 'repository root'

it'll then make a `.sotaignore` file that i use in my other tooling scripts,
but if you want it to output external-tool-friendly output to stdout, pass in
`--plumbing` for it to output encountered large files, line-by-line, to stdout
```

## a list with asides (surplus, 2024)

```markdown
the types of queries you can pass in are:

- full-length Plus Codes
  `6PH58QMF+FX`
- shortened Plus Codes / 'local codes'
  `8QMF+FX Singapore`
- latitude and longitude coordinate pairs
  `1.3336875, 103.7749375`
- string queries
  `Wisma Atria`

or, alternatively pass in `-` to read from stdin
```

## saying when not to use it (grassplain, 2024)

```markdown
- **why should i use it?**

  you probably shouldn't, but if you aren't doing anything too fancy and want an argument parser
  that is:

  - a) quick and dirty (see 'why should i NOT use it?')
  - b) ahead-of-time, so parsing starts when code execution starts
```

## headings (2024 and 2025)

```text
sidestepper     quickstart / installing a binary / build it yourself /
                running it / historical changes / licence
reixi           running reixi / using reixi / environment variables /
                configuration file / developing for reixi / licence
surplus docs    as a command line tool / as a python library /
                workflow for python code / workflow for bumping dependencies /
                i've made my changes. what now?
sinsandvirtues  what is this? / cool, i wanna try it out / prerequisites /
                using the script itself
```

## docstrings (tomlantic, 2024)

```python
"""
safely retrieve a toml documents field by it's location. not recommended for general
use due to a lack of type information, but useful when accessing fields
programatically
"""

"""
if handling for errors, handle `KeyError` before `LookupError` as `LookupError` is
the base class for `KeyError`
"""
```

## comments

From sidestepper's `main.rs`, 2025:

```rust
// if we're searching here anywas, return early using the current dir
// else, find the repo dir
// (go through each parent dir until one of them has a .git directory in it)
// are we outputting to stdout for other programs?
// no new changes? return, nothing has been written
```

Typed by him in 2026, to replace an agent's comments in an email template:

```html
<!-- don't enforce page bg, client does it's own thing -->
<!-- card, 560px max -->
<!-- logo, outlook classic only listens to width/height -->
<!-- button, padding goes on the cell since outlook classic ignores it on links. 12 + 20 + 12 = 44px -->
```

## an agent's line, then his

```text
what each client does            ->  client behaviours
what caught us out               ->  heads up!   (or, "things to watch out for")
gave what Gmail Android gave on all 100 colours tried on both
                                 ->  matches gmail android on all 100 colours
the code                         ->  source
laid out by Word, which this page says nothing about
                                 ->  uses ms word to render so that's it's own quirks
```

## commit subjects (2023 to 2025)

```text
cargo: make binary small
nix(develop): add rustup
sidestepper: forego parallelism
    i doubt it'd speed up much, that's an experiment for another time
s+: fix debug statements going to stdout
tomlantic,tests: comply with basedpyright
ci(checks): run .#lint, not .#lint-check
tests: use stdout for everything except errors
s+ow: standardise bridge var name; update checks
sidestepper: better error handling and posix paths
surplus: fix #17 (local codes must be full-length)
ci(qc): do not run if no python files were changed
tomlantic: fmt, typecast toml doc, use model .copy()
s+: defaultable Behaviour and only-exception Results
packaging: min use pydantic 2.1, pyright target 3.9
poetry: pin pydantic and tomlkit to lowest working versions
```
