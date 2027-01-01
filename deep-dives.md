# Deep Dives

Some commands and tools are too big for one entry in the field guide. Each of these gets a **document of its own** and a **mini-series**, which is a small playlist inside the larger field guide playlist. A planning notebook, not part of the guide, so the site does not publish it.

## How a Deep Dive Fits

| Piece | What it is |
| --- | --- |
| **Field guide entry** | A short entry in `README.md`, like any other command. It follows the "What Goes in an Entry" rule: the most useful ways to use it, nothing else. It ends by pointing to the deep dive. |
| **Deep dive document** | A separate Markdown file with the full lesson, in the same plain words and reading level. It starts where the short entry stops. |
| **Mini-series** | A playlist of videos that walks through the document, a part at a time. |
| **Field guide playlist** | The main playlist. The short entry's video goes in it as usual, and it names the mini-series as the next stop. |

The short entry is still taught in order, so a reader who stops there has what they need most. The deep dive is for people who want to go further.

## When Something Gets a Deep Dive

A tool gets its own document and series when at least two of these are true:

- It is a language or a whole program, not a single job (`awk`, `bash`, `vim`).
- It would take more than about 20 minutes of a stream to teach well.
- People use it for years and keep learning more of it.
- Its examples need several steps built on each other.

Everything else stays an entry.

## The List

| Deep dive | Why it needs its own | Short entry first | Where it fits in the order | Builds on |
| --- | --- | --- | --- | --- |
| `find` | Many tests, actions and ways to combine them. | `find` in Part 2 | Right after the short `find` entry. | `grep`, wildcards, `xargs` |
| `sed` | A small language for editing streams of text. | `sed` in Part 2 | Right after the short `sed` entry. | `grep`, regular expressions |
| `awk` | A full text-processing language. | `awk` in Part 2 | After `sed`, and after "Chop and print". | `sed`, `cut`, `printf` |
| `bash` itself | The shell is a language: expansion, quoting, loops, functions. | `bash` (already covered) | After shell scripts, with the scripting part. | Everything above |
| Containers: `podman` and `docker` | A new way to run programs, with its own ideas. | Short entries in the install and packages part | After packages and networking. | `ps`, `ssh`, `curl`, `apt` |
| `vim` and `nvim` | A whole editor with its own way of working. | `vi`, `vim`, `nvim` in Part 1 | After the short entry, but taught later as skills grow. | The short entry, `sed` |
| `tmux` | Sessions, windows and panes, plus a config file. | `tmux` in the networks part | After `ssh`. | `ssh`, jobs |
| OpenCode | An AI coding agent in the terminal. Setup, rules files and tools. | None, or a short entry in the install list | After scripting and networking. | `curl`, `ssh`, shell scripts |
| Claude Code | The same ideas with a different tool. | None, or a short entry in the install list | Right after OpenCode, as a comparison. | OpenCode |
| Python | A programming language on top of the command line. | None | After shell scripts, as the next step up. | Shell scripts, `venv` ideas |
| Go | A compiled language that builds one small program you can copy anywhere. Many command line tools are written in it. | None | After Python, as the compiled counterpart. | Shell scripts, `make`, Python |
| Regular expressions | A pattern language that `grep`, `sed` and `awk` all share. Learning it once pays off three times. | A short concept entry under `grep` | After `grep` and `diff`, right before the `sed` deep dive, since `sed` and `awk` use it. Open with a short recap of what `grep` already showed. | `grep`, wildcards |
| `git` | Version control: history, branches and undoing mistakes. Used all day by anyone who writes code. Large enough to be a series. | `git`, short entry | A short setup comes right after editing files, in the fourth video. The full deep dive is after networks, since remotes need `ssh` keys. | Files, `diff`, `ssh` |
| `gh` | GitHub from the terminal: pull requests, issues and repositories. A series of its own, because it adds ideas `git` does not have. | `gh`, short entry | A short setup comes in the same video as `git`. The full deep dive is right after the `git` deep dive. | `git`, `ssh`, `curl` |
| `ssh` beyond the basics | Keys, a config file and tunnels. The basics stay a short entry. | `ssh` in the networks part | Right after the short `ssh` entry. | `ssh`, permissions |
| `jq` | A small language for JSON, which most web services speak. | `jq` in Part 2 | After `curl`. | `curl`, `grep` |
| `systemd` and `journalctl` | Starting services, timers and reading logs. Your `later` script is built on a systemd timer. | None, or short entries | After processes and packages. | `ps`, `sudo`, `apt` |
| `make` | Run tasks and build things from a file of rules. | `make` in the scripts part | After shell scripts. | Shell scripts, wildcards |

