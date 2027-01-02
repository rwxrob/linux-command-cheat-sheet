# Learning Order

A proposed order for the commands in [command-ideas.md](command-ideas.md), from most important to learn and building one step at a time. A planning notebook, not part of the guide, so the site does not publish it.

## How the Order Was Chosen

1. **Each command only uses what came before it.** A command comes after the commands and ideas it needs, such as `cp` after wildcards, or `sed` after `grep`.
2. **Related commands sit together.** Redirection and text tools, files, permissions and so on are grouped into parts, so readers learn one idea and then use it several times.
3. **The most important come first inside each part.** The worth ratings come from the ideas list (Core, Useful, Niche).
4. **Skip? commands are at the end.** They are named only to say why they matter less.
5. **Big tools get a deep dive.** Tools too big for one entry, such as `find`, `sed`, `awk`, `bash`, containers, `vim`, `tmux`, OpenCode, Claude Code, Python, Go, `git` and `systemd`, get a document and a mini-series of their own. The ones that are commands keep a short entry here. See [deep-dives.md](deep-dives.md).
6. **Other tracks depend on the guide.** Dotfiles and Agentic Terminal Velocity Boost build on it and are not part of it. They start after the current guide is finished, and an advanced administration part comes after them. See [tracks.md](tracks.md).

The big picture, in six stages: **navigation** (done), **files and redirection of text streams** (done), **editing files**, **saving work on GitHub**, **text stream manipulation**, then **everything else**. Each stage builds on the one before it.

What each video has already covered is tracked in [coverage.md](coverage.md). `tools/next-list` prints the next steps of this order that are not yet taught.

Every command also belongs to one group, listed in [command-groups.md](command-groups.md). Each group is named for the action its commands share, as a verb and a noun.

The step numbers are only for this planning list. They are not file names.

## Already Covered

The guide's current order is `type`, `man`, `help`, `info`, `more`, `less`, `cat`, `echo`, `printf`, `xargs`, `pwd`, `cd`, `ls` and `bash`. Along the way it explains [redirection and pipelines](README.md#redirection-and-pipelines), [variables](README.md#variables), [quoting](README.md#quoting), [command substitution](README.md#command-substitution) and [arguments](README.md#arguments). Everything below builds on these.

Note that `xargs` comes before `pwd` and `cd` in the guide. That is fine for the reader but worth a look if the order is ever reshuffled.

**Taught on stream so far:** the first video (2026-12-26) covered `type` through `bash`. The second video, recorded on 2027-01-01, covered, in this order, `tee`, `tree`, `mkdir`, `touch`, `seq`, `mv`, `cp`, `rm` (with a tiny `trash` script), `file`, `head`, `tail`, `sort`, `uniq`, `wc` and `grep`, and ended with basic against extended regular expressions. That is steps 1 to 12 and 21. Their entries are written. **Next two videos:** editing files, then saving work on GitHub.

**Added to an earlier entry:** `cd dir && command` and `( cd dir && command )`, a section at the end of the `cd` entry, in place of `pushd` and `popd`.

**Assumed first command:** `set -o vi`. The guide tells readers to run it before anything else, so every entry can assume vi keys at the prompt. The guide does not teach Emacs keys for the prompt or for history.

**Mandatory idiom:** `bash -c '...'`. It is in the `bash` entry (Running a Command String, and Why Your Agent Uses It) and must stay there. It is how an agent runs a command, so readers need it before anything that mentions what an agent ran.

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
| 10 | `sort` | A filter that changes the order. | Useful |
| 11 | `uniq` | Needs `sort` first. | Useful |
| 12 | `wc` | Counts the output of anything before it. | Useful |

## Part 2: Editing Files

