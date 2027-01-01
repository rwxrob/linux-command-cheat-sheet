# Learning Order

A proposed order for the commands in [command-ideas.md](command-ideas.md), from most important to learn and building one step at a time. A planning notebook, not part of the guide, so the site does not publish it.

## How the Order Was Chosen

1. **Each command only uses what came before it.** A command comes after the commands and ideas it needs, such as `cp` after wildcards, or `sed` after `grep`.
2. **Related commands sit together.** Redirection and text tools, files, permissions and so on are grouped into parts, so readers learn one idea and then use it several times.
3. **The most important come first inside each part.** The worth ratings come from the ideas list (Core, Useful, Niche).
4. **Skip? commands are at the end.** They are named only to say why they matter less.
5. **Big tools get a deep dive.** Tools too big for one entry, such as `find`, `sed`, `awk`, `bash`, containers, `vim`, `tmux`, OpenCode, Claude Code, Python, Go, `git` and `systemd`, get a document and a mini-series of their own. The ones that are commands keep a short entry here. See [deep-dives.md](deep-dives.md).

The big picture, in five stages: **navigation** (done), **files and redirection of text streams**, **editing files**, **text stream manipulation**, then **everything else**. Each stage builds on the one before it.

The step numbers are only for this planning list. They are not file names.

## Already Covered

The guide's current order is `type`, `man`, `help`, `info`, `more`, `less`, `cat`, `echo`, `printf`, `xargs`, `pwd`, `cd`, `ls` and `bash`. Along the way it explains [redirection and pipelines](README.md#redirection-and-pipelines), [variables](README.md#variables), [quoting](README.md#quoting), [command substitution](README.md#command-substitution) and [arguments](README.md#arguments). Everything below builds on these.

Note that `xargs` comes before `pwd` and `cd` in the guide. That is fine for the reader but worth a look if the order is ever reshuffled.

**Taught on stream so far, by the 2026-12-29 command list:** `tee`, `tree`, `mkdir`, `touch`, `seq`, `mv`, `cp`, `rm`, `file`, `head`, `tail`, `wc`, `sort`, `uniq` and `grep`. That is steps 1 to 12 and 15. Their entries are now written.

**Also covered in passing:** `tac` and `bat` (the "Related" section of `cat`), and `which` (a note in `type`). They have no step of their own.

**Planned addition:** `tee` goes in the guide right after `more` and `less`, so the order becomes `more`, `less`, `tee`, `cat` and so on. It was missed in the first stream, so it is taught out of order at the start of the next stream, as a callback to the pagers. Its entry points ahead to the redirection and pipelines section under `cat`.

**Also missed, now added to the entries:** `tree` in the `ls` entry. It is taught in a short catch-up at the start of the next stream, with `tee`, before the new commands. `man -k`, `man -f`, `apropos` and `whatis` were considered and left out, because an agent finds commands better and the index they read is often empty.

## Part 1: Files and Text Streams

Builds on `ls`, `cd`, `pwd` and the entry on redirection and pipelines. First make, copy and remove files, then look at a stream of text as it passes: the first lines, the last lines, a count, sorted and with repeats removed. Nothing here changes the text itself.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 1 | `mkdir` | The easiest way to make something to practice on. | Core |
| 2 | `tree` | Draw the folders just made. Right after `mkdir`, so readers can see the playground grow. Needs installing. | Useful |
| 3 | `touch` | Makes files to practice on. Introduces brace ranges: `touch file{1..10}.txt`, shown with `echo` and `printf '%s\n'` first. Brings back `printf`. | Core |
| 4 | `seq` | The partner to brace ranges: `seq 10`, `seq 1 2 10` and `seq -w 8 11`. After `touch`. | Useful |
| 5 | `mv` | Teaches the wildcards `*`, `?` and `[ ]` on the ten files from `touch`, then the comma form `some.{old,new}`. Each is shown with `echo` first. Say clearly that wildcards are not regular expressions. | Core |
| 6 | `cp` | Reuses the wildcards from `mv`, and adds `file.txt{,.bak}`. | Core |
| 7 | `rm` | After `mv` and `cp`, so wildcards are known and the warning about no trash can makes sense. | Core |
| 8 | `file` | Looks at what a file is. Builds on `ls`. | Useful |
| 9 | `head`, `tail` | The simplest pipe filters. After `cat` and `less`. `tail -f` follows a growing file, like `less +F`. | Core |
| 10 | `wc` | Counts the output of anything before it. | Useful |
| 11 | `sort` | A filter that changes the order. | Useful |
| 12 | `uniq` | Needs `sort` first. | Useful |

