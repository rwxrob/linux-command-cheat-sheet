# Rules for This Repository

These rules apply to everything written in this repository, by people and by agents.

## Reading Level

Assume the reader comprehends at about the level of a 13-year-old. Anyone should be able to follow this field guide, whatever their age or background.

- Use short sentences and plain words. Choose the simpler word when two mean the same thing.
- Explain every technical term the first time it appears, in everyday language, and use it the same way after that.
- Prefer a small, concrete example to an abstract description.
- Do not assume knowledge from outside this field guide. If an idea matters, explain it here or link to the entry that does.
- Keep paragraphs short. Break up long explanations into lists, tables and subsections.
- Be friendly and direct, never talk down to the reader, and never use jargon to sound smart.

## What Goes in an Entry

This is a field guide, not a manual. For each command, show the most useful and different ways people really use it, and leave out the rest.

- Give each distinct, effective use its own line in the examples, such as `ls -l` and `ls -a` on separate lines, before showing them combined.
- Leave out options and details that are uncommon. If a reader would rarely need it, it belongs in `man`, not here.
- When two uses are alike, keep the more useful one.
- Never use or teach Perl, and assume the reader has never seen it. Agents do not write it, and `sed`, `awk` and Python cover the same jobs. Do not add `perl` rows, and do not call a regular expression kind "Perl-style" or "Perl-compatible"; describe what it does instead.
- Assume the reader ran `set -o vi` as their first command, so the prompt uses vi keys. Do not teach Emacs-style prompt or history keys (such as `Ctrl-A` and `Ctrl-E`), and write examples for vi mode.
- Keep `bash -c '...'` in the `bash` entry. It is a mandatory idiom, because it is how an AI agent runs every command. When an example depends on what an agent ran, write it as `bash -c '...'`, with single quotes.
- When a command or idiom is especially common in what AI agents write, add a one-sentence callout in its entry, in this form: `> **Agents use this:** what they run, and what it does.` Keep it short, and only use it for things readers will really see. The frequency is a judgment from experience, not a measurement, so do not claim numbers.
- End the entry of any command that changes, runs or reads files with the "Still failing?" callout, which points to the FAQ question "Why Does a Command Fail When Everything Looks Right?". Do not explain the rare causes in the entry.

## Concept Index

Every idea that an entry introduces or first explains must also be listed in the [concept index](concepts.md), so a reader can look it up by the idea and not only by the command.

- Add a row to the table in `concepts.md` in the same change that adds the entry. The row names the concept and links to the entry and the section where it is first introduced.
- When a later entry teaches more about a concept that is already listed, update that row to point to both places.
- Keep the table in alphabetical order, and check that each link still lands on a real heading.
- Name a concept the way a reader would look for it, and include the symbol when it has one, such as `{1..10}` or `?`.

## Deep Dives

A few tools are too big for one entry. The full list is in `deep-dives.md`, and it includes `find`, `sed`, `awk`, `bash`, containers, `vim`, `tmux`, OpenCode, Claude Code, Python, Go, `git` and `systemd`. Each gets a separate document and a mini-series of its own, listed in `deep-dives.md`. The ones that are commands in the field guide also keep a short entry in `README.md`.

- Write the short entry under the same rules as any other entry, and end it with a link to the deep dive.
- Do not put the deep dive's content into the short entry. If a use is uncommon, it belongs in the deep dive.
- Put each deep dive in its own file, named for the tool (such as `find.md`), and add it to `deep-dives.md`.

## Everything Findable

Anything that can appear in a shell command, especially one an AI agent writes, must be findable in the Commands column of `command-groups.md`. That includes programs, built-ins and keywords, and also punctuation and special values such as `|`, `&&`, `||`, `;`, `:`, `$?`, `>` and `2>&1`. Some are not programs. They still get a row, in the group for what they do.

- Add a new one to `command-groups.md` in the same change that first uses it in an entry.
- Write it in backticks. For a pipe character inside a table, write `<code>&#124;</code>`, because `\|` shows the backslash on the published site, and a plain `|` splits the cell on GitHub.
- Do not skip one because it looks too small. `:` is a real built-in, and agents use it.

## Video Coverage

`coverage.md` records what each video taught, mentioned or promised. After every video, update it from the transcript in the `videos` repository: add the video, set what was taught, and add anything mentioned or promised (quote the words). Build the next video's list with `tools/next-list`, and do not plan an item that is already taught.
