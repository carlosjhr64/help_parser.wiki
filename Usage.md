# Usage

A usage line is one way to call the
program. HelpParser tries each line in
order, and the first line that matches
the whole command line wins. If none
matches, it reports either an
unrecognized flag or a usage error.

## Tokens

```text
Usage:
  catalog [:options+] [<title>]
  catalog [:options+] <titles=WORD>+
```

- The program name, and any other
  literal word, must match a positional
  argument exactly.
- `<title>` is one positional argument.
  `<titles=WORD>` is one positional
  argument that must match the `WORD`
  type. `<titles=WORD>+` is one or more
  positional arguments, collected into
  an array.
- `:options` is a flag group, defined
  by a section of that name. It matches
  one flag from the group. `:options+`
  matches one or more flags from the
  group, in a row. `[:options+]` makes
  the whole group optional.
- `[...]` is optional. A token inside
  brackets may be present or absent.
- A flag written directly in a usage
  line, such as `--limit`, is not an
  accepted usage token. Use a flag group
  instead. That is a validation error
  on `-h --help`, exit 78.

## How matching works

Arguments are matched in order. A
variable only matches a positional
argument, and a flag group only matches
a flag. A `+` variable is greedy: it
takes every positional argument that
follows, so it is only useful as the
last token of a usage line.

## Stopping at `--`

HelpParser stops processing at `--`,
and a lone `-` does the same. `ARGV`
is left intact, and it is up to the
programmer to decide what to do with
the arguments after `--`.

## When nothing matches

If a flag in the command line is not
defined anywhere in the help text, the
error names it, as in `Unrecognized:
bogus`. Otherwise the error is `Please
match usage.`, exit 64. The help text
is what sets which of those applies:
with no `Usage:` section there is no
usage matching, and so no such check.
