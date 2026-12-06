# Examples

These are new examples, written for
this wiki. They were run against
version `10.0.261206` to check the
outputs shown.

## catalog

A small book catalog. Save it as
`catalog`, so the program name matches
the usage lines.

```ruby
#!/usr/bin/env ruby
require 'help_parser'

HELP = <<~'HELP'
  Usage:
    catalog [:options+] [<title>]
    catalog [:options+] <titles=WORD>+
  Options:
    -v --version
    -h --help
    --verbose
    -a --all=YN y
    --limit=NUMBER 10
    --sort=WORD name
  Types:
    WORD /^[A-Za-z]+$/
    NUMBER /^\d+$/
    YN /^[YNyn]$/
HELP

HelpParser.integer(:limit)
OPTIONS = HelpParser['2.0.0', HELP]
puts OPTIONS.to_h.inspect
```

```console
$ catalog Book
{0 => "catalog", 1 => "Book", "title" => "Book"}

$ catalog Book Dune
{0 => "catalog", 1 => "Book", 2 => "Dune",
 "titles" => ["Book", "Dune"]}

$ catalog --limit=5
{0 => "catalog", "limit" => "5"}
# OPTIONS.limit is the integer 5.

$ catalog -a
{0 => "catalog", "a" => true, "all" => "y"}

$ catalog --limit=abc
--limit=abc !~ NUMBER=/^\d+$/
# exit 64
```

## oven

A program with clumps. Save it as
`oven`.

```ruby
#!/usr/bin/env ruby
require 'help_parser'

HELP = <<~'HELP'
  Usage:
    oven :options+
  Options:
    --preheat
    --bake
    --serve
    --hot
    --cold
    --flour
    --water
  Exclusive:
    hot cold
  Inclusive:
    flour water
  Conditional:
    preheat bake serve
HELP

OPTIONS = HelpParser['1.0.0', HELP]
puts OPTIONS.to_h.inspect
```

```console
$ oven --hot
{0 => "oven", "hot" => true}

$ oven --hot --cold
Exclusive keys:  hot cold
# exit 64

$ oven --preheat
Conditional keys:  preheat bake serve
# exit 64

$ oven --flour
Inclusive keys:  flour water
# exit 64

$ oven --preheat --bake --serve --flour --water
{0 => "oven", "preheat" => true, "bake" => true,
 "serve" => true, "flour" => true, "water" => true}
```
