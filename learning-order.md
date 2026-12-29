# Learning Order

A proposed order for the commands in [command-ideas.md](command-ideas.md), from most important to learn and building one step at a time. A planning notebook, not part of the guide, so the site does not publish it.

## How the Order Was Chosen

1. **Each command only uses what came before it.** A command comes after the commands and ideas it needs, such as `cp` after wildcards, or `sed` after `grep`.
2. **Related commands sit together.** Redirection and text tools, files, permissions and so on are grouped into parts, so readers learn one idea and then use it several times.
3. **The most important come first inside each part.** The worth ratings come from the ideas list (Core, Useful, Niche).
4. **Skip? commands are at the end.** They are named only to say why they matter less.

The step numbers are only for this planning list. They are not file names.

## Already Covered

The guide's current order is `type`, `man`, `help`, `info`, `more`, `less`, `cat`, `echo`, `printf`, `xargs`, `pwd`, `cd`, `ls` and `bash`. Along the way it explains [redirection and pipelines](README.md#redirection-and-pipelines), [variables](README.md#variables), [quoting](README.md#quoting), [command substitution](README.md#command-substitution) and [arguments](README.md#arguments). Everything below builds on these.

Note that `xargs` comes before `pwd` and `cd` in the guide. That is fine for the reader but worth a look if the order is ever reshuffled.

**Also covered in passing:** `tac` and `bat` (the "Related" section of `cat`), and `which` (a note in `type`). They have no step of their own.

**Planned addition:** `tee` goes in the guide right after `more` and `less`, so the order becomes `more`, `less`, `tee`, `cat` and so on. It was missed in the first stream, so it is taught out of order at the start of the next stream, as a callback to the pagers. Its entry points ahead to the redirection and pipelines section under `cat`.

**Also missed, now added to the entries:** `man -k` and `man -f` (with `apropos`, `whatis` and `tldr`) in the `man` entry, and `tree` in the `ls` entry. They are taught in a short catch-up at the start of the next stream, with `tee`, before the new commands.

## Part 1: Files and Folders

Builds on `ls`, `cd` and `pwd`. This is the first thing a new reader needs to do with a computer.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 1 | `mkdir` | The easiest way to make something to practice on. | Core |
| 2 | `tree` | Draw the folders just made. Right after `mkdir`, so readers can see the playground grow. Needs installing. | Useful |
| 3 | `touch` | Makes files to practice on. Introduces brace ranges: `touch file{1..10}.txt`, shown with `echo` and `printf '%s\n'` first. Brings back `printf`. | Core |
| 4 | `seq` | The partner to brace ranges: `seq 10`, `seq 1 2 10` and `seq -w 8 11`. After `touch`. | Useful |
| 5 | `mv` | Teaches the wildcards `*`, `?` and `[ ]` on the ten files from `touch`, then the comma form `some.{old,new}`. Each is shown with `echo` first. | Core |
| 6 | `cp` | Reuses the wildcards from `mv`, and adds `file.txt{,.bak}`. | Core |
| 7 | `rm` | After `mv` and `cp`, so wildcards are known and the warning about no trash can makes sense. | Core |
| 8 | `file` | Looks at what a file is. Builds on `ls`. | Useful |
| 9 | `nano` | The first editor. Readers can now make and change files. | Useful |
| 10 | `vi`, `vim`, `nvim` | The editor found on every server. Open, edit, save and quit. `nvim` uses the same keys, so it is one extra paragraph. | Core |

## Part 2: Pipes and Text

