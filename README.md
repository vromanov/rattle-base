# rattle-base

Proved libraries for any program, written in [Rattle](https://github.com/anthropics/rattle), a language whose promises are
proved: a list of a fixed size, a store with safe handles, numbers as text, a search, and a counter of loop steps.

## Example

`rattle/search` finds a number in a sorted list, and says how many items it looked at:

```
> coil exe rattle/search search.exe
> search.exe 5 1 3 5
2 looks at 3 items
5 is at index 2
```

## What is proved

| Library | What it promises |
|---|---|
| `steps` | a function that counts the rounds of its loops can bound them for every input, and its caller can't lose the count |
| `buffer` | a list whose places are allocated once: adding, clearing and reading take no new memory |
| `tree` | a store of elements with handles: an old handle never finds another element. Each operation takes a fixed number of steps |
| `words` | numbers and sizes as text: the digits read as the number, a size is rounded down and has the right unit |
| `bisect`, `search` | the search finds the right place, in about log2 of the items |
| `measure` | the least, the middle and the largest of several measurements |
| `patterns` | one small example of each kind of promise: undo, save and load, a list with a limit, a pure state and its view |

A proof covers every input, and only what a promise says. It does not cover the `.exe`, Windows or the stack. The promises
in detail: [docs/promises.md](docs/promises.md).

## Who uses it

It uses no other repository. `rattle-gui`, `gui-hands` and `diskmap` use it, and find it through their `rattle/crates.paths`.

## Commands

```
coil all rattle                       # the verdict and the planted bugs of every library
coil exe rattle/search search.exe     # the Windows program of one crate
```

How to build, prove and stay fast: see the repository `coil`.
