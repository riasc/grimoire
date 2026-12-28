## Language and idioms

Python <3.11 — set the floor this project actually supports>. Type hints on every
public function; `mypy`/`pyright` clean if configured.

- Prefer the standard library. `pathlib` over `os.path`, `dataclasses` over
  hand-written `__init__`, `enum` over string constants, `functools.lru_cache`
  over a bespoke cache.
- Helper functions and attributes are named plainly. No leading-underscore
  prefix to mark something "private".
- Exceptions over sentinel returns. Never a bare `except:`; catch the specific
  class and let the rest propagate.
- No mutable default arguments.
- f-strings for formatting; `%` and `.format` only where a logger requires them.
- Dependencies are pinned exactly where the project's correctness depends on the
  version, and the pin carries a comment saying why.
- Tests exercise real code paths. A stub standing in for the thing under test is
  not coverage.

<Add the project's own choices here: the framework it commits to, the facilities
it has ruled out, the layout convention. Delete whatever does not apply — this
file is yours once copied.>
