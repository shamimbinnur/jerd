# Visual mode

[Documentation](../index.md) · [Getting started](../getting-started/quick-start.md)
· **User guide** · [Reference](../reference/commands.md)

Jerd works two ways: you can navigate it visually with a few keystrokes, or you
can type exact commands. Neither is the "real" way to use it — pick whichever
fits how you think.

If you'd rather look at a screen than remember commands, just run:

```bash
jerd
```

from inside your journal folder. This opens a home screen with four shortcuts:

| Key | Does this            |
| --- | -------------------- |
| `w` | Write today's entry  |
| `f` | Find an older entry  |
| `c` | Open the calendar    |
| `m` | View your mood graph |

**Writing.** Press `w`, choose how you're feeling, and your editor opens. Save
and close when you're done.

**Finding an entry.** Press `f` to search everything you've written. Arrow keys
move through results, `Enter` opens one, `Escape` backs out.

**The calendar.** Press `c` to see your month at a glance. Days you've written
on are highlighted. Arrow keys move between days, `Enter` opens the one you land
on.

**Mood graph.** Press `m` to see how you've been feeling over the past month.
Left and right arrows move between months.

If you run `jerd` in a folder that isn't a journal yet, it won't error out — it
quietly starts setup for you instead, asking the same couple of questions you'd
get from `jerd init`.

- **Previous:** [Installation](../getting-started/installation.md)
- **Next:** [Commands](../reference/commands.md)
