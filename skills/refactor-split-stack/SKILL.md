---
name: refactor-split-stack
description: Behaviour-preserving refactors of long methods or large files, delivered as stacked PRs. Use when lowering complexity method by method, splitting a service into owners, or planning any refactor too big for one reviewable PR.
---

# Refactor split stacks

A large refactor is only safe when a reviewer can see, PR by PR, that nothing changed. So it lands as a stack of small PRs, one stack per method or owner, each green on its own and each readable as "same behaviour, new shape". Take the size and complexity limits from the repo.

## What we expect

- **Behaviour is pinned before it moves.** Tests that characterise today's behaviour land first and pass on the base. They are done when they would catch a broken split, not when coverage looks good; a quick mutation pass over the new steps shows which.
- **A refactor and a fix never share a PR.** A bug found along the way is reproduced and fixed on its own, and the refactor plans again on top of the fix.
- **Order is behaviour.** In async code, where each await, lock release and microtask falls is part of what the code does, even when the tests still pass. A bare `return promise` inside a lock scope, for example, releases the lock early. Comparing old and new traces of calls, awaits and lock events over the test scenarios is one way to show nothing moved.
- **Limits are measured, not remembered.** Whoever writes a PR reports its size, complexity and test results from the commands that produce them. A limit that lives only in the plan gets broken.

## Tools

`gh stack` (`github/gh-stack`) builds and lands the stack. The `html-plan` skill from `coder/fux-plugins` works well for laying out the plan.
