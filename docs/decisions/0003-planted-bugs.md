# 3. Each promise is tried with planted bugs

## Question

A proof says that the code meets its contract. What says that the contract is strong enough?

## Decision

Each crate has a `bugs.toml` of wrong versions of its code, about ten for a new library. `coil bugs` builds each
one, and every one has to be refused. One bug gives a lazy answer, and one copies or allocates where the code
doesn't.

## Why

A bug that passes shows a missing promise. Before the store of `tree` got its current promises, a store that kept
nothing met its contract.

## Rejected

To trust a passing build alone.
