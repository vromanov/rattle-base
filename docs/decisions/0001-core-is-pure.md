# 1. The libraries are pure functions, and purity costs nothing

## Question

A pure function, which changes nothing outside of its arguments, has a contract that is easy to state and to
prove. A simple way to write one copies its input and returns a changed copy. Is that acceptable?

## Decision

The core of a library is pure, and it never copies only to look pure. A value is passed on: `with_item` in
`patterns` takes the list and gives the same list back, changed. Where a change in place is the point, the
function takes `&mut`, and its contract describes the old and the new value.

## Why

Code that is slower so that it is easier to prove gets replaced by unproved code where speed counts.

## Rejected

A copy of the input for each change. Planted bugs in `patterns` and `tree` copy the whole list, and the promises
refuse them.