Builds on `cat` and the entry on redirection and pipelines. The most useful part of the whole guide. Each command takes text in and gives text out, so they combine.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 11 | `head`, `tail` | The simplest pipe filters. After `cat` and `less`. | Core |
| 12 | `nl` | Numbers any lines, so a line can be named by number. After `head` and `tail`, before `wc`. | Useful |
| 13 | `wc` | Counts the output of anything before it. | Useful |
| 14 | `sort` | A filter that changes the order. | Useful |
| 15 | `uniq` | Needs `sort` first. | Useful |
| 16 | `grep` | Search lines. Builds on pipes and wildcards. | Core |
| 17 | `fzf` | Pick from a list by typing, the partner to `grep`. Needs installing. | Core |
| 18 | `cut` | Take a column out of lines. After `grep`. | Useful |
| 19 | `paste` | Does the opposite of `cut`: glues lines together. Needs pipes and `cut`. | Useful |
| 20 | `tr` | Swap or delete characters. After `cut`. | Niche |
| 21 | `column` | `column -t` tidies the output of the line parsers before it. After `cut`, `paste` and `tr`. | Useful |
| 22 | `diff` | Compare two files. Needs the idea of lines from earlier steps. | Useful |
| 23 | `sed` | Find and replace. Needs `grep` patterns. | Core |
| 24 | `awk` | Columns and simple calculations. After `sed` and `cut`. | Useful |
| 25 | Chop and print | A capstone, not a command. Take lines apart with `cut`, `tr` and `awk`, then print them in neat columns with `xargs` and `printf`, or with `awk` and its own `printf`. Needs `xargs` and `printf` from the first stream. | Core |
| 26 | `find` | Search for files by name, type and age. Needs wildcards, `grep` and `xargs`. | Core |
| 27 | `fd` | A friendlier `find`, as `rg` is to `grep`. After `find`. Needs installing. | Useful |
| 28 | `rg` | A faster `grep`. After `grep` and `find`. Needs installing. | Core |
| 29 | `jq` | `grep` and `sed` for JSON. Used with `curl` later. Needs installing. | Useful |
| 30 | `yq` | `jq` for YAML. A mention next to `jq`. Needs installing. | Niche |

## Part 3: Shell Habits

Builds on `type`, `echo` and variables. These make the shell faster and easier to live in.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 31 | `tldr` | A revisit of `man`: a few common examples first. Needs installing. | Useful |
| 32 | `alias` | Directly follows `type`, which names aliases. | Useful |
| 33 | `command` and `\NAME` | The way to skip an alias. Needs `alias`. | Useful |
| 34 | `which` | A "see also" to `type`. After `alias` and `command`. | Useful |
| 35 | `history` | Ctrl-R is the real prize. After the keyboard habits from the first entries. | Useful |
| 36 | `clear` | Tiny. Pairs with `history` as everyday habits. | Niche |
| 37 | `date`, `cal` | Easy commands. `date` also helps in scripts, and `cal` is a fun first one. | Useful |
| 38 | `printenv`, `env`, `set` | Look at the variables the shell already knows, then run a command with changed ones. Needs variables. | Useful |
| 39 | `export` | Passes a variable to programs you start. Needs `printenv`, `env` and `set`. | Core |
| 40 | `source` | Runs a file in the current shell. Needs `export` and an editor. | Useful |

## Part 4: Who Can Do What

Builds on `ls`, because `ls -l` shows permissions. Introduce permissions as a concept first, then the commands.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 41 | `id` | Who you are. Needs nothing else. | Niche |
| 42 | `chmod` | Needs `ls -l` and an idea of owners. | Core |
| 43 | `sudo` | Needs permissions to make sense of why. | Core |
| 44 | `su` | Right after `sudo`. Teach `sudo su -`. | Useful |
| 45 | `chown`, `chgrp` | Needs `sudo`. | Niche |
| 46 | `umask` | Explains the default permissions seen with `ls -l`. | Niche |
| 47 | `passwd` | Needs `sudo` for other users. | Niche |

## Part 5: Running Programs

Builds on pipes (to filter `ps`) and permissions (to stop things).

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 48 | `ps` | See what is running. Filter with `grep`. | Core |
| 49 | `jobs`, `bg`, `fg` | Run and move programs in the background. Needs `ps`. | Useful |
| 50 | `kill`, `killall` | Stop a program. Needs `ps` to find it. | Core |
| 51 | `top` | A live version of `ps`. | Useful |
| 52 | `htop` | A friendlier `top`. After `top`. Needs installing. | Useful |
| 53 | `shutdown` | Needs `sudo`. | Niche |

## Part 6: Disks, Sizes and Links

