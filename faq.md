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
