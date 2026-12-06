# Technical Debt

This page lists only what remains.
It is not a history, and it is not a
code review. Findings from a review
live here until they are decided.

## Possible TODOs

- The type regexes are nil when there
  is no `Types:` section, so every
  caller must guard on that section
  first.
- A duplicate-key hash raises on any
  second assignment, so callers that
  allow the same key twice must avoid
  calling it when the key already
  exists.
- The short/long default pattern uses
  `\S*` instead of `\S+`. An empty
  default cannot actually occur, since
  help lines are stripped before
  matching, though `\S+` is more
  accurate.

These are possible TODOs only, left
open and not applied.