Builds on files, `sort` and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 54 | `df`, `du` | Size of disks and folders. Pair with `sort`. | Useful |
| 55 | `ncdu` | Browse what is using the disk. After `du`. Needs installing. | Useful |
| 56 | `free` | Memory, the same idea as `df`. | Niche |
| 57 | `ln` | Needs paths and folders understood well. Hard links come last. | Useful |
| 58 | `stat` | Every detail of a file, after `ls -l` and `ln`. | Niche |
| 59 | `lsblk` | See drives. Needs `df`. | Useful |
| 60 | `mount`, `umount` | Needs `lsblk` and `sudo`. | Niche |
| 61 | `md5sum`, `sha256sum` | Check a file is not changed. Needs only files. | Useful |
| 62 | `fdisk`, `mkfs`, `fsck`, `dd` | Dangerous. Last, with warnings. Needs everything before it. | Niche |

## Part 7: Archives and Packages

Builds on files, pipes and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 63 | `gzip`, `bzip2` | Squash one file. | Useful |
| 64 | `tar` | Bundles folders. Uses `gzip`. | Core |
| 65 | `zip`, `unzip` | The version for sharing with Windows. | Useful |
| 66 | `apt` | Install tools. Needs `sudo`. | Core |
| 67 | `apt-get` | The older, steadier twin of `apt`, common in scripts. After `apt`. | Useful |
| 68 | `dpkg` | The lower layer under both. After `apt` and `apt-get`. | Useful |
| 69 | `dnf`, `yum`, `rpm` | The same ideas as `apt` on other systems. | Niche |

## Part 8: Networks and Remote Work

Builds on everything above, especially text tools and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 70 | `ping` | The simplest network test. | Core |
| 71 | `ip` | Your own addresses and routes. After `ping`. | Useful |
| 72 | `curl` | Web pages and APIs. Pipes into `jq` and `grep`. Needs installing on a few systems. | Core |
| 73 | `wget` | Saves a file. After `curl`. | Useful |
| 74 | `ss`, `netstat` | Open ports. Needs `ip` and `sudo`. | Niche |
| 75 | `traceroute` | Path to a computer. After `ping`. | Niche |
| 76 | `ssh` | Log in to another computer. Needs permissions and network ideas. | Core |
| 77 | `scp`, `sftp`, `rsync` | Copy files over `ssh`. | Useful |
| 78 | `tmux` | Keeps sessions alive over `ssh`. Needs `ssh` and background jobs. Needs installing. | Core |
| 79 | `lynx`, `w3m` | Browse in the terminal. After `curl`. Needs installing. | Niche |
| 80 | `screen` | The older `tmux`. Last. | Niche |

## Part 9: Shell Scripts

Builds on all of it. A script is just commands saved in a file, so this part comes last.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 81 | Shebang and `chmod +x` | Needs `chmod`, an editor and `source`. | Core |
| 82 | `if`, `test`, `[[` | Needs exit codes and variables. | Core |
| 83 | `read` | Input from the keyboard. | Useful |
| 84 | `while`, `until` | Needs `if`. | Core |
| 85 | `for` | Needs lists and wildcards. | Core |
| 86 | `case` | Needs `if`. | Useful |
| 87 | Functions | Needs everything above. | Core |
| 88 | `shift`, `getopts` | Handle arguments. Needs arguments from `printf`. | Useful |
| 89 | `declare`, `let`, arrays | Types and lists. Needs variables. | Useful |
| 90 | `trap`, `wait` | Clean up and wait. Needs functions. | Niche |
| 91 | `make` | Running tasks from a file. Needs scripts and wildcards. | Useful |
| 92 | `bc` | Math with decimals. | Niche |

## Probably Skip

These are named in the ideas list as **Skip?** and have no step. Mention them only to say why newer tools replaced them, or leave them out.

- `apropos`, `whatis`
- `cdrecord`, `genisoimage`
- `ftp`, `lftp`
- `aspell`, `expand`, `unexpand`
- `fold`, `fmt`, `pr`, `groff`
- `lpr`, `lpstat`, `lpq`, `cancel`, `a2ps`
- `pstree`, `vmstat`, `xload`, `tload`
- `mkfifo`
