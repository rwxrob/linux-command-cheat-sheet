# Command Ideas

A running list of commands that may be added to the field guide later. This is a notebook for planning, not part of the guide, so the site does not publish it.

Each idea gets a short note on when it might appear and how it might be taught. Nothing here is decided until it moves into an entry.

The first batch below comes from the chapters of William Shotts' free book, *The Linux Command Line*, which is a good map of what a general guide covers. The commands are listed from memory of the book and have not been checked against the PDF. Commands already in the guide (`type`, `man`, `help`, `info`, `more`, `less`, `cat`, `echo`, `printf`, `xargs`, `pwd`, `cd`, `ls`, `bash`) are left out.

## How to Read the Worth Column

Today an agent can summarize how to use almost any command in seconds, so every entry has to earn its place. The question for each command is: does a reader still need to know this by heart?

| Worth | Meaning |
| --- | --- |
| **Core** | Used all the time, and an agent or a search does not replace knowing it. |
| **Useful** | Worth a real entry, but readers could look it up when they need it. |
| **Niche** | Handy for a few jobs. A short entry, or a line inside a related entry. |
| **Skip?** | Old, replaced by something better, or easy to get from an agent. Mention only to say why it matters less, or leave out. |

## Ideas

| Command | When it could come in | How it could be taught | Worth | Notes |
| --- | --- | --- | --- | --- |
| `alias` | After `type`, since `type` already shows what an alias is. | A short entry. Show `alias` with no arguments to list them, then make one. Remind readers that a built-in is part of Bash itself, so get help with `help alias`. | Useful | 🐚 Bash built-in. Refer back to [`type`](README.md#type), the first command covered: `type NAME` tells you when a name is an alias. |
| `command` | Right after `alias`, since it is the way to skip an alias. | A short entry. Show `command NAME` running the real program even when an alias hides it, then `command -v NAME` to see what a name stands for. Also teach `\NAME`, a backslash in front of the name, which does the same job when you type at the prompt. Use `\NAME` interactively and `command NAME` in a script. | Useful | 🐚 Bash built-in. Help: `help command`. Refer back to [`type`](README.md#type), which answers a similar question with more detail. Pairs with `alias`. |
| `which` | Near `type`, as a "see also". | One line: `which` finds a program on disk but cannot see built-ins or aliases, so `type` is better. | Useful | Keep. Everyone uses it to find a program on disk. Say that `type` also sees built-ins and aliases, so it can answer more. |
| `apropos`, `whatis` | Left out of the `man` entry on purpose. | Not taught. `man -k WORD` and `man -f NAME` search summaries from an index that is often empty. | Skip? | Same commands as `man -k` and `man -f`. An agent or web search finds commands faster. Say the old names so readers recognize them. |
| `tldr` | Skip. It would sit next to `apropos` and `whatis`. | Shows a few common examples for a command, such as `tldr tar`, so readers see how it is used before the full manual. | Skip? | Not part of Linux, and it needs installing and a download of its pages. An agent answers "how do I use this" better, so leave it out. |
| `file` | After `ls`. | Run it on a few things and show it reads the contents, not the name. | Useful | Good "what is this thing?" tool. |
| `mkdir` | After `ls`, with the other file commands. | Make a folder, then a nested one with `-p`. | Core | |
| `tree` | Right after `mkdir`, so readers can see the folders they make. | `tree` draws a folder and everything in it as a branching tree. Use `tree -L 2` to limit how deep it goes, and `tree -a` to include hidden files. Run it after `mkdir -p project/{src,docs}`, after `touch` and after `mv` to watch the playground change. | Useful | Needs installing on most systems. Your `bashrc` already aliases it. Compare with `ls -R` from the [`ls`](README.md#ls) entry, which is harder to read. |
| `touch` | With `mkdir`. | Make an empty file, and note it also updates the time on an existing one. Start with plain names, such as `touch a.txt b.txt`. Then introduce brace ranges here, since `touch` is the first command that makes many files: show `echo file{1..10}.txt` first so readers see ten names, then `printf '%s\n' file{1..10}.txt` to see the same ten names one per line (a callback to [`printf`](README.md#printf), which reuses its format for every argument), then run `touch file{1..10}.txt`. Because `printf` never creates anything, it is a safe way to check what a brace or wildcard will make before running a command that changes files. Also show `{a..c}` and `{01..10}`. | Core | Braces are not true wildcards: they make up names whether or not a file exists. Add the idea to the [concept index](concepts.md). The ten files are the practice files for the wildcards in `mv`. |
| `seq` | Right after `touch`, as the partner to brace ranges. | `seq 10` prints 1 to 10, one per line. `seq 1 2 10` counts by twos, and `seq -w 8 11` pads with zeros (`08 09 10 11`). Compare with `echo {1..10}`, which puts them on one line, and `{1..10..2}`. | Useful | Use `seq` when the end is a variable (`seq "$n"`), which braces cannot do. |
| `cp` | After `mv`, since the wildcards and braces are already taught. | Copy a file, then a folder with `-r`. Show how `-i` asks before overwriting. Reuse the wildcards from `mv`, and show the backup trick with an empty first slot in braces: `cp file.txt{,.bak}` becomes `cp file.txt file.txt.bak`. Teach the empty slot before the comma as its own use, because it is the surprising one. | Core | |
| `mv` | After `touch` and `mkdir`, and before `cp`. The place where wildcards and braces are introduced. | Move and rename are the same command. Then use `mv` to teach the wildcards, since it is the first command that needs to name many files at once. Use the ten files `touch file{1..10}.txt` made. Show each one with `echo` first, so readers see what the shell makes (`echo mv file*.txt dir`), then run it: `*` (`mv file*.txt dir`), `?` (`mv file?.txt dir`, which skips `file10.txt`), `[ ]` (`mv file[1-3].txt dir`). Finish with the comma form of braces, which `touch` did not cover: `mv some.{old,new}`, which becomes `mv some.old some.new`. | Core | Braces came in `touch`, so point back to it and show `echo *.txt` next to `echo file{1..3}.txt` to see that wildcards match files that exist and braces make up names. Add the wildcards to the [concept index](concepts.md), pointing here. |
| `rm` | With `cp` and `mv`. | Warn first: there is no trash can. Show `-i`, `-r` and why `rm -rf` is dangerous. | Core | Safety lesson. Pair with a "practice in a playground folder" example. |
| `ln` | After `rm`. | Show `ln -s` for a symbolic link. Explain hard links in a few lines. | Useful | Hard links are the confusing part. Keep them short. |
| `date` | Early, as an easy first command. | Show `date` and one format, `date +%F`. | Useful | Handy in scripts and file names. |
| `time` | After `date`, in the date and time part. | Put `time` in front of any command to see how long it took: `time sleep 2`. It prints real, user and system time. | Useful | A Bash keyword, so `type time` says so. |
| `watch` | After `time`. | Run a command again and again and show the result: `watch -n 1 date`. Press `Ctrl-C` to stop. Useful for watching a file grow or a build finish. | Useful | Needs a real terminal. Compare `tail -f`. |
| `timedatectl` | After `watch`. | Show the clock, the time zone and whether the time is in sync. `timedatectl list-timezones` finds a zone. Changing anything needs `sudo`. | Niche | Only on systems that use `systemd`. |
| `crontab` | After `timedatectl`, with editors already taught, since `crontab -e` opens your editor. | Run a command on a schedule. `crontab -l` lists your jobs and `crontab -e` edits them. Explain the five time fields (minute, hour, day of month, month, day of week) with `0 9 * * 1` for every Monday at 9. Use full paths, because cron has a small `PATH`. | Useful | The program that runs jobs is `cron`. Your `later` script in `dot` does a one-time job with a systemd timer instead. `at` is the one-time tool, but it is not installed by default, so leave it out. |
| `cal` | Early. | One line. | Niche | Keep. Fun and an easy first command, even if a calendar app is faster. |
| `df` | When talking about disks. | `df -h` shows free space in readable sizes. | Useful | Pairs with `du`. |
| `du` | With `df`. | `du -sh FOLDER` shows how big a folder is. | Useful | Not in the book's early chapters, but very common. |
| `ncdu` | After `du`. | Shows what is using your disk as a list you can move through with the arrow keys, biggest first. Replaces `du -sh * \| sort -h` when you are hunting for space. | Useful | Needs installing. |
| `free` | With `df`. | `free -h` shows memory use. | Niche | Linux only. macOS has no `free`. |
| `sort` | After `cat` and pipelines. | Sort a small list, then use `-n` and `-r`. | Useful | Builds on [redirection and pipelines](README.md#redirection-and-pipelines). |
| `uniq` | Right after `sort`. | Show why it needs sorted input, and `-c` to count. | Useful | |
| `wc` | After `sort` and `uniq`. | `wc -l` counts lines. Use it at the end of a pipeline. | Useful | |
| `head`, `tail` | After `cat` and `less`. | First or last lines. Show `tail -f` to watch a log grow. | Core | One entry for both. |
| `tac` | Already covered, in the "Related: `tac` and `bat`" section of the [`cat`](README.md#cat) entry. Only a callback is needed, for example right after `head` and `tail`. | `cat` backwards: the last line comes out first. Show `tac file.txt` and `tac file.txt \| head -3` for the last three lines, newest first (handy for logs). | Useful | One line to teach. Compare `rev`, which reverses the letters in each line and is left out as rare. |
| `nl` | Skip. It would sit after `head` and `tail`. | Not taught. It numbers lines, but `cat -n` in the [`cat`](README.md#cat) entry already does the job for files, and `grep -n` numbers matches. | Skip? | Decided useless, so it was left out of the order. |
| `tee` | In the guide, right after `more` and `less` and before `cat`. Taught out of order at the start of the next stream, since the first stream missed it. It belongs with the pagers: both look at output as it passes by. | Save the output and pass it on at the same time. Show `command \| tee out.txt \| less` to read it now and keep a copy, and `tee -a` to add to the end of a file. Later, after `sudo`, show `echo text \| sudo tee /etc/file`, which is how a pipe writes to a file only the administrator can change (a plain `>` cannot). | Useful | `more` and `less` come before `cat`, where pipelines are first explained, so the `tee` entry must point ahead to [Redirection and Pipelines](README.md#redirection-and-pipelines). Add a row to the [concept index](concepts.md). |
| `grep` | Right after pipelines. | Find lines that match. Show `-i`, `-r`, `-n` and `-v`. | Core | Saves the most time of any text command. |
| `fzf` | After `grep`, as the "pick from a list" partner. | Type to filter any list: `ls \| fzf`, `history \| fzf`, `find . -type f \| fzf`. Where `grep` shows every match, `fzf` lets readers pick one. Show Ctrl-R in the shell, which `fzf` can upgrade into a searchable history. | Core | Needs installing. Changes how people work at the prompt. |
| `column` | After the line parsers `cut`, `paste` and `tr`, at the end of their pipelines. | `column -t` lines up messy output into neat columns. Show `column -t -s: /etc/passwd`, where `-s:` says the columns are split by colons. | Useful | Use it to make the end of a pipeline readable. Needs the `util-linux` package, which most systems have. |
| ASCII | The start of the bytes and encodings part, before `xxd` and `base64`. | Not a command. A concept entry: letters, digits and symbols are stored as numbers. Read the table with `man ascii`. Try `printf '%x\n' 65` (prints `41`) and `printf '\x41\n'` (prints `A`). Show that a newline is number 10, which is the `\n` in `printf`, and that a space is 32. | Core | Add to the [concept index](concepts.md). Callback to the `printf` entry. The command `ascii` is not installed, so use `man ascii`. |
| Unicode and UTF-8 | After `xxd`, before `iconv` and `base64`. | Not a command. A concept entry: ASCII has only 128 characters, so Unicode gives every letter, symbol and emoji its own number, and UTF-8 is how those numbers are stored as bytes. Show `printf 'é € \U0001F600\n'`, then `printf 'é' \| xxd` (two bytes, `c3a9`), then `wc -c` against `wc -m` to count bytes against characters. Run `locale charmap` to see the encoding your shell uses, and read `man utf-8` and `man unicode`. | Core | Add to the [concept index](concepts.md). Ties back to `wc` from the next stream, which counts bytes and characters differently. |
| `base64` | After ASCII, `xxd` and Unicode, because it only makes sense once bytes and text are known to be the same thing. | Encode with `echo hello \| base64` and decode with `base64 -d`. Open with a callback to `printf '%x\n' 255` (same number, written differently) to show why encodings exist. Show that it is not secret: anyone can decode it. | Core | Used with APIs, tokens and keys, and often found in logs. Do not teach `base32` or `basenc`. |
| `xxd` | Right after ASCII, so readers can match the bytes to the table. | See the raw bytes of a file with `xxd file`, and turn a dump back into a file with `xxd -r`. | Useful | Leave out `od` and `hexdump`. `xxd` does the same job and is easier to read. |
| `strings` | After `xxd`. | Pull readable text out of a binary file: `strings /bin/ls \| head`. Pairs with `file` and `grep`. | Useful | A first step in file forensics. |
| `iconv` | After Unicode and UTF-8, since it is the fix for text that shows up as strange symbols. | Convert a file between character sets, such as `iconv -f latin1 -t utf-8 old.txt`. | Niche | Needed when text shows up as strange symbols. |
| `clear` | Early. | One line. Mention the shortcut Ctrl-L. | Niche | |
| `reset` | After `clear`, in the terminal settings. | Fixes a scrambled terminal, such as after `cat` on a binary file. One line. | Useful | |
| `stty` | After `reset`. | Show and change terminal settings: `stty sane` repairs a broken terminal, and `stty -ixon` turns off the `Ctrl-S` freeze from the job control lesson. | Useful | Explains why `Ctrl-S` freezes a terminal. |
| `history` | After `alias`. | Show the list, `!!` and Ctrl-R search. | Useful | Ctrl-R is the real prize. |
| `id` | With permissions. | Show who you are and what groups you are in. | Niche | |
| `chmod` | After `ls`, because `ls -l` shows permissions. | Teach `chmod +x` first, then numbers like `755`. | Core | Introduce permissions as their own concept entry first. |
| `chown`, `chgrp` | With `chmod`. | Change the owner. Usually needs `sudo`. | Niche | |
| `umask` | With permissions. | One short paragraph on default permissions. | Niche | Keep. Rarely needed by hand, but it explains why new files get the permissions they do. |
| `su` | Right after `sudo`, in the same entry or next to it. | Teach `sudo su -` to get a full administrator shell, and `su - USER` to become another user. Explain what the `-` does (a fresh login shell with that user's settings). Compare with `sudo -i` and `sudo COMMAND`. | Useful | Keep. People type `sudo su -` all the time. Warn that a root shell has no safety net. |
| `sudo` | With permissions. | Run one command as the administrator. Explain why to be careful. | Core | Safety lesson. Needed before `apt` and `dpkg`, which change the whole system. |
| `passwd` | With permissions. | Change a password. | Niche | |
| `ps` | After `kill` is explained, or just before. | `ps aux` and `ps -ef` to see what is running. | Core | |
| `top` | With `ps`. | Watch live. Mention `htop` as a friendlier option. | Useful | |
| `htop` | After `top`. | A friendlier `top`: colors, a mouse, and `F9` to kill a program from the list. Compare with `btop`, which is flashier. | Useful | Needs installing. Teach `top` first, because it is on every system. |
| `kill`, `killall` | After `ps`. | Stop a stuck program. Explain the default signal and `-9`. | Core | `kill` is a 🐚 built-in. `killall` is a program. |
| `pstree`, `vmstat`, `xload`, `tload` | With `ps`. | Maybe one line each, or leave out. | Skip? | `xload` and `tload` are very old. `vmstat` is niche. |
| `shutdown` | Late. | `sudo shutdown now` and `reboot`. | Niche | |
| `printenv`, `env`, `set` | With variables. | Teach the three together. `printenv` and `env` both list the environment: only the exported variables that programs you start can see. `printenv NAME` prints one value and nothing else, and fails if it is not set. `env` can also run a command with changed variables, such as `env NAME=value command`, `env -u NAME command` to remove one, and `env -i command` for a clean start. `set` with no arguments lists every shell variable and function, exported or not. | Useful | `env` and `printenv` are programs. `set` is a 🐚 built-in. `env` is also how scripts say `#!/usr/bin/env bash`. Builds on [variables](README.md#variables). Beware: your `bashrc` has an alias that changes `env` (it hides the `LESS_TERMCAP` color settings), so `\env` shows the real output. |
| `export` | With variables. | Make a variable visible to the programs you start. | Core | 🐚 Bash built-in. |
| `source` | After `export`. | Run a file in the current shell, so `.bashrc` changes take effect. | Useful | 🐚 Bash built-in. Same as `.`. |
| `vi`, `vim` | After `cat` and `less`. | Just enough to open, edit, save and quit. | Core | You will meet it on any server. Consider `nano` too. |
| `nvim` | Right after `vi` and `vim`, as the same editor with more features. | Everything from `vi` carries over. Show what is extra: built-in terminal, plugins and a config in Lua. Keep it short. | Useful | Neovim, a modern fork of `vim`. Needs installing. Your `bashrc` picks it for `EDITOR` when it is there. |
| `ed` | After `vi`, `vim` and `nvim`. | The original line editor. Show a few commands on a small file, and the `g/re/p` that gave `grep` its name. Explain that `vi` and `sed` grew out of it. | Niche | A history lesson more than a daily tool. Installed here at `/usr/bin/ed`. |
| `ex` | After `ed`. | The command mode of `vi` and `vim`, also usable by itself: `ex -s -c '%s/old/new/' -c 'wq' file` replaces text without opening a screen. The `:` commands in `vim` (`:w`, `:q`, `:s/old/new/`) are `ex` commands. | Niche | `ed`, `ex` and `vi` are one family. Installed here at `/usr/bin/ex`. |
| `nano` | Next to `vi`. | The easy editor for a first edit. | Useful | Not in the book. Added as a friendly choice. |
| `apt` | After `sudo`, since installing needs it. | `sudo apt update`, `apt search NAME`, `sudo apt install NAME`, `sudo apt remove NAME`, `sudo apt upgrade`. Say how it differs on other systems. | Core | Ubuntu and Debian. The friendly front end for people at a terminal. Pairs with `sudo`. |
| `apt-get` | Right after `apt`. | Same jobs as `apt`, with older and steadier output. Show the equivalent commands side by side. | Useful | Still common in scripts, Dockerfiles and old tutorials, because its output does not change from version to version. Use `apt` by hand and `apt-get` in scripts. |
| `dpkg` | After `apt` and `apt-get`. | The lower layer both use. Show `dpkg -l`, `dpkg -L NAME` for a package's files, `dpkg -S FILE` for which package owns a file, and `sudo dpkg -i FILE.deb`. | Useful | Does not fetch anything or fix missing needs, which is why `apt` exists. |
| `dnf`, `yum`, `rpm` | Next to `apt`. | A short comparison table with `apt`. | Niche | `yum` is replaced by `dnf`. Mention `brew` for macOS. |
| `mount`, `umount` | With disks. | Show `mount` with no arguments, then a USB drive. | Niche | Desktops mount drives for you. |
| `lsblk` | With disks. | See your drives and partitions in a tree. | Useful | Not in the book. Easier than `fdisk -l`. |
| `fdisk`, `mkfs`, `fsck` | Late, as an advanced topic. | Warn that these can erase a disk. | Niche | Dangerous. Probably a short "be careful" entry. |
| `dd` | With disks. | Copy a disk image to a USB stick, with a strong warning. | Niche | Famous for destroying data when you mistype. |
| `genisoimage`, `cdrecord` | Skip. | Mention they are for CDs and DVDs. | Skip? | Almost nobody burns discs now. |
| `md5sum`, `sha256sum` | In the bytes and encodings part, after `strings`. | A fingerprint of a file or of text in a pipe: `sha256sum file`, and `echo hi \| sha256sum`. Check that a download is not damaged or changed. | Useful | Use the SHA-256 one, and mention `md5sum` as the older one. Moved from the disks part, since both are filters. |
| `ping` | Start of networking. | Check whether a computer answers. `-c 4` to stop after four. | Core | |
| `traceroute` | After `ping`. | See the path to another computer. | Niche | |
| `nmap` | After `ss` and `traceroute`. | Scan a computer to see which ports are open and what runs on them. Start with your own machine: `nmap -Pn localhost`. On this system a plain `nmap localhost` said "Host seems down", and adding `-Pn` (skip the ping check) fixed it, and the ports came back `filtered`. Explain `open`, `closed` and `filtered`. Compare with `ss`, which lists the ports your own machine is listening on. | Useful | Only scan computers you own or have permission to scan. Scanning other people's networks can break rules or laws. `scanme.nmap.org` is a host that allows light scanning. Installed here at `/usr/bin/nmap` (7.98). Fits the hacking series. |
| `ip` | After `ping`. | `ip addr` and `ip route`. | Useful | Replaced `ifconfig`. |
| `netstat`, `ss` | With `ip`. | Teach `ss -tlnp` for open ports. | Niche | `netstat` is old. `ss` is the newer one. |
| `ftp`, `lftp` | Skip. | Say `sftp` is the safe choice. | Skip? | `ftp` sends passwords in plain view. |
| `wget` | With downloads. | Save a file from a web address. | Useful | Pair with `curl`. |
| `curl` | With `wget`. | Fetch and show a web page or an API. | Core | Not in the book. Used constantly today. |
| `ssh` | After `ping`. | Log in to another computer. Show keys (use post-quantum defaults). | Core | Follow the global crypto rules. |
| `scp`, `sftp`, `rsync` | After `ssh`. | Copy files over `ssh`. Show `rsync -av` for folders. | Useful | `rsync` often replaces `scp`. |
| `locate` | With `find`. | Fast search by name, using an index. | Niche | The index may be stale or missing. |
| `find` | Early in searching. | Find by name, type and age. Show `-exec` and `xargs`. | Core | Builds on [`xargs`](README.md#xargs). |
| `fd` | After `find`, as `rg` comes after `grep`. | `fd NAME` finds files by name with no flags, ignores `.git` and hidden files, and uses colors. Show `fd -e md` for a file type, and the same job in `find` side by side. | Useful | Needs installing. On Debian and Ubuntu the command is named `fdfind` (like `bat` is `batcat`). |
| `stat` | The start of file forensics. | Every detail of a file: size, owner, times and inode. After `ls -l` and `ln`. | Useful | Moved from the disks part. |
| `exiftool` | In file forensics, after `stat`. | Read the hidden details in a photo, PDF or document: the camera, the dates, sometimes the place it was taken. | Useful | Needs installing. |
| `ldd` | In file forensics. | Show which shared libraries a program needs: `ldd /bin/ls`. | Useful | Compare with `file`, which tells you the program's type. |
| `readelf`, `nm` | After `ldd`. | The structure of a program file, and the names of the functions inside it. | Niche | One line each, or a single "taking a program apart" note with `objdump`. |
| `objdump` | After `nm`. | `objdump -d` shows a program's machine code as assembly. | Niche | The step before a debugger. |
| `binwalk` | In file forensics. | Find files hidden inside other files, such as a firmware image. | Niche | Needs installing. |
| `lsof` | Starts "Watch a Program Run". | See what files and network connections a program has open: `lsof -p PID`, `lsof -i :80` for who is using a port. | Core | Builds on `ps`. |
| `fuser` | After `lsof`. | Which program is using a file: `fuser file`. | Niche | |
| `strace` | After `lsof`. | Watch every request a program makes: `strace -f -e trace=file command` shows the files it opens. | Useful | Linux only. Ask who is reading what, and why a program fails silently. |
| `ltrace` | After `strace`. | The same for library calls. | Niche | Needs installing. |
| `gdb` | After `strace`. | The standard debugger. Show `gdb ./program`, `break main`, `run`, `next` and `print`, and `gdb -p PID` to attach to a running program. | Useful | Needs installing. Pair with `objdump`. |
| `lldb` | Next to `gdb`. | The equivalent debugger from the LLVM tools. Same ideas, different command names. Show a short table of `gdb` against `lldb`. | Niche | Needs installing. |
| `radare2` | After `gdb` and `lldb`. | A tool for taking apart programs, as a debugger and `objdump` in one. | Niche | Needs installing. Command is `r2`. |
| `gzip`, `bzip2` | Before `tar`. | Squash one file. Mention newer `xz` and `zstd`. | Useful | One entry for the family. |
| `tar` | After `gzip`. | `tar -czf` and `tar -xzf`, with the letters explained. | Core | |
| `zip`, `unzip` | Next to `tar`. | For sharing with Windows users. | Useful | |
| `cut` | After `sort` and `uniq`. | Pull out a column. | Useful | |
| `paste` | Right after `cut`, since it does the opposite. | Glue lines or files together side by side. Show `paste -sd, FILE` to turn a list into one comma-separated line, and `paste FILE1 FILE2` for columns. | Useful | Builds on [redirection and pipelines](README.md#redirection-and-pipelines). Handy at the end of a pipe. |
| `join`, `comm` | After `paste`. | One line each, or leave out. | Niche | Both need sorted input, so they come after `sort`. Rare. |
| `diff`, `patch` | After `cat`. | See how two files differ. `git diff` mostly replaced `patch`. | Useful | `diff` is Useful. `patch` is Niche. |
| `tr` | After `cut`. | Swap or delete characters. | Niche | |
| `sed` | After `grep`. | Find and replace with `s/old/new/`. To change a file, use "Capture, then write" below. | Core | |
| `awk` | After `sed`. | Print one column. Do not go deep. | Useful | Not in the book's list. A short entry fits. |
| Chopping and printing lines | Right after `awk`, as a capstone for the line commands. Not a command. | Take lines apart with `cut`, `tr` and `awk`, then print them in neat columns with `xargs` and `printf`, or with `awk` and its own `printf`. Show the same job both ways: `cut -d: -f1,7 /etc/passwd \| tr : ' ' \| xargs -n2 printf '%-10s %s\n'` and `awk -F: '{ printf "%-10s %s\n", $1, $7 }' /etc/passwd`. | Core | Ties together `xargs` and `printf` from the first stream with `cut`, `tr`, `paste`, `column` and `awk`. Add to the [concept index](concepts.md). |
| Capture, then write | Right after "Chopping and printing lines", since it uses `awk`, `sed` and command substitution. | Not a command. Run the whole pipeline into a variable, check that it worked, and only then print it or save it: `new=$(awk '{ print $2, $1 }' file.txt) && printf '%s\n' "$new" > file.txt`. If the pipeline fails, the `&&` stops, and the file is untouched. Plain `awk ... file > file` would empty the file before `awk` reads it. Quote the variable, and use `printf '%s\n'`, not `echo`. | Core | Replaces the in-place `-i` options of `sed` and `awk`, which are not the same on every system. Builds on command substitution and variables under `echo`, and on `printf`. Add to the [concept index](concepts.md). Caveats: the shell drops blank lines at the end, so `printf` adds one back. It is for text, not binary files, and the whole result sits in memory. |
| `jq` | After `curl`. | Read JSON from the command line. | Useful | Not in the book. |
| `yq` | After `jq`. | The same ideas for YAML files. One line, or a mention inside the `jq` entry. | Niche | Needs installing. |
| `aspell` | Skip. | | Skip? | Editors check spelling. |
| `expand`, `unexpand` | Skip. | | Skip? | Tabs and spaces. Rarely needed. |
| `fold`, `fmt`, `pr` | Skip, or a single "formatting output" note. | | Skip? | Old text formatting tools. |
| "Still failing?" callout | On every entry for a command that changes, runs or reads files: `mkdir`, `touch`, `mv`, `cp` and `rm` (done), and later `chmod`, `chown`, `ln`, `tar`, `sudo`, `apt`, `ssh`, `curl` and the shell scripts part. | Not a command. One line at the end of the entry: "If everything looks right and the command still fails, see Why Does a Command Fail When Everything Looks Right? in the FAQ." The FAQ has a checklist of the less common causes: who you are, ACLs, SELinux labels, the immutable flag, read-only or `noexec` mounts, full inodes, stale command lookups, Windows line endings and a missing `x`. | Core | Keeps the entries short, by pointing to one place. Each cause is a command you may never use, such as `lsattr`. |
| `cd dir && command` | A section in the `cd` entry, already written. Points ahead to chaining and grouping under `bash`. | Not a command. The safe habit: `cd project && make` runs `make` only if `cd` worked, where `cd project; make` runs it anyway. Then the subshell form `( cd project && make )`, which leaves you in the folder you started in. Taught in place of `pushd` and `popd`. | Core | Agents write this idiom all the time. Add a row to the [concept index](concepts.md). |
| `pushd`, `popd`, `dirs` | Skip. They would sit after `cd`. | Not taught. Bash remembers a stack of folders, so `pushd dir` goes there and `popd` comes back. `cd -` already returns to the last folder, and `( cd dir && command )` runs in a subshell and never changes your folder. Agents write `cd dir && command` instead. | Skip? | Decided: not used in practice. 🐚 Bash built-ins. Mention `cd -` and the subshell form in the `cd` and `bash` entries. |
| `getfacl`, `setfacl`, `lsattr`, `chattr`, `getfattr`, `setfattr` | Skip. They would sit in the file permissions commands, after `chmod`. | Not taught. Access control lists, file attributes and extended attributes are rare extras on top of `chmod`. | Skip? | Decided: never used in a long career. `getfacl` and `setfacl` are not installed by default, and `lsattr` and `chattr` are. |
| `groff` | Skip. | Say it is the program behind `man` pages. | Skip? | The most useless to a new reader. An agent can write the page. |
| `lpr`, `lpstat`, `lpq`, `cancel`, `a2ps` | Skip. | Say printing is done in desktop apps now. | Skip? | Printing from the command line is very rare. |
| `make` | When talking about building programs. | Run `make` in a folder with a `Makefile`. | Useful | Also used to run project tasks. |
| `gcc` | Skip, or a short note. | | Niche | Only if the guide ever covers building C programs. |
| `if`, `test`, `[`, `[[` | Scripting section. Teach `[` next to `[[`, so readers see why the second is safer. | Check a file or a number, then branch. Show `type -a [` (a built-in and `/usr/bin/[`) and that `test` is the same as `[`. Then the danger: with `x="a = a -o b"`, `[ $x = y ]` says true, because the unquoted value is split into words and the `-o` changes the test. `[[ $x = y ]]` correctly says false, and so does `[ "$x" = y ]` with quotes. Also show an empty variable (`[ $y = x ]` fails with `unary operator expected`) and a `*` that expands to file names. Only `[[` has `==` patterns and `=~` regular expressions. | Core | Use `[[ ]]` in Bash scripts, and quote every variable inside `[ ]`. `[` is the portable one, for scripts that must run in any `sh`. It is less safe, not broken. |
| `read` | Scripting section. | Ask for input. | Useful | 🐚 Bash built-in. |
| `while`, `until`, `for`, `case` | Scripting section. | Loops and choices. | Core | 🐚 Bash keywords, not commands. |
| `shift`, `getopts` | Scripting section. | Handle arguments and flags. | Useful | 🐚 Bash built-ins. |
| `declare`, `let`, arrays | Scripting section. | Variables with types, math and lists. | Useful | 🐚 Bash built-ins. |
| `trap`, `wait` | Scripting section, late. | Clean up on exit. | Niche | 🐚 Bash built-ins. |
| `set` options | Right after `trap` and `wait`, in the scripting section. | The safety switches at the top of a script. `set -e` stops at the first failure, `set -u` stops when a variable was never set (`unbound variable`), `set -x` prints each command before it runs, and `set -o pipefail` makes `false | true` fail instead of succeed. Show each next to the same script without it. | Core | 🐚 Bash built-in. Earlier, in the shell habits part, `set` only lists variables. This is its second job, so list it in both groups. Agents put `set -euo pipefail` at the top of scripts, so readers must be able to read it. |
| `shellcheck` | After `set` options, in the scripting section. | Checks a script for mistakes before you run it, and explains each one. Run `shellcheck script.sh` on a script with `[ $x = y ]`, and it prints `SC2086` and suggests `[ "$x" = y ]`. That is the same danger shown in the `[` lesson, found without running anything. | Core | Needs installing (`/usr/bin/shellcheck` here, 0.11.0). Agents and editors run it all the time. |
| `shfmt` | After `shellcheck`. | Formats a script the same way every time. `shfmt -d script.sh` shows the changes it would make, and `shfmt -w script.sh` makes them. By default it indents with tabs. | Useful | Needs installing (`/usr/bin/shfmt` here, 3.12.0). Pairs with `shellcheck`: one finds mistakes, the other tidies. |
| `mkfifo` | Skip. | | Skip? | Named pipes. Very rare. |
| `bc` | Scripting section. | Do math with decimals. | Niche | Awk or an agent can do this. |

## Commands to Install

Commands that readers may need to install because a basic system might not have them. Later this could become a short "what to install" page with the install command for each system. Whether each one comes with a fresh install has not been checked, so confirm that before writing anything.

| Command | What it does | Worth | Notes |
| --- | --- | --- | --- |
| `rumdl` | Checks and formats Markdown files. | Useful | Used by this repository. Not a standard Linux tool. |
| `rg` | Fast text search ("ripgrep"), like `grep` but smarter about projects. | Core | Compare with `grep` in the main list. It is the pick for searching code. |
| `lynx` | A web browser that runs inside the terminal. | Niche | Good for reading pages over a plain connection. |
| `w3m` | Another terminal web browser. It also shows images in some terminals. | Niche | Choose one of `lynx` and `w3m` to teach. Not installed on this system. |
| `nvim` | Neovim, a modern version of `vim`. | Useful | Same keys as `vi` and `vim`. Choose one of `vim` and `nvim` to teach first. |
| `tmux` | Splits one terminal into many panes and keeps sessions alive after you disconnect. | Core | Pairs with `ssh`. |
| `screen` | The older program that does the same job as `tmux`. | Niche | Teach `tmux` first. Mention `screen` because it is still on many servers. |
| `curl` | Fetches web pages and talks to web services. | Core | Also in the main list above. |
| `wget` | Downloads files from the web. | Useful | Also in the main list above. |
| `tree` | Draws a folder and its contents as a tree. | Useful | Also in the main list, right after `mkdir`. |
| `fzf` | Type to pick from any list. | Core | Partner to `grep`. |
| `fd` | A friendlier `find`. | Useful | The command is `fdfind` on Debian and Ubuntu. |
| `htop` | A friendlier `top`. | Useful | |
| `ncdu` | Browse what is using the disk. | Useful | |
| `exiftool` | Reads the hidden details in photos and documents. | Useful | File forensics. |
| `binwalk` | Finds files hidden inside other files. | Niche | File forensics. |
| `ltrace` | Watches the library calls a program makes. | Niche | Pairs with `strace`. |
| `gdb` | The standard debugger. | Useful | Pairs with `objdump`. |
| `lldb` | The LLVM debugger, the equivalent of `gdb`. | Niche | |
| `radare2` | Takes programs apart. The command is `r2`. | Niche | |
| `nmap` | Scans a computer for open ports. | Useful | Network testing. Only scan computers you own or may scan. |
| `shellcheck` | Finds mistakes in shell scripts. | Core | Scripting. Explains each warning, such as SC2086. |
| `shfmt` | Formats shell scripts. | Useful | Scripting. Pairs with `shellcheck`. |
