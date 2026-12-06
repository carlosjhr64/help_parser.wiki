# Options and Access

## Reading options

```ruby
OPTIONS.verbose    #=> true, or nil
OPTIONS.verbose?   #=> true when given, else false
OPTIONS['verbose']
OPTIONS[0]         #=> program name
OPTIONS[1]         #=> first positional argument
OPTIONS.to_h
```

Hash keys are strings for flags and
named variables, and integers starting
at `0` for positional arguments (`0` is
the program name, `1` is the first
argument, and so on). `OPTIONS[:verbose]`
is `nil`, not the flag value.

Method access works for any flag name
that is a valid Ruby method name, which
is why long flags in help sections are
single words (`\w+`). Hash access works
for any parsed key, such as
`OPTIONS['no-color']` when parsing
without a `Usage:` section or
validation. `OPTIONS.foo?` asks whether
the flag was given. `OPTIONS.to_h`
returns the whole parsed hash, with
positional arguments and flags together.

You can also write `OPTIONS[key] =
value`, but that is for the program's
own use, not for parsing.

## Built-in flags

Four flags have built-in behavior:

- `-v`, `--version` — print the version
  and quit, exit 0, whenever a non-nil
  `version` is passed (checked before
  help parsing).
- `-h`, `--help` — print the help text
  and quit, exit 0, whenever a non-nil
  `help` is passed.
- `--verbose` — set `$VERBOSE` to true.
- `--debug` — set `$DEBUG` to true.

None of these require a help section to
work when `help` is `nil` or has no
`Usage:` section. When a `Usage:`
section is present, `--verbose` and
`--debug` must still be listed in a flag
section to pass usage matching.
`--verbose` and `--debug` are only set
to true, never cleared, and only when
the flag was given bare.

## Short and long synonyms

Short flags can be bundled: `-abc`
parses the same as `-a -b -c`.

A short flag and its long form are the
same option. Giving either one fills in
the other: `-a` sets both `a` and `all`,
and `--all=n` sets both. Giving both
at once is an error, `Redundant`,
exit 64.

A bare long flag with a default takes
that default, as in `--limit` giving
`limit` the value `10`, while
`--limit=5` gives `5`.

## Repeated keys

Repeated keys are not allowed, strict
by design. A repeated key in the help
text is an error, a re-definition. On
the command line, giving the same flag
twice is an error too: `Duplicate key`,
exit 64 for a command line duplicate,
exit 78 for a help duplicate.

## Clumps

See [[Help Text|Help-Text]] for the
three clump sections. Exclusive allows
at most one flag from the group,
inclusive requires either none or all,
and conditional requires all when the
first is given. Violations are usage
errors, exit 64, naming the group, as
in `Exclusive keys:  hot cold`.