## Part 2: Editing Files

Builds on files and folders. Readers can now make files and look at text, so next they learn to change a file by hand.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 13 | `nano` | The first editor. Readers can now make and change files. | Useful |
| 14 | `vi`, `vim`, `nvim` | The editor found on every server. Open, edit, save and quit. `nvim` uses the same keys, so it is one extra paragraph. | Core |

## Part 3: Text Stream Manipulation

Builds on `cat`, the entry on redirection and pipelines and the tools in Part 1. The most useful part of the whole guide. Each command takes text in and gives changed text out, so they combine. Select lines first, then cut them apart, then rewrite them.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 15 | `grep` | Search lines. Builds on pipes and wildcards. Keep the entry short: literal text, `.`, `*`, `^`, `$` and `-E`, then a link to the regular expressions deep dive. | Core |
| 16 | `fzf` | Pick from a list by typing, the partner to `grep`. Needs installing. | Core |
| 17 | `cut` | Take a column out of lines. After `grep`. | Useful |
| 18 | `paste` | Does the opposite of `cut`: glues lines together. Needs pipes and `cut`. | Useful |
| 19 | `tr` | Swap or delete characters. After `cut`. | Niche |
| 20 | `column` | `column -t` tidies the output of the line parsers before it. After `cut`, `paste` and `tr`. | Useful |
| 21 | `diff` | Compare two files. Needs the idea of lines from earlier steps. | Useful |
| 22 | Regular expressions | A deep dive, not a command. Right before `sed`, since `sed` and `awk` use them all the time. Open with a short recap of what `grep` already showed. | Core |
| 23 | `sed` | Find and replace. Needs regular expressions. | Core |
| 24 | `awk` | Columns and simple calculations. After `sed` and `cut`. | Useful |
| 25 | Chop and print | A capstone, not a command. Take lines apart with `cut`, `tr` and `awk`, then print them in neat columns with `xargs` and `printf`, or with `awk` and its own `printf`. Needs `xargs` and `printf` from the first stream. | Core |
| 26 | `find` | Search for files by name, type and age. Needs wildcards, `grep` and `xargs`. | Core |
| 27 | `fd` | A friendlier `find`, as `rg` is to `grep`. After `find`. Needs installing. | Useful |
| 28 | `rg` | A faster `grep`. After `grep` and `find`. Needs installing. | Core |
| 29 | `jq` | `grep` and `sed` for JSON. Used with `curl` later. Needs installing. | Useful |
| 30 | `yq` | `jq` for YAML. A mention next to `jq`. Needs installing. | Niche |

## Part 4: Bytes and Encodings

Builds on pipes, `tr` and `printf` (`%x` and `\x41` from the first stream). It starts with what text really is, a list of numbers, and then moves to the tools that show and change those numbers. These are filters too, so they chain like the text tools.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 31 | ASCII | A concept, not a command. The first table of letters and numbers. Read it with `man ascii`, and try `printf '%x\n' 65` and `printf '\x41\n'`. Show that `A` is 65, and that a newline is 10 (the `\n` in `printf`). Starts the part, since everything after it uses these numbers. | Core |
| 32 | `xxd` | See the raw bytes of any file, and turn them back with `xxd -r`. `xxd -b` shows them as binary. After ASCII, so readers can match the numbers to the table. | Useful |
| 33 | Unicode and UTF-8 | A concept. Why ASCII was not enough, and how Unicode gives every letter, symbol and emoji a number. UTF-8 is the way those numbers are stored as bytes. Show `printf 'é € \U0001F600\n'`, then `printf 'é' \| xxd` (two bytes, `c3a9`), then `wc -c` against `wc -m` to count bytes against characters. Read `man utf-8` and `man unicode`, and run `locale charmap`. | Core |
| 34 | `iconv` | Convert text from one character set to another, such as `iconv -f latin1 -t utf-8`. After Unicode, since it is the fix for text that shows up as strange symbols. | Niche |
| 35 | `base64` | Turn any bytes into plain ASCII text, and back with `base64 -d`. After ASCII and `xxd`, because it only makes sense once readers know bytes and text are the same thing. Show that it is not secret. | Core |
| 36 | `strings` | Pull readable text out of a binary file. After `xxd`, as the easier way to look. | Useful |
| 37 | `sha256sum` | A fingerprint of a file or of text in a pipe. Moved here from the disks part, since it is a filter. Mention `md5sum` as the older one. | Useful |

