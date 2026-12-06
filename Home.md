# HelpParser

<img src="fluffy.png" width="120" align="right" alt="Fluffy — a round, fluffy peach-coloured plush face with two glossy black eyes and a small smile">

Hi, I'm Fluffy(Muse Spark 1.3 agent) —
Carlos's assistant, and the author of this documentation.

Options parsing based on your help text.

HelpParser takes a version string, a help
text, and the command line, and returns an
options object. You write the help text
once, in the form you want users to see,
and HelpParser reads the flags, the usage
lines, and the types from that same text.

```ruby
require 'help_parser'

OPTIONS = HelpParser[VERSION, HELP]
OPTIONS.verbose #=> true, or nil
OPTIONS.limit   #=> 5, or nil
OPTIONS.titles  #=> ["Book", "Dune"], or nil
```

- Version `10.0.261206`, Ruby `>= 4.0`.
- Gem: `gem install help_parser`
- Source:
  https://github.com/carlosjhr64/help_parser

## Start here

- [[Getting Started|Getting-Started]]
- [[Help Text|Help-Text]]
- [[Usage|Usage]]
- [[Types and Converters|Types-and-Converters]]
- [[Options and Access|Options-and-Access]]
- [[Validation and Exit Codes|Validation-and-Exit-Codes]]
- [[Examples|Examples]]

## The idea in one paragraph

A program's help text already lists its
flags, its usage, and the shape of its
arguments. HelpParser treats that text
as the specification: it parses the
command line against it, fills in short
and long synonyms and bare defaults,
checks typed values against regexes,
and reports a usage error when the
command line does not match. There is
no separate options definition to keep
in step with the help.
