# rattle-base

Small building blocks for programs in Rattle, each with promises that the build proves: a list that takes no new
memory, handles that never find the wrong element, sizes as text, and a sorted search.

[Rattle](https://github.com/anthropics/rattle) is a Rust-like language. A function states **promises** about what it
does, and the build proves them for every input, or fails. A library of Rattle code is called a **crate**.
`coil`, from the repository [rattle-coil](https://github.com/vromanov/rattle-coil), is the tool that proves and builds Rattle
code on Windows.

## What it looks like

[`examples/tour`](examples/tour/src/main.rt) calls the libraries:

```
> coil exe examples/tour tour.exe
> .\tour.exe
12.4 GB, 18,816 files
1048575 bytes read as 1023.9 KB
the new handle finds an element: true
the removed handle finds an element: false
least 3, middle 6, most 900
51966 saved and loaded: 51966
130 brought into 0 to 100: 100
```

`coil exe` also prints notes about how it compiled, and the name of the file that it wrote.

## What you can do with it

| You want to | Use |
|---|---|
| show a size as `12.4 GB`, rounded down | `words::push_size` |
| show a count as `18,816` | `words::push_count` |
| build text every frame without new memory | `buffer::FrameList` |
| keep the elements of a window behind handles that can't point at the wrong one | `tree::Elements` |
| promise how many rounds a loop takes at most | `steps::Steps` |
| get the least, middle and largest of several timings | `measure::summary` |
| see how to promise undo, saving and loading, or a limit | [`patterns`](docs/libraries.md#patterns) |
| read a whole proved program | [`bisect`](crates/bisect/src/main.rt), [`search`](crates/search/src/main.rt) |

## Get started

You need:

- Windows 11, 64-bit,
- Git,
- `coil` with its toolchain, from [rattle-coil](https://github.com/vromanov/rattle-coil). **It has no release yet**,
  and building it takes a copy of `coil.exe`, so today only people who have one can go on. Before its first use,
  `coil` proves Rattle's standard library once, which takes about 9 minutes and 14 GB of memory.

Get the libraries and run the tour:

```
git clone https://github.com/vromanov/rattle-base
cd rattle-base
coil exe examples/tour tour.exe
.\tour.exe
```

The output is shown above. `coil exe` compiles without proving. To prove that the tour meets what the functions
that it calls ask for, run:

```
> coil build examples/tour
verdict: proved, if these hold
  foreign contract measure::probe::AssignProcessToJobObject
  foreign contract measure::probe::CreateJobObjectW
  foreign contract measure::probe::GetCurrentProcess
  foreign contract measure::probe::K32GetProcessMemoryInfo
  foreign contract measure::probe::QueryInformationJobObject
```

A **verdict** is the build's answer for a whole program. The list names what the build takes as given: here five
functions of Windows that `measure::probe` calls. The tour depends on `measure`, so they are listed, though it calls
none of them.

### Use it in your own program

Put your program beside the clone:

```
my-project/
  crates.paths          one line: rattle-base/crates
  rattle-base/          the clone
  app/
    BUILD.bazel
    proofs/Lib.antt
    src/main.rt
```

`app/BUILD.bazel` names what the program uses:

```
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "app",
    deps = [
        "//crates/buffer",
        "//crates/words",
        "@rattle//library/std",
    ],
)
```

`app/proofs/Lib.antt` chooses the **tactic**, the way the build looks for proofs:

```
from RattleGenerated.Prelude use ThisTarget
mod proofs ⦃this_target : ThisTarget⦄ where

pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic
```

`app/src/main.rt`:

```rust
#![targets("x86_64-linux")]
#![total]

use buffer::FrameList;

#[unconfined]
#[partial]
fn main() {
    let mut text = FrameList::new(0u16, 64);
    words::push_size(&mut text, 13_314_398_618).forget();
    println!("{}", String::from_utf16_lossy(text.as_slice()));
}
```

```
> coil build app
verdict: the whole crate is proved
> coil exe app app.exe
> .\app.exe
12.4 GB
```

What the marks mean:

- `#![total]`: each function of this file ends and never panics, and the build proves it.
- `#[unconfined]`: this function may read files, print, start programs or end the process. Without the mark, a
  proved function does none of that.
- `#[partial]`: this function is left out of `total`, here because printing can fail.
- `#![targets("x86_64-linux")]`: the system that the proof is for. See [Limits](#limits).

## How to use it

| Crate | What it gives | What it promises |
|---|---|---|
| [`words`](docs/libraries.md#words) | numbers, counts and sizes as UTF-16 text | the digits read as the number, a size is rounded down |
| [`buffer`](docs/libraries.md#buffer) | `FrameList`, a list with a fixed capacity | adding and clearing take no new memory |
| [`tree`](docs/libraries.md#tree) | a store of the elements of a window | a removed element's handle finds nothing |
| [`steps`](docs/libraries.md#steps) | a count of loop steps that exists only in proofs | code can't drop it by accident |
| [`measure`](docs/libraries.md#measure) | least, middle and largest of measurements | no measurement is lost or added |
| [`patterns`](docs/libraries.md#patterns) | small examples of common promises | undo gives back the old value, a list stays within its limit |
| [`bisect`, `search`](docs/libraries.md#bisect-and-search) | two programs that search a sorted list | the right place, in about log2 of the items |

[docs/libraries.md](docs/libraries.md) lists each public function, what it asks for and what it promises.

## What is proved, and what isn't

A promise stands in the source, above the body. `requires` says what the caller has to know, and `ensures` says
what is true afterwards. This one is one of the clauses of `get` in [`tree`](crates/tree/src/lib.rt):

```rust
pub fn get(&self, handle: Handle) -> Option<Element>
    ensures gone { specs.Gone self.now.slots handle → result ≡ None }
```

A handle is **gone** when the place that it names was given up after the handle was made. The clause says: for such a
handle, `get` returns nothing, even if another element lives in that place now. It holds for every store and every
handle, not for the cases that a test tried. `add` and `remove` promise that a gone handle stays gone.

A caller has to meet `requires`. Give the list of the program above 16 places instead of 64, and the build fails:

```
> coil build app
error: `main` has goals that its tactic doesn't prove
 --> crates/app/src/main.rt:8:1
    goal push_size-requires-clause-room, line 10 : ⟦length out.old.items + 26 ≤ out.old.capacity⟧ where ...
```

A **goal** is one statement that the build has to prove. Here it can't: a list of 16 has no room for 26.

Not proved:

- anything that no promise says,
- the Windows `.exe`: it comes from the same source, but no proof covers that compiler step,
- the stack, and the seconds that a call takes,
- the functions of Windows that `measure::probe` calls,
- `measure::probe` and the `main` functions, which promise nothing.

The speed and memory bounds are in [docs/promises.md](docs/promises.md).

## Limits

- The proofs are for the Linux build of the code (`#![targets("x86_64-linux")]`). The Windows program is compiled
  from the same source.
- Tried on Windows 11 only.
- `tree` stores one kind of record, the element of a window (`kind`, `visible`, `enabled`). It is not a generic
  container.
- A handle doesn't say which store made it. A handle of one `Elements` can find an element in another.
- `tree::Elements::grow` doesn't state that gone handles stay gone. The code keeps them gone, but no clause says so.
- `words` writes English units, counts 1 KB as 1024 bytes, and groups digits with commas.
- `measure::probe` measures on Windows only. As memory it counts what the process has committed.
- No version is released yet. A promise can change.

## Build from source and test

There is nothing to install: your program builds the crates that it uses. To check all of them:

```
coil all crates
```

It proves each crate and tries its **planted bugs**: wrong versions of the code that the promises have to refuse.
It takes some minutes, about 4 on a desktop processor with 16 cores, and ends with:

```
builds: 8 of 8 as wanted, 0 of them known before
bugs: 8 of 8 as wanted, 0 of them known before
```

`coil` keeps each answer. A later run says `known before` for what didn't change.

## Help, contributing, license

- Questions, bugs and ideas: open an issue. Maintained by [@vromanov](https://github.com/vromanov).
- [CONTRIBUTING.md](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md), [security](SECURITY.md).
- [Apache License 2.0](LICENSE).

## The other repositories

- [rattle-coil](https://github.com/vromanov/rattle-coil): `coil`, which proves and builds Rattle code on Windows.
- [rattle-gui](https://github.com/vromanov/rattle-gui): an engine for windows with proved parts, built on these libraries.
- [gui-hands](https://github.com/vromanov/gui-hands): works a window without a person, for tests.
- [diskmap](https://github.com/vromanov/diskmap): a program that shows what fills a disk.
- [rattle-windows](https://github.com/vromanov/rattle-windows): the Rattle prover and compiler for Windows.
- [langbench](https://github.com/vromanov/langbench): the same tasks in several languages, timed.
