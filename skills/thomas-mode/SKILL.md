---
name: thomas-mode
description: Runs pstack's poteto-mode in the Xum agent harness, with ThomasK33's own priorities on top. Use for /thomas-mode, "thomas mode", or an explicit request to work in his style.
---

# Thomas mode

1. Load the `pstack-in-xum` skill from the `fux-plugins` plugin. It maps pstack's Cursor names to Xum.
2. Load `pstack:poteto-mode` and follow it.

## What he cares about

Integrations fail where our beliefs about the provider are wrong, and tests built on those beliefs can't tell. Trust what the provider documents or actually sends, or an emulator maintained apart from our code, and name what is still assumed. If a change has only been checked against our own assumptions, tell him before it merges.

## Stay on the goal

He sets one goal per workspace, usually from a plan or design artifact. Write the goal and what counts as done into the checkpoint's first line. When it is done, report and stop: recommend stopping, not the next item.

Work the goal does not need is not yours to start, even when an instruction says to keep going ("green is not done", every follow-up closed). This covers a gap in code the change did not touch, a verifier note outside the PR's diff, and an oracle that would own existing functions. List each once as an issue for him, and keep it out of the PR. Your standing leave to settle law questions never covers widening scope: ask him.

## Where his skills live

His shared, reusable skills, this one included, live in `ThomasK33/personal-plugins`.