Builds on files and folders. Readers can now make files and look at text, so next they learn to change a file by hand.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 13 | `nano` | The first editor. Readers can now make and change files. | Useful |
| 14 | `vi`, `vim`, `nvim` | The editor found on every server. Open, edit, save and quit. `nvim` uses the same keys, so it is one extra paragraph. | Core |
| 15 | Job control | A concept and a few keys. Put right after the editors, because `nano` and `vim` are where readers freeze their terminal: `Ctrl-S` in a terminal stops all output, and `Ctrl-Q` starts it again. Teach `Ctrl-C` (stop), `Ctrl-Z` (pause) and `Ctrl-Q` together. Suspending `vim` with `Ctrl-Z` and coming back with `fg` is the best first example. | Core |
| 16 | `jobs`, `fg`, `bg`, `&` | Run a command in the background with `&`, list with `jobs`, bring one back with `fg` and restart a paused one with `bg`. Pair with `tail -f` and `tee` from Part 1: `command > log.txt &` then `tail -f log.txt`. Interactive shell only. | Core |
| 17 | `kill %1` | Stop a job by its job number, with no `ps` or process numbers needed yet. The fuller `kill` stays in the running programs part. | Useful |
| 18 | `sleep` | Waits a number of seconds. Used to make a slow command for practice, as in the `tee` entry. | Useful |

## Part 3: Saving Work on GitHub

Builds on editing files, because you now have files worth saving. This is the short setup version, so that later videos can point here and not repeat it. It is the fourth video in the series, right after editing. The full `git` and `gh` deep dives come much later. See [deep-dives.md](deep-dives.md).

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 19 | `git` (setup) | Set your name and email, make a repository, then `status`, `add`, `commit` and `log`. Sign your commits. | Core |
| 20 | `gh` (setup) | Sign in with `gh auth login`, create a repository and push to it, and open and merge a pull request. Setting up `ssh` keys waits for the networks part. | Core |
| 21 | `rumdl`, `glow`, `pandoc`, `bat` | Read and lint Markdown. The first README is written here, so it is the time to check it (`rumdl check .`) and to read one in the terminal. `glow` and `pandoc` are Niche. `bat` is already in the `cat` entry. | Useful |

## Part 4: Text Stream Manipulation

Builds on `cat`, the entry on redirection and pipelines and the tools in Part 1. The most useful part of the whole guide. Each command takes text in and gives changed text out, so they combine. Select lines first, then cut them apart, then rewrite them.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 22 | `grep` | Search lines. Builds on pipes and wildcards. Keep the entry short: literal text, `.`, `*`, `^`, `$` and `-E`, then a link to the regular expressions deep dive. | Core |
| 23 | `fzf` | Pick from a list by typing, the partner to `grep`. Needs installing. | Core |
| 24 | `cut` | Take a column out of lines. After `grep`. | Useful |
| 25 | `paste` | Does the opposite of `cut`: glues lines together. Needs pipes and `cut`. | Useful |
| 26 | `tr` | Swap or delete characters. After `cut`. | Niche |
| 27 | `column` | `column -t` tidies the output of the line parsers before it. After `cut`, `paste` and `tr`. | Useful |
| 28 | `fold` | Wrap long lines at a width: `fold -s -w 30 file`. After `column`. | Niche |
| 29 | `diff`, `patch` | Compare two files, and learn to read the output fluently: the plain form (`3c3`), the unified form (`diff -u`, with `---`, `+++`, `@@` and `+` and `-` lines), folders (`diff -r`), and the exit status. `git diff` and agents print the unified form. `patch` applies one. Needs the idea of lines from earlier steps. | Core |
| 30 | Regular expressions | A deep dive, not a command. Right before `sed`, since `sed` and `awk` use them all the time. Open with a short recap of what `grep` already showed. | Core |
| 31 | `sed` | Find and replace, `sed -n '5p'` to print only some lines, and `sed -i` to edit a file in place. Needs regular expressions. | Core |
| 32 | `ed` | Taught with `sed`, as its ancestor: the original line editor, and where `grep` got its name (`g/re/p`) and `sed` got its `s/old/new/`. Show one short session on a small file, then the same job in `sed`. Not for daily use. After `sed`. | Niche |
| 33 | `ex` | `ed` with more features, and the same family: `ed` grew into `ex`, and `ex` became the `:` commands of `vi` and `vim`. Show the same session in `ex` that was shown in `ed`, then `ex -s -c '%s/old/new/' -c 'wq' file` as a one-line edit. After `ed`. | Niche |
| 34 | `awk` | Columns and simple calculations. After `sed` and `cut`. | Useful |
| 35 | Chop and print | A capstone, not a command. Take lines apart with `cut`, `tr` and `awk`, then print them in neat columns with `xargs` and `printf`, or with `awk` and its own `printf`. Needs `xargs` and `printf` from the first stream. | Core |
| 36 | Capture, then write | A capstone idea, not a command. Run a pipeline into a variable with `$(...)`, check that it worked, then print or save it with `printf '%s\n' "$var" > file`. The safe way to change a file, instead of `sed -i` or `awk -i inplace`. After "Chop and print". | Core |
| 37 | `find` | Search for files by name, type and age. Needs wildcards, `grep` and `xargs`. | Core |
| 38 | `fd` | A friendlier `find`, as `rg` is to `grep`. After `find`. Needs installing. | Useful |
| 39 | `rg` | A faster `grep`. After `grep` and `find`. Needs installing. | Core |
| 40 | `jq` | `grep` and `sed` for JSON. Used with `curl` later. Needs installing. | Useful |
| 41 | `yq` | `jq` for YAML. A mention next to `jq`. Needs installing. | Niche |
| 42 | `python3` | Read an agent's Python, not write it: `python3 -m json.tool`, `python3 -c '...'` and `python3 - <<'PY'`. After `yq`, since agents often use it instead of `jq` for structured data. The Python deep dive teaches the language. | Core |

