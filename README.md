# pahoc

Lint-style missing stats checks for locale identifiers, implemented in Python with zero dependencies.

Missing stats checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about missing stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/pahoc/releases) and [wiki](https://github.com/tahuq/pahoc/wiki)

## The problem

What goes wrong in practice: fallback chains decide what a user sees when a translation is missing; and separately, script subtags like zh-Hant matter more than region for Chinese.

## Quick start

```sh
python -m pahoc sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.
- Plural rules vary: some languages have six plural forms.

## Setup

```sh
pip install git+https://github.com/tahuq/pahoc
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms.

## Example run

```
[WARN] pahoc locale=1 fallback chains decide what a user sees when a translation i
[WARN] pahoc locale=2 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] pahoc locale=3 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] pahoc locale=4 sorting order depends on locale, not on code point order
[FIXABLE] pahoc locale=5 number formatting swaps comma and period between locales
[OK] pahoc locale=6 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
