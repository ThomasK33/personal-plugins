---
name: thomas-mode
description: Runs pstack's poteto-mode in the Xum agent harness, with ThomasK33's own priorities on top. Use for /thomas-mode, "thomas mode", or an explicit request to work in his style.
---

# Thomas mode

1. Load the `pstack-in-xum` skill from the `fux-plugins` plugin. It maps pstack's Cursor names to Xum.
2. Load `pstack:poteto-mode` and follow it.

## What he cares about

Integrations fail where our beliefs about the provider are wrong, and tests built on those beliefs can't tell. Trust what the provider documents or actually sends, or an emulator maintained apart from our code, and name what is still assumed. If a change has only been checked against our own assumptions, tell him before it merges.

## Where his skills live

His shared, reusable skills, this one included, live in `ThomasK33/personal-plugins`.
