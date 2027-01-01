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

## Video Transcripts

Each video in the series has a transcript, but it is not in this repository. The transcripts are in the separate `videos` repository, at `~/repos/github.com/rwxrob/videos` on this machine (`rwxrob/videos` on GitHub). The files are named for the YouTube video ID, not for the title, so a search by title finds nothing.

- `data/YT<VIDEO-ID>.md` has the title, description and chapters, and then the transcript with a `[HH:MM:SS]` time at the start of every line.
- `data/YT<VIDEO-ID>.srt` is the same transcript as a subtitle file.

| Episode | Video ID | Transcript |
|---|---|---|
| 1 | `8ga8vx_qxwg` | `data/YT8ga8vx_qxwg.md` |
| 2 | `Jhr_cF4ww08` | `data/YTJhr_cF4ww08.md` |

- To find an episode that is not in the table, search the `data/` folder of the `videos` repository for words from the video, for example `grep -l 'day two' data/*.md`.
- If that repository is not on the machine, read a file on GitHub at `https://github.com/rwxrob/videos/blob/main/data/YT<VIDEO-ID>.md`.
- Add a row to the table in the same change that adds a new episode to the guide. Do not copy transcript text into this repository.
