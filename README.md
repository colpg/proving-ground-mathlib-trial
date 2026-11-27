# Proving Ground: a trial goal that needs Mathlib

A goal with one problem, kept to try and to time the Proving Ground's check on a goal that depends on Mathlib. It is not a real goal: its one problem, that the square root of two is irrational, is already in Mathlib, and the answer in `Proofs/` is one line.

The files are those of the Mathlib fixture in [colpg/proving-ground-checker](https://github.com/colpg/proving-ground-checker), which that repository's self-test judges on every change. The layout is that of [colpg/proving-ground-goal-template](https://github.com/colpg/proving-ground-goal-template).

- `Fixture/Statements.lean` holds the statement.
- `Problems/sqrt_two_irrational.lean` is the challenge: the theorem with its proof left out.
- `Proofs/sqrt_two_irrational.lean` is an answer.
- `lake-manifest.json` is committed. Every package in it is on the checker's allow-list.

## Building it

An answer can run code while it builds. `tools/build.sh` builds the library first, with the answers hidden, and then the answers inside a sandbox with everything read-only. Do not run `lake` or open an editor here after an answer has been built.

## Licence

Apache-2.0, see `LICENSE`.