## Rough Outlines

Each outline is only a start. It is the order the parts could come in, not a promise.

### `find`

1. Names, types and sizes: `-name`, `-type`, `-size`.
2. Times and owners: `-mtime`, `-newer`, `-user`.
3. Doing something with the results: `-exec`, `-delete` and `xargs`, safely.
4. Real jobs: clean up old files, find the big ones, search a project.

### `sed`

1. Find and replace: `s/old/new/` and the flags.
2. Lines by number and by match: addresses, `-n` and `p`.
3. Delete, insert and change lines.
4. Editing files in place with `-i`, and doing it safely.

### `awk`

1. Fields and patterns: `$1`, `-F` and `NR`.
2. Variables, math and `printf`.
3. Counting and totals by key.
4. A short awk program in a file.

### `bash` Itself

1. How the shell reads a line: expansion, quoting and word splitting, in order.
2. Scripts: `if`, loops, `case` and functions.
3. Working with files and arguments safely.
4. Making a script robust: exit codes, `set` options and `trap`.

### Containers: `podman` and `docker`

1. What a container is, and an image against a container.
2. `run`, `ps`, `logs` and `exec`.
3. Building your own image.
4. Volumes, ports and compose. Cover how `podman` differs, since it runs without a background service by default.

### `vim`, `nvim`

1. Survive: open, move, edit, save and quit.
2. Modes, motions and operators.
3. Search, replace and registers.
4. Macros, splits, a config file and, for `nvim`, plugins.

### `tmux`

1. Sessions, windows and panes.
2. Detach, attach and keep a session over `ssh`.
3. The config file and key bindings.

### OpenCode and Claude Code

1. Install, sign in and a first prompt.
2. Rules files (`AGENTS.md` for OpenCode, `CLAUDE.md` for Claude Code), tools and permissions.
3. Real workflows: fix a bug, write a script, review a change.
4. Side by side: where the two differ.

### Python

1. Run Python: the prompt, a script file and `python3 -c`.
2. Variables, lists and loops, compared with the same job in Bash.
3. Files, arguments and the standard library.
4. Environments and packages with `venv` and `uv`.
5. Call it from the shell, and back.

### Go

1. Install Go, then `go run` for a first program and `go build` for a program file.
2. Modules: `go mod init`, packages and imports.
3. The standard library and a small command line tool: arguments, files and exit codes.
4. Tests and tooling: `go test`, `go fmt` and `go vet`.
5. Build for other systems with `GOOS` and `GOARCH`, and install with `go install`.

### Regular Expressions

1. Literal characters, `.`, `*` and anchors (`^` and `$`), tried with `grep`.
2. Character classes `[ ]`, and `grep -E` for `+`, `?`, `|` and groups.
3. The same patterns in `sed` and `awk`, and where they differ.
4. Common patterns: numbers, dates, email-like text and IP addresses.

### `git`

1. Make a repository, then `status`, `add`, `commit`, `log` and `diff`.
2. Branches: make one, switch, merge and delete.
3. Remotes: `clone`, `fetch`, `pull` and `push`.
4. Undo mistakes safely: `restore`, `reset`, `revert` and `reflog`.
5. Sign your commits.

### `gh`

1. Sign in, then make and clone a repository.
2. Pull requests: open, check out, review and merge with squash.
3. Issues and releases.
4. Settings and rules for a repository, such as protecting the main branch.
5. `gh api`, for anything else.

### `ssh` Beyond the Basics

1. Keys: make one, copy it to a server and stop typing passwords.
2. The config file, with short names for hosts.
3. Port forwarding and tunnels.
4. Copying files with `scp`, `sftp` and `rsync` over `ssh`.

### `jq`

1. Print and pretty-print: `jq .`
2. Pick fields and index into lists.
3. Filter and reshape with `select`, `map` and building new objects.
4. Pipe from `curl` and turn the result into plain text for the shell.

### `systemd`, `journalctl`

1. Services: `systemctl status`, `start`, `stop` and `enable`.
2. Reading logs with `journalctl`, by unit, time and priority.
3. Timers, as a modern `cron`.
4. Writing a small unit file of your own.

### `make`

1. A `Makefile` with a target and a recipe.
2. Dependencies, variables and a default target.
3. Wildcards, pattern rules and `.PHONY`.
4. Using it to run a project's everyday tasks.
