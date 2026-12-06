# Getting Started

## Install

HelpParser needs Ruby `>= 4.0`.

```console
$ gem install help_parser
```

## A first program

Save this as `catalog`, so the program
name in the usage lines matches the
file name:

```ruby
#!/usr/bin/env ruby
require 'help_parser'

VERSION = '2.0.0'
OPTIONS = HelpParser[VERSION, <<~HELP]
  Usage:
    catalog [:options+] [<title>]
  Options:
    -v --version \t Give version and quit
    -h --help    \t Give help and quit
    --verbose    \t Set $VERBOSE true
HELP

puts OPTIONS.to_h.inspect
```

`HelpParser[version, help]` takes the
version string, the help text, and by
default the program name plus `ARGV`.
Pass `nil` for either the version or
the help when a program does not use it,
and pass an explicit array for the third
argument when testing with a fixed
command line.

## What you get back

`OPTIONS` is an options object. Read a
flag three ways:

```ruby
OPTIONS['verbose'] # hash access, by string key
OPTIONS.verbose    # method access, nil when unset
OPTIONS.verbose?   # true when the flag was given
OPTIONS.to_h       # the whole parsed hash
```

Hash keys are strings, so `OPTIONS[:verbose]`
is `nil`, not the flag value.

A bare flag is `true`. A flag given a
value holds that string, until a
converter remaps it on method access.
A flag that was not given is `nil`,
unless a default applies when it is
given bare. See
[[Options and Access|Options-and-Access]]
and [[Types and Converters|Types-and-Converters]].

## Version and help

`-v` and `--version` print the version
and quit, exit 0. `-h` and `--help`
print the help text and quit, exit 0.
Giving both `-h` and `--help` together
also validates the help text first.
See [[Validation and Exit Codes|Validation-and-Exit-Codes]].
