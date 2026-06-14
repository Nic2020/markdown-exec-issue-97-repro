# markdown-exec issue #97 minimal reproducer

Reproduces <https://github.com/pawamoy/markdown-exec/issues/97> —
`IndexError` when a `python exec="true"` block and a `:::` mkdocstrings
directive that documents enough symbols coexist on the same page.

## Layout

```
.
├── README.md           ← this file
├── requirements.txt    ← pinned versions
├── mkdocs.yml          ← markdown-exec + mkdocstrings + material
└── docs/
    └── index.md        ← one exec block + ::: tsecon.x13._spec
```

No mock package shipped: the repro pulls `TimeSeriesEconPy==0.0.1.dev2`
from PyPI and points the `:::` directive at its X-13 spec construction
submodule (`tsecon.x13._spec`, 87 top-level symbols, ~5000 LOC of
dataclasses + builder functions). That is the surface that failed in
the upstream project's own docs build; reproducing on a synthetic mock
turned out to be unreliable — pure symbol count alone doesn't trip
the threshold; something specific about the docstring shape of
`tsecon.x13._spec` does. The published PyPI package gives a fixed,
known-failing target.

## Reproduce

```bash
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows:
.venv\Scripts\activate
pip install -r requirements.txt
mkdocs build --strict
```

Expected: build aborts with a traceback ending in

```
File ".../markdown_exec/_internal/processors.py", line 105, in run
  markup: Markup = self.md.htmlStash.rawHtmlBlocks[counter]
IndexError: list index out of range
```

## Confirm it's the combination, not either part

Edit `docs/index.md`:

- Delete the `python exec="true"` block → `mkdocs build --strict` succeeds.
- Replace `::: tsecon.x13._spec` with a single symbol from the same
  module (e.g. `::: tsecon.x13._spec.series`) → `mkdocs build --strict`
  succeeds.
- Replace `::: tsecon.x13._spec` with a smaller sibling submodule
  (e.g. `::: tsecon.x13._result`, 15 symbols, or `::: tsecon.x13._x13`,
  4 symbols) → `mkdocs build --strict` succeeds.

Original bisection (from <https://github.com/pawamoy/markdown-exec/issues/97>):

| `:::` target            | symbols | result |
| ----------------------- | ------- | ------ |
| ._x13                   | 4       | ok     |
| ._result.run            | 1       | ok     |
| ._result                | 15      | ok     |
| ._spec.series           | 1       | ok     |
| ._spec                  | ~87     | crash  |

## Versions tested

- Python 3.12.13 on Windows 11
- `markdown-exec` 1.12.1
- `mkdocstrings` 1.0.4 / `mkdocstrings-python` 2.0.3
- `mkdocs-material` 9.7.6
- `TimeSeriesEconPy` 0.0.1.dev2 (the symbol-rich payload)
