# Contributing

Thank you for looking. A contribution is under the [Apache License 2.0](LICENSE), the license of the repository, as
its section 5 says. There is no other agreement to sign. Everyone who takes part follows the
[code of conduct](CODE_OF_CONDUCT.md).

For a bug or an idea, open an issue. For a change larger than a fix, open the issue first, so that we agree on what
it has to do.

## Build and check

You need `coil`, from [rattle-coil](https://github.com/vromanov/rattle-coil). In the root of the repository:

```
coil all crates                  # the proof of each crate, then its planted bugs
coil trial crates/tree           # the open goals of one crate, in seconds
coil build examples/tour         # the examples still compile, and meet the preconditions
```

`coil all` has to end with `as wanted` for each crate. A passing `coil trial` is a quick look, not a proof.

## Rules

- Say "proved" only after `coil build`, and name the promise. A library that builds can still have a wrong
  contract: only a program that uses it shows that.
- New code is Rattle (`.rt`). Don't add Rust twins of the libraries.
- No test reads or writes a drive as a whole. A test makes its own small folder, or a tree in memory.
- No path of your computer goes into a file.

## How a promise is written

A promise is a clause of a function. The body has to meet it for every input, or the build fails.

```rust
/// Changes one value, and nothing else.
pub fn change(values: &mut [u32], index: usize, value: u32) -> Undo
    requires { index < length values.old }                                    // what the caller has to know
    ensures changed { values.new ≡ set values.old index value }               // what is true afterwards
    ensures can_go_back { set values.new result.index result.before ≡ values.old }
```

- Say the whole answer. A clause that a lazy body also meets says too little.
- Say that the function ends and never panics: each crate starts with `#![total]`.
- Say what a failed call leaves: `nothing changes` is a clause too.
- Count the steps of each loop with [`steps`](docs/libraries.md#steps), and bound them in a clause named `fast`.
- Put a planted bug for each new promise into the crate's `bugs.toml`. It replaces a piece of the source with a
  wrong one, and the promise has to refuse it.

## The flow

- `main` always builds.
- Work on a short branch named `area/what`, such as `tree/iterate`.
- The first line of a commit is `area: what it does`, in the imperative, at most 72 characters. The body says why.
- A pull request with passing checks is merged by squash, and the branch is deleted.
- Outside contributors work in a fork.

The full check runs on your computer with `coil all`. GitHub gives a free account no branch rules for a private
repository, so while this repository is private the flow is kept by hand. Once it is public, the maintainer turns
the rules on with one command:

```
gh api repos/{owner}/{repo}/rulesets --method POST --input .github/ruleset.json
```

## A pull request needs

- `coil all crates` as wanted,
- for a new or changed promise, a planted bug that it refuses,
- a line in [CHANGELOG.md](CHANGELOG.md) under `Unreleased`, if a user notices the change.

## Versions and releases

Versions follow [Semantic Versioning](https://semver.org/), from `0.1.0`. A promise is part of the interface: a
function that asks for more (`requires`) or promises less (`ensures`) is a breaking change.

A release is source only. A pull request sets the version and moves the lines of `Unreleased` under it in the
changelog. After the merge, the maintainer tags `main` with `vX.Y.Z`.