## Part 5: Shell Habits

Builds on `type`, `echo` and variables. These make the shell faster and easier to live in.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 38 | `alias` | Directly follows `type`, which names aliases. | Useful |
| 39 | `command` and `\NAME` | The way to skip an alias. Needs `alias`. | Useful |
| 40 | `which` | A "see also" to `type`. After `alias` and `command`. | Useful |
| 41 | `history` | Ctrl-R is the real prize. After the keyboard habits from the first entries. | Useful |
| 42 | `clear` | Tiny. Pairs with `history` as everyday habits. | Niche |
| 43 | `date`, `cal` | Easy commands. `date` also helps in scripts, and `cal` is a fun first one. | Useful |
| 44 | `printenv`, `env`, `set` | Look at the variables the shell already knows, then run a command with changed ones. Needs variables. | Useful |
| 45 | `export` | Passes a variable to programs you start. Needs `printenv`, `env` and `set`. | Core |
| 46 | `source` | Runs a file in the current shell. Needs `export` and an editor. | Useful |

## Part 6: Who Can Do What

Builds on `ls`, because `ls -l` shows permissions. Introduce permissions as a concept first, then the commands.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 47 | `id` | Who you are. Needs nothing else. | Niche |
| 48 | `chmod` | Needs `ls -l` and an idea of owners. | Core |
| 49 | `sudo` | Needs permissions to make sense of why. | Core |
| 50 | `su` | Right after `sudo`. Teach `sudo su -`. | Useful |
| 51 | `chown`, `chgrp` | Needs `sudo`. | Niche |
| 52 | `umask` | Explains the default permissions seen with `ls -l`. | Niche |
| 53 | `passwd` | Needs `sudo` for other users. | Niche |

## Part 7: Running Programs

Builds on pipes (to filter `ps`) and permissions (to stop things).

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 54 | `ps` | See what is running. Filter with `grep`. | Core |
| 55 | `jobs`, `bg`, `fg` | Run and move programs in the background. Needs `ps`. | Useful |
| 56 | `kill`, `killall` | Stop a program. Needs `ps` to find it. | Core |
| 57 | `top` | A live version of `ps`. | Useful |
| 58 | `htop` | A friendlier `top`. After `top`. Needs installing. | Useful |
| 59 | `shutdown` | Needs `sudo`. | Niche |

## Part 8: Disks, Sizes and Links

Builds on files, `sort` and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 60 | `df`, `du` | Size of disks and folders. Pair with `sort`. | Useful |
| 61 | `ncdu` | Browse what is using the disk. After `du`. Needs installing. | Useful |
| 62 | `free` | Memory, the same idea as `df`. | Niche |
| 63 | `ln` | Needs paths and folders understood well. Hard links come last. | Useful |
| 64 | `lsblk` | See drives. Needs `df`. | Useful |
| 65 | `mount`, `umount` | Needs `lsblk` and `sudo`. | Niche |
| 66 | `fdisk`, `mkfs`, `fsck`, `dd` | Dangerous. Last, with warnings. Needs everything before it. | Niche |

## Part 9: File Forensics

Builds on `file`, `ls -l`, `ln`, `ps`, permissions and the bytes and encodings part. File forensics means working out what a file is, where it came from and what a program does, without trusting its name. Two halves: first look at a file, then watch a program run.

### Inspect a File

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 67 | `file` | A revisit. Try `file -i` and files with the wrong extension, to show that the name lies and the contents do not. | Core |
| 68 | `stat` | Every detail of a file: size, owner, times and inode. Moved here from the disks part. After `ls -l` and `ln`. | Useful |
| 69 | `strings`, `xxd` | A short callback to the bytes part, now on unknown files. | Useful |
| 70 | `exiftool` | Reads the hidden details in photos, PDFs and documents. Needs installing. | Useful |
| 71 | `ldd` | Which shared libraries a program needs. | Useful |
| 72 | `readelf` | The structure of a program file. | Niche |
| 73 | `nm` | The names of the functions inside a program. After `readelf`. | Niche |
| 74 | `objdump` | Take a program apart. `objdump -d` shows its machine code as assembly. | Niche |
| 75 | `binwalk` | Finds files hidden inside other files. Needs installing. | Niche |

