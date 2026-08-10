# Installation

[Documentation](../index.md) · **Getting started** · [User guide](../guide/visual-mode.md)
· [Reference](../reference/commands.md)

## Prerequisites

- **Node.js** 24.18.0 or newer. Check your version with `node -v`, and update if
  you're behind.
- **A terminal editor** — `nano`, `vim`, or `neovim`. Jerd opens entries in one
  of these to write. If you don't set a preference, Jerd falls back to Vim, so
  make sure at least one editor is installed and available on your `PATH`.

## Install

```bash
npm install -g jerd
```

Confirm it worked:

```bash
jerd --help
```

## Choosing your editor

Jerd picks an editor in this order:

1. Your `EDITOR` environment variable, if set.
2. The editor set in your journal config.
3. Vim, as a default.

- **Previous:** [Quick start](quick-start.md)
- **Next:** [Visual mode](../guide/visual-mode.md)
