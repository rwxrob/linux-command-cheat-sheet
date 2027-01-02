# Tracks

The field guide is the base. Other tracks depend on it heavily but are not part of it. Each track has its own repository, its own playlist and its own order, and it points back to the guide for the commands it uses, instead of teaching them again. A planning notebook, not part of the guide, so the site does not publish it.

## How a Track Differs from the Guide

| | Field guide | A track |
| --- | --- | --- |
| **Teaches** | One command or idea at a time, in the order a beginner needs | A goal, using the commands the guide already taught |
| **Assumes** | Nothing | The parts of the guide it names below |
| **Keeps out** | Setup that only some readers need | Nothing. It is where that setup lives |
| **Links** | To the FAQ and deep dives | Back to guide entries, and never repeats them |

The rule: if a track needs to explain a command, the command belongs in the guide first. The track then links to it.

## The Tracks

| Track | Repository | Playlist | Needs from the guide |
| --- | --- | --- | --- |
| **Field Guide** | `linux-command-line-field-guide` | 🚀 Linux Command Line Field Guide | Nothing. This is the base. |
| **Dotfiles** | `dot` (the public example). A `dot-private` repo also exists, and its use was not checked. | New. Not made yet. | The whole current field guide, finished first |
| **Agentic Terminal Velocity Boost** | `agentic-terminal-velocity` | 🚀 Agentic Terminal Velocity Boost | The whole current field guide, finished first |
| **Learn to Hack from Zero** | Not checked, but `bandit-notes` and `learn-hacking` exist | 🚀 Learn to Hack from Zero (finished) | Parts 1 to 4 and the networks part (my guess, not checked) |

## Order of Work

Finish the current field guide first. Every command in `learning-order.md` gets an entry and a video before either new track starts. The two tracks can then run side by side, or Dotfiles can come first. After that, the guide grows again.

1. **Finish the field guide.** Everything in the current plan, as it stands.
2. **Dotfiles and Agentic Terminal Velocity Boost.** In parallel, or Dotfiles first. Both point back to the finished guide and never repeat it.
3. **Advanced administration.** The field guide comes back with more commands, for admin work that a beginner does not need. They are added as new parts after the current ones, in the same style, so nothing already taught has to change.

### Why This Order

- **Nothing waits on a half-finished base.** A track that says "see the guide" needs the entry to exist. Finishing first means every link works.
- **Dotfiles can lead.** It is the smaller of the two tracks, and the agent track benefits from a reader who already has a tidy shell. Doing them in parallel is also fine.
- **The admin commands come last on purpose.** They are the ones most people never need, so the guide earns them after its main job is done.

### Candidates for Advanced Administration

Not decided. They are only named so they are not lost. Each would be judged by the same rule as any command: the most useful uses, and nothing rare.

| Area | Possible commands and files |
| --- | --- |
| Users and groups | `useradd`, `usermod`, `groupadd`, `visudo`, `last`, `w`, `who` |
| Services and logs | `systemctl`, `journalctl`, `dmesg` |
| Disks and filesystems | `lsblk` (already planned), `blkid`, `fstab`, `LVM`, `mkswap` |
| Network and firewall | `ufw`, `nft`, `iptables`, `ip` routes, `dig`, `resolvectl` |
| Performance | `vmstat`, `iostat`, `sar`, `lsof` (already planned), `sysctl` |
| Kernel and hardware | `lsmod`, `modprobe`, `lspci`, `lsusb`, `uname` |
| Security | SELinux and AppArmor tools, `ss` (already planned), `fail2ban-client` |
| Backup | `rsync` (already planned), `tar` (already planned), `dump`, `borg` |

Several of these show up in the "Still failing?" checklist, so the guide already points toward them.

## Dotfiles

**What it is.** How to keep your own shell setup in a repository, so any new computer feels like yours in a few minutes. It is not about what the commands do. It is about where you keep the choices you make about them.

**Why it is separate.** The guide teaches `alias`, `export`, `source`, `function`, `ln` and `set -o vi` one at a time. A reader should not have to set up a repository of their own to learn any of them. Dotfiles is what you do with them after you know them.

**What it needs from the guide.** All of it, finished first. The parts that matter most are files and folders (Part 1), editing files (Part 2), `git` and `gh` setup (Part 3), shell habits (Part 6: `alias`, `export`, `source`, `history`, `set -o vi`) and the scripts part (`function`, `$1`, `[[`). It also needs `ln -s`, which sits in the disks part.

**What the guide keeps out, and the track covers:**

- **Hidden files.** Where `.bashrc` and `.bash_profile` are read, and the order. This trips up beginners, and it is why the guide teaches `~/.inputrc` for the vi keys.
- **Load order.** What runs for a login shell against an interactive one, and the interactive check at the top of `bashrc`.
- **Symlinks.** A setup script that links the repo into your home folder with `ln -s`.
- **`PATH`.** Putting your own `bin` folder on it, and why a function like `pathappend` helps.
- **The prompt.** `PS1`, and why untrusted values (a folder or a branch name) must never be expanded twice.
- **Your own aliases and functions.** `cdd`, `clone`, `ghnew` and the small scripts in `bin`.
- **Readline.** `~/.inputrc`, shared by every program built on the same line editor.
- **Secrets.** A private repository for keys and tokens, and a `~/.env` that is never committed.
- **Machines.** One file of values per computer, and a setup that works on Linux, macOS and WSL2.

**What is already written.** `dot-commands.md` lists every alias, function and script in your `dot` repo. That list belongs to this track.

**To decide.** A name and a playlist. The first video could be "Make your own dotfiles repo."

## Agentic Terminal Velocity Boost

**What it is.** From `SERIES.md`: learn the terminal by reading the Unix pipelines an agent runs, and have the agent teach while it works. It is a 2027 goal.

**Why it is separate.** It teaches a skill (reading and steering an agent's commands) that the guide only makes possible.

**What it needs from the guide.** All of it, finished first. The parts that matter most are Parts 1 to 4: files, redirection and pipes, text tools, `grep`, `sed`, `awk`, `find`, and the "Combine and chain commands" and "Redirect input and output" groups. It also needs the GitHub setup video, so it can point there and not repeat the setup.

**What the guide keeps out, and the track covers:**

- How to start and steer OpenCode and Claude Code (each has a deep dive planned).
- Reading an agent's Python (`python3 -c`, `python3 -m json.tool` and `python3 - <<'PY'`), which it often uses for structured data.
- Reading an agent's command line: what every `|`, `&&`, `||`, `;`, `:`, `$?`, `>`, `2>&1` and `$( )` in it means.
- The rules files (`AGENTS.md` and `CLAUDE.md`) and the "Still failing?" checklist.
- Approving a command, and spotting a dangerous one before it runs.

**The link to the guide.** The "Everything Findable" rule exists for this track. An agent's command must be findable in the Commands column, even punctuation like `:`.

## Learn to Hack from Zero

**Status.** Finished, at level 33 of the OverTheWire Bandit game. No more videos are planned.

**Relation to the guide.** The guide plans `nmap`, `strings`, `xxd`, `base64` and `ssh`, which that kind of game uses.

## What to Change Because of This

- Keep `dot-commands.md` out of the field guide's published pages. It already is.
- Do not put `.bashrc` load order or symlink setup in the guide. Teach `set -o vi` as the first command, and `~/.inputrc` to keep it, and stop there.
- When a guide entry needs a dotfile example, write one line and link to the track.
