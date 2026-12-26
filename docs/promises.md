# Promises of the base libraries

A proof covers every input, and only what the promise says. Each line was checked by `check build`.

## Contracts

| Part | Promise | State |
|---|---|---|
| Fixed frame buffers | a list has a fixed allocation, and push, clear and slices take no new memory | proved for `FrameList` in `rattle/buffer`, and used by `rattle/draw` |
| Tree | a handle to a removed element gives "gone", never another element | proved in `rattle/tree` |
| Steps | a function that counts its rounds in `Steps` can bound them for every input, and its caller can't lose them | proved in `rattle/steps`, used by the libraries with loops. `check promises` calls a loop that doesn't start with `steps.one()` a gap, and so a call that loses the steps of a neighbour |
| Tree | it stores: `add` refuses only with no free place and `grow` only when all numbers of places are used | proved in `rattle/tree`. Until 2026-12-25 a store that kept nothing met the contract |
| Texts | the digits of a number read as that number, and a size is rounded down and has the right unit | proved in `rattle/words` |

## Speed

A proof bounds the number of steps, and a measurement gives the time.

| Part | Bound on the steps | State |
|---|---|---|
| Finding a place in a sorted list | `2 ^ looks <= 2 * items + 1`, so 20 looks for a million items. The check that the list is sorted takes at most one step for each item | proved in `rattle/search`. `looks` is a real counter that the program prints, so it is no `Steps` |
| Tree | finding, adding and removing by handle take a fixed number of steps | no loops, and `check promises rattle/tree` reports `once` for each operation |
| Frame lists | adding a slice takes one step for each item | proved in `rattle/buffer` |
| Words and numbers | a text takes one step for each byte, a number two for each of its digits, and a size at most 23 | proved in `rattle/words`. A size has at most 13 units, as `16777215.9 TB` |

## Memory

| Promise | How | State |
|---|---|---|
| A fixed frame buffer takes no new memory after construction | `FrameList` allocates `capacity` places once. `push`, `extend`, `clear` and `as_slice` have `no_effects` | proved in `rattle/buffer` |
| Text added to a fixed buffer takes no new memory | `push_ascii`, `push_number` and `push_size` in `rattle/words` have `no_effects` and room preconditions | proved in `rattle/words` |
| Memory grows only when an element is added | the tree reuses the places of removed elements. After 4 billion removals a place is given up, so that no old handle works again | proved in `rattle/tree` |

## How steps are counted

A step is one round of a loop. `rattle/steps` has a number of steps that exists only in proofs. A function with a loop returns its `Steps` and bounds
them in `ensures fast`, and its caller adds them. A called function's steps can't be forgotten: `Steps` has no `Drop`, so such code doesn't compile.
The machine code of `lower_bound` with and without the count is the same. A caller with a call in its loop got 16 bytes more of stack.
