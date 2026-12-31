# 0230. Queries read what their condition bounds and hold what their answer shows

Status: accepted

## Context

`find` stopped at 4,096 rows without saying so and held every row in memory until its end; a large `--budget` had a block of any size built. One request could so take `link` to its memory limit, ending the sessions of everyone. A condition joining comparisons by `or` was always refused, as were parentheses within parentheses.

## Decision

- **Conditions.** A condition is read into a list of comparisons and connectives, each after its operands, and evaluated over a stack of bits, so that no depth of parentheses takes stack; 32 levels are allowed.
- **Bounds.** A comparison the whole condition cannot hold without narrows what is read, when it is on a stream's `seq` or `time` or on a dir's `name`. The numbers a time bounds are found by bisection, since the entries of a stream come in the order of their times. The records left are compared with the query budget before any is read.
- **Rows.** A query holds the rows its answer can show and counts the others. In the order the rows are read, it needs none it skips; in another, it holds at most 1 MiB of those `--skip` leaves out, and fails with `budget.query` beyond.
- **Blocks.** A block holds at most 1 MiB, a greater `--budget` counting as that: the elision line says how to go on.

Alternatives rejected:

- **A tree of conditions evaluated by recursion**: no bound on the stack.
- **Refusing a greater `--budget`**: the request is sound, and its answer can be cut as any other.

## Consequences

- Where the wall clock went back, a query bounded by `time` can miss entries written around the step.
- The records of a `/live` subtree are counted as they are read, so such a query fails midway rather than before.
