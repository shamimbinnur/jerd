# Command mode

[Documentation](../index.md) · [Getting started](../getting-started/quick-start.md)
· [User guide](../guide/visual-mode.md) · **Reference**

Every screen has a direct command behind it, if you'd rather type exactly what
you want.

## Start a journal

```bash
jerd init
jerd init my-journal
```

Leave off the folder name and Jerd calls it `jerd`. Either way, it'll ask for
your name and your preferred editor, then save your answers for next time.

## Write today's entry

```bash
jerd new
```

You'll be asked how you're feeling — calm, happy, sad, anxious, or angry — then
your editor opens. To skip the question:

```bash
jerd new --mood calm
```

If today's entry already exists, `jerd new` reopens it rather than starting a
second one.

## Reopen a specific entry

```bash
jerd open today
jerd open yesterday
jerd open 2026-07-07
```

Jerd understands relative dates like `today`, `yesterday`, and `3 days ago`,
alongside exact ones. This only works on entries that already exist — use
`jerd new` to create today's.

## Search your journal

```bash
jerd find
jerd find "work notes"
jerd find yesterday
```

Jerd searches your writing, tags, dates, and file paths all at once. Leave it
blank to see your most recent entries. As with `jerd open`, relative dates work
here too.

## Browse by calendar

```bash
jerd cal
```

## Check your moods

```bash
jerd mood
jerd mood jul 2026
```

Add a month and year to jump straight there.

- **Previous:** [Visual mode](../guide/visual-mode.md)
- **Next:** [Tagging entries](../guide/tagging-entries.md)
