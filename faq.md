---
---

# Frequently Asked Questions

[Back to the cheat sheet](README.md)

Questions that come up while using the cheat sheet. Each question is a heading, so you can link straight to it. Answers here are often opinion, not reference. The reference material is in the entries.

## Do `man`, `help` and `info` Still Matter?

> **Note:** This is opinion, not reference.

RTFM (Read The Fine Manual) is mostly outdated advice now. It made sense when the manual was the fastest way to learn a command. Today, reading a long man page to find one flag is slow and backward when an agent can read it for you, explain it and show an example that fits your task.

I still think these commands matter, but for different reasons:

- **They are the source of truth.** An agent can be wrong, out of date or make up a flag. `man`, `help` and `info` describe the exact version installed on this machine. Use them to check what an agent tells you, especially before running anything destructive.
- **They work offline and without an agent.** On a locked-down machine, a rescue shell or a minimal server you may have no network, no agent and no permission to install one.
- **Agents read them too.** Good agents run `man` and `--help` to ground their answers. The documentation is now as much for the machine as for you.
- **They teach you what to ask.** Skimming a man page shows you what a tool can do, which makes your questions to an agent much better.

What has changed is how you use them. Don't read a man page cover to cover. Ask the agent first, then spot-check the answer with `man`, `help` or `info`. Of the three, `info` is the least relevant: few people write for it, and most of its content is in `man` or on the web. `man` and `help` are worth knowing, mainly as a fallback and a fact-checker.
