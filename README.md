# hewin

hewin validates locale identifiers for locale diff and reports problems in a stable, sortable format.

Locale diff checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/pa-li/releases) and [wiki](https://github.com/tahuq/pa-li/wiki)

## The problem

What goes wrong in practice: sorting order depends on locale, not on code point order; and separately, script subtags like zh-Hant matter more than region for Chinese.

## Setup

```sh
pip install git+https://github.com/tahuq/pa-li
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hewin sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Number formatting swaps comma and period between locales.
- Plural rules vary: some languages have six plural forms.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms.

## Example run

```
[WARN] hewin locale=1 sorting order depends on locale, not on code point order
[OK] hewin locale=2 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] hewin locale=3 fallback chains decide what a user sees when a translation i
[WARN] hewin locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hewin only handles locale diff for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
