# 2. Loop steps are counted by a value that exists only in proofs

## Question

A promise about speed needs the number of rounds of a loop. How is it counted?

## Decision

The crate `steps` has a type `Steps`. It takes no memory at run time and adds no instruction. A function with a
loop returns it, and its caller has to add it to its own count: `Steps` has no `Drop`, so code that forgets it
doesn't compile.

## Why

The machine code of `lower_bound` in `bisect` is the same with and without the count.

## Rejected

A real counter in the code. `search` has one, `looks`, and prints it: that is right when a program needs the
number, and is a cost when only the proof does.
