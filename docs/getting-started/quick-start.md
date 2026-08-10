# Quick start

[Documentation](../index.md) · **Getting started** · [User guide](../guide/visual-mode.md)
· [Reference](../reference/commands.md)

Three steps and you're writing.

## 1. Install it

```bash
npm install --global jerd
```

_Just want to try it first? `npx jerd init` works too._

## 2. Initialize Jerd

```bash
jerd init
```

Jerd will ask for your name, ask you to pick an editor, and create a folder
called `jerd` to hold everything.

## 3. Write

```bash
cd jerd
jerd
```

This opens Jerd's menu. Press `w` to start a new entry, choose a mood, write in
your editor, then save and close. Jerd automatically files it under today's
date.

Come back any day, run `jerd` again, and press `f` to find your existing
entries. That's the whole rhythm.

## Shortcuts

- `jerd new` skips the menu and drops you straight into a new entry.
- `jerd open [today/yesterday/2026-07-02]` opens an existing entry.

- **Previous:** [Documentation](../index.md)
- **Next:** [Installation](installation.md)
