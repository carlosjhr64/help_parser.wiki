# Types and Converters

## Types

A type is a name and a regex, defined
in a `Types:` section. The regex is
written between slashes, with no spaces
in it:

```text
Types:
  WORD   /^[A-Za-z]+$/
  NUMBER /^\d+$/
  YN     /^[YNyn]$/
```

A type is used on a flag or a variable,
as in `--limit=NUMBER` or
`<titles=WORD>`. Every type that is
used must be defined, and every type
that is defined must be used. A value
that does not match its type is a usage
error, exit 64, as in:

```text
--limit=abc !~ NUMBER=/^\d+$/
```

If a program does not provide a
`Types:` section, HelpParser cannot
check types, and it does not try to.
The section is what gives it something
to check against.

## Defaults

A typed flag may carry a default, as
in `--limit=NUMBER 10`. The default is
used only when the flag is given bare,
without a value. A flag that is not
given at all stays `nil`.

A typed short/long pair needs a
default, as in `-a --all=YN y`. A
short flag cannot take a value: `-a`
always parses as `true`. Without a
default, `-a` on a typed `--all=YN`
would always fail the type check, since
`true` is not a string matching `YN`.
The default makes `-a` useful.

A short/long pair may also carry a
negative default, where it is
unambiguous, as in `-d --delta -1`.
A reversed pair, written long first
with a short after it, such as
`--count -c`, is rejected instead.

## Converters

Values arrive as strings. Converters
remap them on method access:

```ruby
HelpParser.integer(:limit)
HelpParser.float(:ratio)
HelpParser.rational(:share)
HelpParser.map(:mode, map: :to_sym)
HelpParser.split(:titles, sep: ',', map: :to_i)
HelpParser.csv(:names)
```

`integer`, `float`, and `rational` map
through `to_i`, `to_f`, and `to_r`.
`map` applies any converter (`Symbol`
or `Proc`, such as `:to_sym` or
`->(s) { s.upcase }`). `split` splits
each string on the separator and maps
the parts, and `csv` is `split` on `,`,
stripping each part. Array values, from
a `+` variable, are mapped per element.

For example, after `catalog --limit=5`,
`OPTIONS.limit` is the integer `5`,
while `OPTIONS.to_h` still holds the
string `"5"`. A converter that was not
defined for a name leaves its value as
a string, and a name that was not given
stays `nil`.

Converters are defined for every
options object in the process, not for
one parse alone. That is worth noting,
and it is not a problem for `wile test`,
which runs each test individually.

## ARGF

If any type is named `ARGF`, the values
of that type are treated as file names.
They must exist, or the error is
`Does not exist`, exit 64. `ARGV` is
then replaced with those file names,
so `ARGF` reads them. With no files
given, `ARGV` becomes empty, and
`ARGF` reads standard input.