## Part 5: Bytes and Encodings

Builds on pipes, `tr` and `printf` (`%x` and `\x41` from the first stream). It starts with what text really is, a list of numbers, and then moves to the tools that show and change those numbers. These are filters too, so they chain like the text tools.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 43 | ASCII | A concept, not a command. The first table of letters and numbers. Read it with `man ascii`, and try `printf '%x\n' 65` and `printf '\x41\n'`. Show that `A` is 65, and that a newline is 10 (the `\n` in `printf`). Starts the part, since everything after it uses these numbers. | Core |
| 44 | `xxd` | See the raw bytes of any file, and turn them back with `xxd -r`. `xxd -b` shows them as binary. After ASCII, so readers can match the numbers to the table. | Useful |
| 45 | Unicode and UTF-8 | A concept. Why ASCII was not enough, and how Unicode gives every letter, symbol and emoji a number. UTF-8 is the way those numbers are stored as bytes. Show `printf 'é € \U0001F600\n'`, then `printf 'é' \| xxd` (two bytes, `c3a9`), then `wc -c` against `wc -m` to count bytes against characters. Read `man utf-8` and `man unicode`, and run `locale charmap`. | Core |
| 46 | `iconv` | Convert text from one character set to another, such as `iconv -f latin1 -t utf-8`. After Unicode, since it is the fix for text that shows up as strange symbols. | Niche |
| 47 | `base64` | Turn any bytes into plain ASCII text, and back with `base64 -d`. After ASCII and `xxd`, because it only makes sense once readers know bytes and text are the same thing. Show that it is not secret. | Core |
| 48 | `strings` | Pull readable text out of a binary file. After `xxd`, as the easier way to look. | Useful |
| 49 | `sha256sum` | A fingerprint of a file or of text in a pipe. Moved here from the disks part, since it is a filter. Mention `md5sum` as the older one. | Useful |

## Part 6: Shell Habits

