# Command Ideas

A running list of commands that may be added to the field guide later. This is a notebook for planning, not part of the guide, so the site does not publish it.

Each idea gets a short note on when it might appear and how it might be taught. Nothing here is decided until it moves into an entry.

## Ideas

| Command | When it could come in | How it could be taught | Notes |
| --- | --- | --- | --- |
| `alias` | After `type`, since `type` already shows what an alias is. | A short entry. Show `alias` with no arguments to list them, then make one. Remind readers that a built-in is part of Bash itself, so get help with `help alias`. | 🐚 Bash built-in. Refer back to [`type`](README.md#type), the first command covered: `type NAME` tells you when a name is an alias. |
| `command` | Right after `alias`, since it is the way to skip an alias. | A short entry. Show `command NAME` running the real program even when an alias hides it, then `command -v NAME` to see what a name stands for. Also teach `\NAME`, a backslash in front of the name, which does the same job when you type at the prompt. Use `\NAME` interactively and `command NAME` in a script. | 🐚 Bash built-in. Help: `help command`. Refer back to [`type`](README.md#type), which answers a similar question with more detail. Pairs with `alias`. |
