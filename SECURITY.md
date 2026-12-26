# Security

## Report a problem in private

Open the **Security** tab of this repository and choose **Report a vulnerability**. Only the maintainers see the
report. Don't open a public issue for a security problem.

Say what you ran, what happened, and which version or commit you used. The maintainer,
[@vromanov](https://github.com/vromanov), answers in the report.

Only the newest release, and `main`, get fixes.

## What the proofs cover

`coil build` proves the promises written in the source of each crate, for its Linux build. A report that a proved
promise doesn't hold in a proved build is the most serious kind.

The proofs don't cover:

- anything that a promise doesn't say,
- a Windows `.exe`: it comes from the same source through a compiler step that no theorem covers,
- the stack, the time and the memory that a program takes, beyond the bounds that are written,
- `measure::probe` and the `main` functions of the programs, which promise nothing,
- the Rattle compiler's and prover's own correctness, Windows, and the hardware.