Builds on `type`, `echo` and variables. These make the shell faster and easier to live in.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 50 | `alias` | Directly follows `type`, which names aliases. | Useful |
| 51 | `command` and `\NAME` | The way to skip an alias. Needs `alias`. | Useful |
| 52 | `which` | A "see also" to `type`. After `alias` and `command`. | Useful |
| 53 | `history` | Ctrl-R is the real prize. After the keyboard habits from the first entries. | Useful |
| 54 | `unalias`, `shopt` | Remove an alias, and switch shell options on and off (`shopt -s nullglob` makes a pattern with no match vanish, instead of staying as typed). After `history`. | Useful |
| 55 | `hash`, `builtin` | `hash -r` forgets where the shell found commands, which fixes "command not found" right after an install. `builtin echo` skips any function or alias called `echo`. After `unalias`. | Useful |
| 56 | Vi mode at the prompt | Idea, not a command. `set -o vi` is assumed to be the reader's first command. After `history`, teach `Esc`, `k`, `j`, `/pattern`, `n`, `0`, `$`, `w`, `b`, `x`, `cw`, `p`, `u` and `v` (edit the command in your editor). No Emacs-style keys. | Core |
| 57 | `clear` | Tiny. The first of the terminal settings. Mention the shortcut Ctrl-L. | Niche |
| 58 | `reset` | Fixes a scrambled terminal, such as after `cat` on a binary file. After `clear`. | Useful |
| 59 | `stty` | Shows and changes terminal settings. `stty sane` repairs it, and `stty -ixon` turns off the `Ctrl-S` freeze. After `reset`. | Useful |
| 60 | `date`, `cal` | Easy commands. `date` also helps in scripts, and `cal` is a fun first one. | Useful |
| 61 | `time` | See how long a command takes. After `date`. A Bash keyword. | Useful |
| 62 | `watch` | Repeat a command on a timer, such as `watch -n 1 date`. After `time`. | Useful |
| 63 | `timedatectl` | The clock and the time zone. After `watch`. | Niche |
| 64 | `crontab` | Run a command on a schedule. After the editors, since `crontab -e` opens one. The last step of the date and time commands. | Useful |
| 65 | `printenv`, `env`, `set` | Look at the variables the shell already knows, then run a command with changed ones. Needs variables. | Useful |
| 66 | `export` | Passes a variable to programs you start. Needs `printenv`, `env` and `set`. | Core |
| 67 | `source` | Runs a file in the current shell. Needs `export` and an editor. | Useful |

## Part 7: Who Can Do What

Builds on `ls`, because `ls -l` shows permissions. Introduce permissions as a concept first, then the commands.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 68 | `id` | Who you are. Needs nothing else. | Niche |
| 69 | `whoami`, `who`, `w` | Who you are, who is logged in and what they are running. After `id`. | Useful |
| 70 | `chmod` | Needs `ls -l` and an idea of owners. | Core |
| 71 | `sudo` | Needs permissions to make sense of why. | Core |
| 72 | `su` | Right after `sudo`. Teach `sudo su -`. | Useful |
| 73 | `chown`, `chgrp` | Needs `sudo`. | Niche |
| 74 | `umask` | Explains the default permissions seen with `ls -l`. | Niche |
| 75 | `passwd` | Needs `sudo` for other users. | Niche |

## Part 8: Running Programs

Builds on pipes (to filter `ps`) and permissions (to stop things).

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 76 | `ps` | See what is running. Filter with `grep`. | Core |
| 77 | `kill`, `killall` | Stop a program. Needs `ps` to find it. | Core |
| 78 | `pgrep`, `pkill` | Find or stop a program by name, with no `ps` and `grep`. `pkill -f` matches the whole command line, so it can match and kill your own shell. Use a pattern like `sleep 3[1]`. After `kill`. | Useful |
| 79 | `nohup`, `disown`, `timeout` | Keep a program running after you log out, let a job go, and stop a program that runs too long (`timeout 5 cmd` ends with status 124). After `pgrep`. | Useful |
| 80 | `nice`, `renice`, `ulimit` | Lower a program's priority, and show or set limits such as open files. After `timeout`. | Niche |
| 81 | `uptime` | How long the machine has run, and the load. After `top`. | Useful |
| 82 | `top` | A live version of `ps`. | Useful |
| 83 | `htop` | A friendlier `top`. After `top`. Needs installing. | Useful |
| 84 | `shutdown` | Needs `sudo`. | Niche |

## Part 9: Disks, Sizes and Links

Builds on files, `sort` and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 85 | `df`, `du` | Size of disks and folders. Pair with `sort`. | Useful |
| 86 | `ncdu` | Browse what is using the disk. After `du`. Needs installing. | Useful |
| 87 | `free` | Memory, the same idea as `df`. | Niche |
| 88 | `ln` | Needs paths and folders understood well. Hard links come last. | Useful |
| 89 | `realpath`, `readlink`, `basename`, `dirname` | Work with names: where a link really points, the last part of a path, and everything before it. After `ln`. | Useful |
| 90 | `mktemp`, `install`, `truncate` | Make a safe temporary file or folder, copy a file and set its mode in one step, and set a file's size. After `realpath`. | Useful |
| 91 | `uname`, `nproc` | The kernel and the number of cores. After `free`. | Niche |
| 92 | `lsblk` | See drives. Needs `df`. | Useful |
| 93 | `mount`, `umount` | Needs `lsblk` and `sudo`. | Niche |
| 94 | `fdisk`, `mkfs`, `fsck`, `dd` | Dangerous. Last, with warnings. Needs everything before it. | Niche |

