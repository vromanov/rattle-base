# The libraries

Each section lists the public functions of one crate, what they ask for (`requires`) and what they promise
(`ensures`). The source says it exactly. To use a crate, name it in your `BUILD.bazel` as `//crates/NAME`: the
[README](../README.md#use-it-in-your-own-program) shows how. The examples are lines of
[`examples/tour`](../examples/tour/src/main.rt), which `coil build` proves.

`words`, `buffer` and the loops return `Steps`, a count for the proof. A caller that promises nothing about time
writes `.forget()` behind the call.

## words

Text is added in UTF-16 to a `buffer::FrameList<u16>` that you keep. Each function asks for room, and promises
that the capacity stays.

```rust
let mut text = FrameList::new(0u16, 64);
words::push_size(&mut text, 1_048_575).forget();       // "1023.9 KB"
```

| Function | Asks for | Promises |
|---|---|---|
| `push_ascii(out, text: &[u8])` | room for one unit per byte | adds the bytes as units, which is right for ASCII |
| `push_number(out, number: u64)` | room for 20 units | adds the digits, which read as the number, with no 0 in front |
| `push_count(out, count: u64)` | room for 26 units | adds the digits with a comma before each group of three |
| `push_size(out, bytes: u64)` | room for 26 units | adds `B`, `KB`, `MB`, `GB` or `TB`, rounded down to a tenth |
| `reads_alike(one: u64, other: u64)` | nothing | says whether two sizes show the same text |

## buffer

`FrameList<T>` is a list whose places are all made once. `T` has to be `Clone + Copy`.

```rust
let mut text = FrameList::new(0u16, 64);    // 64 places, none used
// ... add to it, and read it with text.as_slice()
text.clear();                               // empty again, no memory given back or taken
```

| Function | Asks for | Promises |
|---|---|---|
| `new(value, capacity)` | nothing | an empty list of that capacity |
| `len()`, `capacity()`, `as_slice()` | nothing | the items added so far, their number, the capacity |
| `push(value)` | a free place | adds one item, takes no new memory |
| `extend_from_slice(other)` | room for all of `other` | adds its items in order, one step each |
| `clear()` | nothing | no items, the same capacity |

The same work is also free functions: `buffer::push`, `buffer::clear` and `buffer::extend`.

## tree

`Elements` stores records of the type `Element { kind: u32, visible: bool, enabled: bool }` and hands out a `Handle`
for each.

```rust
let mut elements = Elements::new();
elements.grow();                                  // one place
let button = Element { kind: 1, visible: true, enabled: true };
if let Some(first) = elements.add(button) {
    elements.remove(first);
    elements.get(first);                          // None, and stays None after the next add
}
```

| Function | Promises |
|---|---|
| `new()` | no places |
| `grow()` | adds one empty place. It returns false only when all 4,294,967,295 numbers of places are used |
| `add(element)` | returns a handle that finds the element, or nothing when no place is empty. The other handles find what they found |
| `get(handle)` | the element of the handle, or nothing if it was removed |
| `remove(handle)` | removes and returns the element. A gone handle changes nothing. The place is used again, under a new handle |

## steps

A step is one round of a loop. A function that counts them can promise how many there are at most.

```rust
fn describe(out: &mut FrameList<u16>, bytes: u64, files: u64) -> Steps
    requires room { length out.old.items + 64 ≤ out.old.capacity }
    ensures capacity { out.new.capacity ≡ out.old.capacity }
    ensures fast { result ≤ 71 }
{
    let mut steps = words::push_size(out, bytes);
    steps.add(words::push_ascii(out, b", "));
    steps.add(words::push_count(out, files));
    steps.add(words::push_ascii(out, b" files"));
    steps
}
```

The 71 is the sum of what the four calls promise: 23 for a size, 2 and 6 for the texts, 40 for a count.

| Function | Promises |
|---|---|
| `Steps::none()` | a count of 0 |
| `one()` | counts one round |
| `add(more)` | adds the count of a call |
| `forget()` | drops the count, for a caller that promises nothing about time |

`Steps` has no `Drop`: code that neither adds nor forgets it doesn't compile.

## measure

```rust
let mut times = [7u64, 3, 900, 5, 6];
let seen = measure::summary(&mut times);      // least 3, middle 6, most 900
```

| Function | Asks for | Promises |
|---|---|---|
| `summary(times: &mut [u64])` | at least one time | sorts the slice, losing and adding nothing, and returns the first, the middle and the last as `Summary { least, middle, most }` |

`measure::probe` measures the time and memory of a piece of work (`measure`, `measure_rounds`). It calls
Windows, so it works on Windows only, and it promises nothing. As memory it counts what the process has committed.
Because of these calls, a build of `measure` or of a program that uses it says `proved, if these hold`, and lists five
functions of `kernel32`.

## patterns

One small example for each kind of promise. Read [the source](../crates/patterns/src/lib.rt) beside this table.

```rust
let (high, low) = patterns::save(51966);
patterns::load(high, low);                    // 51966
patterns::into_range(130, 0, 100);            // 100
```

| Function | Shows how to promise |
|---|---|
| `Recent::new()`, `Recent::add(item)` | a list that can't grow past 64 items, and gives a refused item back |
| `change`, `undo`, `change_and_undo` | a change that can be taken back exactly |
| `save`, `load` | that what is saved and loaded again is the same |
| `into_range` | that doing something twice is the same as doing it once |
| `update`, `view` | a window's state that stays valid after each event, and a picture that follows from it |
| `with_item` | a pure function that copies nothing |

## bisect and search

Two programs that take a key and a sorted list:

```
> coil exe crates/bisect bisect.exe
> .\bisect.exe 5 1 3 5
5 is at index 2
> coil exe crates/search search.exe
> .\search.exe 4 1 3 5
2 looks at 3 items
4 is absent, it belongs at index 2
```

They end with 0 if the key is there, with 1 if it isn't, and with 2 for wrong input. `bisect` counts its rounds with
`steps`. `search` counts them with a real counter, and prints it. Both promise the first place whose item is at
least the key, after about log2 of the items.