### Watch a Program Run

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 76 | `lsof` | Which files and network connections a program has open. Builds on `ps`. | Core |
| 77 | `fuser` | Which program is using a file. After `lsof`. | Niche |
| 78 | `strace` | Every request a program makes to the system, such as which files it opens. | Useful |
| 79 | `ltrace` | The same for library calls. After `strace`. Needs installing. | Niche |
| 80 | `gdb` | The standard debugger: run a program a step at a time and look inside it. Needs installing. | Useful |
| 81 | `lldb` | The equivalent of `gdb` from the LLVM tools. Same ideas, different commands. Needs installing. | Niche |
| 82 | `radare2` | A tool for taking apart programs, as `gdb` and `objdump` together. Needs installing. | Niche |

## Part 10: Archives and Packages

Builds on files, pipes and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 83 | `gzip`, `bzip2` | Squash one file. | Useful |
| 84 | `tar` | Bundles folders. Uses `gzip`. | Core |
| 85 | `zip`, `unzip` | The version for sharing with Windows. | Useful |
| 86 | `apt` | Install tools. Needs `sudo`. | Core |
| 87 | `apt-get` | The older, steadier twin of `apt`, common in scripts. After `apt`. | Useful |
| 88 | `dpkg` | The lower layer under both. After `apt` and `apt-get`. | Useful |
| 89 | `dnf`, `yum`, `rpm` | The same ideas as `apt` on other systems. | Niche |

## Part 11: Networks and Remote Work

Builds on everything above, especially text tools and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 90 | `ping` | The simplest network test. | Core |
| 91 | `ip` | Your own addresses and routes. After `ping`. | Useful |
| 92 | `curl` | Web pages and APIs. Pipes into `jq` and `grep`. Needs installing on a few systems. | Core |
| 93 | `wget` | Saves a file. After `curl`. | Useful |
| 94 | `ss`, `netstat` | Open ports. Needs `ip` and `sudo`. | Niche |
| 95 | `traceroute` | Path to a computer. After `ping`. | Niche |
| 96 | `ssh` | Log in to another computer. Needs permissions and network ideas. | Core |
| 97 | `scp`, `sftp`, `rsync` | Copy files over `ssh`. | Useful |
| 98 | `tmux` | Keeps sessions alive over `ssh`. Needs `ssh` and background jobs. Needs installing. | Core |
| 99 | `lynx`, `w3m` | Browse in the terminal. After `curl`. Needs installing. | Niche |
| 100 | `screen` | The older `tmux`. Last. | Niche |

## Part 12: Shell Scripts

Builds on all of it. A script is just commands saved in a file, so this part comes last.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 101 | Shebang and `chmod +x` | Needs `chmod`, an editor and `source`. | Core |
| 102 | `if`, `test`, `[[` | Needs exit codes and variables. | Core |
| 103 | `read` | Input from the keyboard. | Useful |
| 104 | `while`, `until` | Needs `if`. | Core |
| 105 | `for` | Needs lists and wildcards. | Core |
| 106 | `case` | Needs `if`. | Useful |
| 107 | Functions | Needs everything above. | Core |
| 108 | `shift`, `getopts` | Handle arguments. Needs arguments from `printf`. | Useful |
| 109 | `declare`, `let`, arrays | Types and lists. Needs variables. | Useful |
| 110 | `trap`, `wait` | Clean up and wait. Needs functions. | Niche |
| 111 | `make` | Running tasks from a file. Needs scripts and wildcards. | Useful |
| 112 | `bc` | Math with decimals. | Niche |

## Probably Skip

These are named in the ideas list as **Skip?** and have no step. Mention them only to say why newer tools replaced them, or leave them out.

- `apropos`, `whatis`, `tldr`
- `cdrecord`, `genisoimage`
- `ftp`, `lftp`
- `aspell`, `expand`, `unexpand`
- `nl`, `fold`, `fmt`, `pr`, `groff`
- `lpr`, `lpstat`, `lpq`, `cancel`, `a2ps`
- `pstree`, `vmstat`, `xload`, `tload`
- `mkfifo`
