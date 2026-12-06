# Validation and Exit Codes

## When validation runs

By default, the help text is assumed
correct. HelpParser does not run its
help-text checks on a normal run, which
keeps the run fast. It is up to the
developer to ensure a correct help text.

Validation runs when both `-h` and
`--help` are given together. Then the
help text is checked, and only if it
passes is the help printed, exit 0.
A single `-h` or `--help` prints the
help without validating it.

## What validation checks

- Every usage token is a literal, a
  variable, or a flag group. A flag
  written directly, such as `--limit`,
  is `Unrecognized usage token`.
- Usage brackets are balanced.
- Every flag group in a usage line
  names a section that exists.
- Every section is referred to from a
  usage line, and has at least one line.
- Flags are unique, and words in a
  usage line are unique.
- Clump entries name defined flags,
  with no duplicates inside a group.
- A variable is used consistently, as
  a single or as a `+`, and with one
  type.
- Every type used is defined, and
  every type defined is used.
- Defaults match their type.

For example, a help text with the
reversed pair `--count -c` in its
`Options:` section gives, on
`-h --help`:

```text
Unrecognized option spec:  --count -c
```

exit 78, with the error on stderr.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Version or help printed, or a
  successful run. |
| 1 | A generic parser exception. |
| 64 | Usage error: the command line does
  not match usage, a flag is
  unrecognized or redundant, a typed
  value does not match, or a clump
  is violated. |
| 70 | Software error: an internal error
  that should not happen. |
| 78 | Help error: the help text itself
  is invalid. |

Error messages go to stderr, in red
when stderr is a terminal. Version and
help go to stdout, without color.

## REDTTY

That same red-on-a-terminal output is
available to a script, as
`HelpParser::REDTTY`:

```ruby
HelpParser::REDTTY["oops"]
```

It prints the message to `$stderr`,
in red when stderr is a terminal, and
plain otherwise. A second argument
names a different output stream.