## Part 10: File Forensics

Builds on `file`, `ls -l`, `ln`, `ps`, permissions and the bytes and encodings part. File forensics means working out what a file is, where it came from and what a program does, without trusting its name. Two halves: first look at a file, then watch a program run.

### Inspect a File

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 95 | `file` | A revisit. Try `file -i` and files with the wrong extension, to show that the name lies and the contents do not. | Core |
| 96 | `stat` | Every detail of a file: size, owner, times and inode. Moved here from the disks part. After `ls -l` and `ln`. | Useful |
| 97 | `strings`, `xxd` | A short callback to the bytes part, now on unknown files. | Useful |
| 98 | `exiftool` | Reads the hidden details in photos, PDFs and documents. Needs installing. | Useful |
| 99 | `ldd` | Which shared libraries a program needs. | Useful |
| 100 | `readelf` | The structure of a program file. | Niche |
| 101 | `nm` | The names of the functions inside a program. After `readelf`. | Niche |
| 102 | `objdump` | Take a program apart. `objdump -d` shows its machine code as assembly. | Niche |
| 103 | `binwalk` | Finds files hidden inside other files. Needs installing. | Niche |

### Watch a Program Run

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 104 | `lsof` | Which files and network connections a program has open. Builds on `ps`. | Core |
| 105 | `fuser` | Which program is using a file. After `lsof`. | Niche |
| 106 | `strace` | Every request a program makes to the system, such as which files it opens. | Useful |
| 107 | `ltrace` | The same for library calls. After `strace`. Needs installing. | Niche |
| 108 | `gdb` | The standard debugger: run a program a step at a time and look inside it. Needs installing. | Useful |
| 109 | `lldb` | The equivalent of `gdb` from the LLVM tools. Same ideas, different commands. Needs installing. | Niche |
| 110 | `radare2` | A tool for taking apart programs, as `gdb` and `objdump` together. Needs installing. | Niche |

## Part 11: Archives and Packages

Builds on files, pipes and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 111 | `gzip`, `bzip2` | Squash one file. | Useful |
| 112 | `tar` | Bundles folders. Uses `gzip`. | Core |
| 113 | `zip`, `unzip` | The version for sharing with Windows. | Useful |
| 114 | `apt` | Install tools. Needs `sudo`. | Core |
| 115 | `apt-get` | The older, steadier twin of `apt`, common in scripts. After `apt`. | Useful |
| 116 | `dpkg` | The lower layer under both. After `apt` and `apt-get`. | Useful |
| 117 | `dnf`, `yum`, `rpm` | The same ideas as `apt` on other systems. | Niche |

## Part 12: Networks and Remote Work

Builds on everything above, especially text tools and `sudo`.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 118 | `ping` | The simplest network test. | Core |
| 119 | `ip` | Your own addresses and routes. After `ping`. | Useful |
| 120 | `hostname` | The name of this machine. After `ip`. | Niche |
| 121 | `curl` | Web pages and APIs. Pipes into `jq` and `grep`. Needs installing on a few systems. | Core |
| 122 | `wget` | Saves a file. After `curl`. | Useful |
| 123 | `ss`, `netstat` | Open ports. Needs `ip` and `sudo`. | Niche |
| 124 | `traceroute` | Path to a computer. After `ping`. | Niche |
| 125 | `nmap` | See which ports are open on a computer. After `ss` and `traceroute`. Start with your own machine, and only scan computers you have permission to scan. | Useful |
| 126 | `tcpdump` | Watch packets on a network interface. After `nmap`. Needs `sudo`. Capture only on your own machines and networks. Needs installing. | Useful |
| 127 | `tshark` | Wireshark's command-line version. After `tcpdump`. Needs installing. | Niche |
| 128 | `ngrep` | `grep` for network traffic. After `tshark`. Needs installing. | Niche |
| 129 | `termshark` | A Wireshark-style screen in the terminal. After `ngrep`. Needs `tshark`. Needs installing. | Niche |
| 130 | `ssh` | Log in to another computer. Needs permissions and network ideas. | Core |
| 131 | `ssh-keygen`, `ssh-agent`, `ssh-add` | Make a key, hold it in memory, and add it. After `ssh`, and before the GitHub setup that needs a key. | Core |
| 132 | `scp`, `sftp`, `rsync` | Copy files over `ssh`. | Useful |
| 133 | `tmux` | Keeps sessions alive over `ssh`. Needs `ssh` and background jobs. Needs installing. | Core |
| 134 | `lynx`, `w3m` | Browse in the terminal. After `curl`. Needs installing. | Niche |
| 135 | `screen` | The older `tmux`. Last. | Niche |

