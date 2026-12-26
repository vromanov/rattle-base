# Promises of the libraries

`coil build` checks each promise on this page. A proof covers every input, and only what the promise says.
[libraries.md](libraries.md) lists the functions that make them.

## Results

| Crate | Promise |
|---|---|
| `tree` | A handle to a removed element finds nothing, and `add` and `remove` keep it so. No clause says this for `grow`. |
| `tree` | `add` refuses only when there is no empty place, and `grow` only when all 4,294,967,295 numbers of places are used. |
| `buffer` | A `FrameList` holds the items that you added, in order, and its capacity never changes. |
| `words` | The digits of a number read as that number, with no 0 in front. |
| `words` | A size is rounded down to a tenth of its unit: it never reads as more than it is. |
| `measure` | `summary` puts the measurements in order without losing or adding one, and picks the first, the middle and the last. |
| `bisect`, `search` | The search finds the first place whose item is at least the key, in a sorted list. |
| `steps` | A count of loop steps can't be dropped by accident: code that loses it doesn't compile. |

## Speed

A proof bounds the number of steps. Only a measurement gives the time.

| Operation | Bound on the steps |
|---|---|
| Searching a sorted list | `2 ^ looks <= 2 * items + 1`, which is 20 looks for a million items. The check that the list is sorted takes at most one step for each item. |
| `tree`: finding, adding and removing by handle | A fixed number of steps: there are no loops, so no clause counts them. |
| `buffer`: adding a slice | One step for each item. |
| `words`: a text | One step for each byte. |
| `words`: a number | Two steps for each digit. |
| `words`: a size | At most 23 steps. The longest text is 13 characters, `16777215.9 TB`. The clause promises at most 26. |

## Memory

| Promise | How |
|---|---|
| A `FrameList` takes no new memory after it is made. | `new` makes `capacity` places once. `push`, `extend_from_slice`, `clear` and `as_slice` have `no_effects`. |
| Adding text to a `FrameList` takes no new memory. | `push_ascii`, `push_number`, `push_count` and `push_size` have `no_effects`, and require room. |
| A `tree` reuses the places of removed elements. | After 4 billion removals of one place, the place stays empty, so that no old handle works again. |

## How steps are counted

A step is one round of a loop. A proved function with a loop returns its `Steps`, and bounds the number in a clause named
`fast`. Its caller adds the steps of each call to its own. `Steps` has no `Drop`, so code that forgets the steps of
a call doesn't compile.

The count costs no time: the machine code of `lower_bound` in `bisect` is the same with and without it. A function
with a call in its loop used 16 more bytes of stack.

Nothing forces a loop to count. A loop that never calls `one` still meets an upper bound such as
`ensures fast { result ≤ 8 }`, so read the loop before you rely on a bound.
