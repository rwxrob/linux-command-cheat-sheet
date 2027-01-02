# Command Groups

Every planned command belongs to exactly one group. The groups are the same ones the stream slides use (the Group column in `cmd-table`), so a slide row and this list always agree. A planning notebook, not part of the guide, so the site does not publish it.

- A ✔ after a command means it has been taught.
- Commands are in teaching order inside each group. The step comes from [learning-order.md](learning-order.md).
- `cmd-table` only colors the groups Shell, Manuals, Pagers, Navigate, Files, View, Search and Permissions. Every other group prints in white until a color is added for it.
- Some ideas have no command. They sit in the group they belong to: Job control in Jobs; Regular expressions and Chop and print in Text; ASCII and Unicode and UTF-8 in Encodings; Functions and the shebang line in Scripting.

| Group | What it is for | Commands | Count |
| --- | --- | --- | --- |
| Shell | The shell itself: what a name is, aliases, history, variables and startup. | `type` ✔, `xargs` ✔, `bash` ✔, `alias`, `command`, `which`, `history`, `clear`, `env`, `printenv`, `set`, `export`, `source` | 13 |
| Manuals | Where the help lives. | `man` ✔, `help` ✔, `info` ✔ | 3 |
| Pagers | Read long text a screen at a time, or save it as it passes. | `more` ✔, `less` ✔, `tee` ✔ | 3 |
| Output | Print text and values. | `echo` ✔, `printf` ✔ | 2 |
| Navigate | Know where you are and move around. | `pwd` ✔, `cd` ✔, `ls` ✔, `tree` ✔ | 4 |
| View | Look at a file without changing it. | `cat` ✔, `head` ✔, `tail` ✔ | 3 |
| Files | Make, copy, move and remove files and folders. | `mkdir` ✔, `touch` ✔, `mv` ✔, `cp` ✔, `rm` ✔, `file` ✔, `ln` | 7 |
| Text | Change and combine lines of text in a pipeline. | `seq` ✔, `sort` ✔, `uniq` ✔, `wc` ✔, `cut`, `paste`, `tr`, `column`, `diff`, `sed`, `awk`, `jq`, `yq`, Regular expressions (idea), Chop and print (idea) | 13 |
| Search | Find lines, files and things to pick from. | `grep` ✔, `fzf`, `find`, `fd`, `rg` | 5 |
| Editors | Change a file by hand. | `nano`, `nvim`, `vi`, `vim` | 4 |
| Jobs | Programs that are running: pause, stop, list and watch them. | Job control (idea), `&`, `bg`, `fg`, `jobs`, `sleep`, `ps`, `kill`, `killall`, `top`, `htop`, `shutdown` | 11 |
| Git | Save your work and share it on GitHub. | `git`, `gh` | 2 |
| Encodings | Bytes, character sets and safe ways to send data. | ASCII (idea), Unicode and UTF-8 (idea), `xxd`, `iconv`, `base64`, `strings`, `sha256sum` | 5 |
| Permissions | Who you are and what you may do. | `id`, `chmod`, `sudo`, `su`, `chgrp`, `chown`, `umask`, `passwd` | 8 |
| System | Small system facts: the date and the calendar. | `cal`, `date` | 2 |
| Disks | Space, drives and what is using them. | `df`, `du`, `ncdu`, `free`, `lsblk`, `mount`, `umount`, `dd`, `fdisk`, `fsck`, `mkfs` | 11 |
| Forensics | Find out what a file is and what a program does. | `stat`, `exiftool`, `ldd`, `readelf`, `nm`, `objdump`, `binwalk`, `lsof`, `fuser`, `strace`, `ltrace`, `gdb`, `lldb`, `radare2` | 14 |
| Archives | Squash files and bundle folders. | `bzip2`, `gzip`, `tar`, `unzip`, `zip` | 5 |
| Packages | Install and remove programs. | `apt`, `apt-get`, `dpkg`, `dnf`, `rpm`, `yum` | 6 |
| Network | Reach other computers and the web. | `ping`, `ip`, `curl`, `wget`, `netstat`, `ss`, `traceroute`, `ssh`, `rsync`, `scp`, `sftp`, `lynx`, `w3m` | 13 |
| Terminal | Keep a terminal session alive and split it. | `tmux`, `screen` | 2 |
| Scripting | Save commands in a file and make decisions and loops. | Shebang line (idea), Functions (idea), `[[`, `if`, `test`, `read`, `until`, `while`, `for`, `case`, `getopts`, `shift`, `declare`, `let`, `trap`, `wait`, `make`, `bc` | 16 |

## Notes

- **One group each.** A few commands could fit two places. `xargs` sits in Shell because it builds commands. `tee` sits in Pagers because it pairs with `less`. `kill` sits in Jobs, and `ps` and `top` with it. `file` sits in Files, and `stat` in Forensics.
- **Variants stay with their command.** `kill %1` is part of `kill`, `chmod +x` is part of `chmod`, and `\NAME` is part of `command`.
- **Left out on purpose.** The commands in the Skip list of the learning order (such as `groff`, `apropos` and `nl`) are not in any group.
