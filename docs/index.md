# markdown-exec issue 97 reproducer

This page contains one executed Python block at the top and one
`mkdocstrings` directive at the bottom that documents the 87 top-level
symbols of `tsecon.x13._spec` (TimeSeriesEconPy's X-13 spec
construction surface — pinned to `0.0.1.dev2` on PyPI).

Either alone builds clean; the combination triggers
`IndexError: list index out of range` in
`markdown_exec/_internal/processors.py:105`.

## Executed block

```python exec="true" source="material-block"
print("hello from the exec block")
```

## Documented module

::: tsecon.x13._spec
