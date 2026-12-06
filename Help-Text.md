# Help Text

The help text is the specification.
It is made of sections, each headed by
a capitalized word of at least two
characters ending in a colon, such as
`Usage:` or `Options:`, with indented
lines under it. A line at column 0 that
is not a section header is a note, and
is ignored. That is how the help text
is documented: write any notes you like
as long as they do not start with a
space or a `Keyword:`.

A line starting with `#` at column 0,
after a section has started, stops
parsing. Everything after it is ignored.

## Sections

The reserved section names are `Usage:`,
`Types:`, `Exclusive:`, `Inclusive:`,
and `Conditional:`. Any other section
name, such as `Options:`, defines a
group of flags. A group is referred to
from a usage line as `:options`.

A section with no indented lines under
it is an error, and a section that is
never referred to from a usage line is
an error, when the help text is
validated. See
[[Validation and Exit Codes|Validation-and-Exit-Codes]].

## Option lines

Each option line is indented and holds
one flag definition, with an optional
comment after a real tab character
(shown as `\t` below):

```text
Options:
  -v --version \t Give version and quit
  -h --help    \t Give help and quit
  --verbose    \t Set $VERBOSE true
  -a --all=YN y \t Short, long, typed, and defaulted
  --limit=NUMBER    \t Typed
  --limit=NUMBER 10 \t Typed and defaulted
```

The forms are (commas between parts are
optional, e.g. `-v, --version`):

- `-s` — a short flag, one letter.
- `--long` — a long flag, one word.
- `--long default` — a long flag with a
  default when given bare.
- `-s --long` — short and long synonyms.
- `-s --long default` — short/long
  synonyms with an untyped default.
- `--long=TYPE` — a typed long flag.
- `--long=TYPE default` — typed, with
  a default for when the flag is given
  bare.
- `-s --long=TYPE default` — a typed
  short/long pair, which needs a
  default. A short flag cannot take a
  value, so `-a` on a typed `--all=YN`
  would have nothing to check against
  without one. The default makes `-a`
  useful, expanding to the default value.

Long flag names in option sections are
single words (`\w+`). Method access is
the reason: flags become methods, and
Ruby method names do not allow `-`.
Validation rejects hyphenated flags in
`Options:`, though hash access still
works (e.g. `OPTIONS['no-color']`) when
parsing without a `Usage:` section or
validation.

A valued long flag takes its value
with `=`, as in `--limit=5`. A space
form, `--limit 5`, makes `5` a
positional argument instead.

## Usage lines

Usage lines are also indented, under
`Usage:`. Each line is one way to call
the program, starting with the program
name. See [[Usage|Usage]].

## Types lines

Each line names a type and a regex,
between slashes:

```text
Types:
  WORD   /^[A-Za-z]+$/
  NUMBER /^\d+$/
  YN     /^[YNyn]$/
```

See [[Types and Converters|Types-and-Converters]].

## Clump lines

`Exclusive:`, `Inclusive:`, and
`Conditional:` each hold lines of two
or more flag names, separated by spaces:

```text
Exclusive:
  hot cold
Inclusive:
  flour water
Conditional:
  preheat bake serve
```

Exclusive means at most one of the
flags may be given. Inclusive means
either none of them, or all of them.
Conditional means if the first is
given, all of them must be given.