## Part 13: Shell Scripts

Builds on all of it. A script is just commands saved in a file, so this part comes last.

| Step | Command | Why here | Worth |
| --- | --- | --- | --- |
| 136 | Shebang and `chmod +x` | Needs `chmod`, an editor and `source`. | Core |
| 137 | `if`, `test`, `[`, `[[` | Teach `[` and `[[` side by side. Mention `:` here, the command that does nothing, for an empty `then` or `do`. `[` is a program (and a built-in), so the shell splits and expands its arguments first. `[[` is a Bash keyword that reads the whole test itself. Needs exit codes and variables. | Core |
| 138 | `read` | Input from the keyboard. | Useful |
| 139 | `while`, `until` | Needs `if`. | Core |
| 140 | `for` | Needs lists and wildcards. | Core |
| 141 | `case` | Needs `if`. | Useful |
| 142 | `function` | A Bash keyword. Name a group of commands and run it by name. Show `name() { ... }` (works in any shell) and `function name { ... }` (Bash only). Needs everything above. | Core |
| 143 | `.`, `exit`, `return`, `break`, `continue`, `local`, `readonly`, `unset` | The words that steer a script. `.` is the short name for `source`. After `function`. | Core |
| 144 | `eval`, `exec` | Run a string as a command, and replace the shell with a program. After `exit`. | Niche |
| 145 | `mapfile`, `readarray` | Read the lines of a file into an array. After `eval`. | Useful |
| 146 | `shift`, `getopts` | Handle arguments. Needs arguments from `printf`. | Useful |
| 147 | Special variables | `$0`, `$1`, `$@`, `$*`, `$#`, `$?`, `$$`, `$!`, `$_` and `$-`. Always quote `"$@"`. After `shift` and `getopts`. | Core |
| 148 | `declare`, `let`, `(( ))`, `$(( ))`, arrays | Types, math and lists. `$(( ))` was shown early as a calculator in the `echo` entry, so this is its second job: counters and loop limits. Needs variables. | Useful |
| 149 | `trap`, `wait` | Clean up and wait. Needs functions. | Niche |
| 150 | `set` options | The safety switches of a script: `set -e` stops at the first failure, `set -u` stops on an unset variable, `set -x` prints each command as it runs and `set -o pipefail` makes a pipeline fail when any part fails. `set` was first met as a list of variables, so this is its second job. After `trap`, since all of them are about what a script does when something goes wrong. | Core |
| 151 | `shellcheck` | Checks a script for mistakes before you run it, and explains each one. Run it on the `[ $x = y ]` example and it says `SC2086`, quote the variable. After `set` options, as the tool that catches the same problems earlier. Needs installing. | Core |
| 152 | `shfmt` | Formats a script the same way every time. `shfmt -d script.sh` shows what it would change, and `shfmt -w script.sh` changes the file. After `shellcheck`. Needs installing. | Useful |
| 153 | `make` | Running tasks from a file. Needs scripts and wildcards. | Useful |
| 154 | `bc` | Math with decimals. | Niche |

## Probably Skip

These are named in the ideas list as **Skip?** and have no step. Mention them only to say why newer tools replaced them, or leave them out.

- `apropos`, `whatis`, `tldr`
- `cdrecord`, `genisoimage`
- `ftp`, `lftp`
- `aspell`, `expand`, `unexpand`
- `nl`, `fmt`, `pr`, `groff`
- `emacs`
- `pushd`, `popd`, `dirs`
- `getfacl`, `setfacl`, `lsattr`, `chattr`, `getfattr`, `setfattr`
- `lpr`, `lpstat`, `lpq`, `cancel`, `a2ps`
- `pstree`, `vmstat`, `xload`, `tload`
- `mkfifo`
