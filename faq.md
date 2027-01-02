---
---

# Frequently Asked Questions

[Back to the field guide](README.md)

Questions that come up while using the field guide. Each question is a heading, so you can link straight to it. Answers here are often opinion, not reference. The reference material is in the entries.

## Do `man`, `help` and `info` Still Matter?

> **Note:** This is opinion, not reference.

RTFM (Read The Fine Manual) is mostly outdated advice now. It made sense when the manual was the fastest way to learn a command. Today, reading a long man page (the built-in manual for a command) to find one option is slow. An AI agent, a program you can ask questions in plain words, can read it for you, explain it and show an example that fits your task.

I still think these commands matter, but for different reasons:

- **They have the final word.** An agent can be wrong, out of date, or even invent an option that does not exist. `man`, `help` and `info` describe the exact version installed on this computer. Use them to check what an agent tells you, especially before running anything that could delete or change things.
- **They work without the internet or an agent.** Sometimes you are on a locked-down computer with strict rules. Sometimes you are in a rescue shell, which is a bare-bones prompt used to fix a broken system. Sometimes you are on a small server. In those places you may have no network, no agent, and no permission to install one.
- **Agents read them too.** Good agents run `man` and `--help` to check their answers. The documentation is now as much for the machine as for you.
- **They teach you what to ask.** Skimming a man page shows you what a tool can do. That makes your questions to an agent much better.

What has changed is how you use them. Do not read a man page from start to finish. Ask the agent first, then double-check the answer with `man`, `help` or `info`. Of the three, `info` is the least useful. Few people write for it, and most of what it says is also in `man` or on the web. `man` and `help` are worth knowing, mainly as a backup and as a way to check facts.

## Why Does a Command Fail When Everything Looks Right?

> **Note:** This is a checklist, not a full answer. Each item has one command that shows if it is the cause.

Sometimes the permissions look fine, the name is spelled right, and the command still fails. The cause is usually one of these less common things. Check them one at a time, and stop when one fits.

| The clue | What it may be | Look with |
|---|---|---|
| `Permission denied`, but the permissions look fine | You are not who you think you are | `id` |
| A `+` after the permissions in a listing | Extra hidden access rules (an ACL) | `ls -l` |
| A `.` after the permissions, on Red Hat systems | A security label (SELinux) is blocking it | `ls -Z` |
| `Operation not permitted`, even as the administrator | The file is locked with the immutable flag | `lsattr file` |
| `Read-only file system`, or a program will not run | The drive was mounted read-only, or with `noexec` | `mount` |
| `No space left on device`, though space is free | The drive is out of file slots (inodes), not space | `df -i` |
| `command not found`, but you just installed it | The shell remembers old lookups, or the folder is not on `PATH` | `type NAME`, then `hash -r` |
| `bad interpreter: No such file or directory` on a script | The file has Windows line endings | `file script` |
| `Permission denied` on a script you just wrote | It is not marked as runnable | `ls -l` for the `x` |
| The file is there, but the name is not matching | A space, a capital letter or a hidden character in the name | `ls -b` |

- **Windows line endings** are the quiet one. `file script` says `with CRLF line terminators`, and `cat -A script` shows `^M` at the end of each line.
- **Labels and rules stack up.** A file can pass the ordinary permission check and still be stopped by a label, an ACL or a flag. Each of those checks happens on its own.
- **Ask your agent for the exact error.** Paste the full message. These causes have distinctive wording, and an agent knows them well.
