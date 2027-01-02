# Command Groups

Every planned command belongs to exactly one group. Each group is named for the action that all of its commands share, as a verb and a noun, such as "Navigate the file system". A planning notebook, not part of the guide, so the site does not publish it.

- A ✔ after a command means it has been taught.
- Commands are in teaching order inside each group. The step comes from [learning-order.md](learning-order.md).
- The stream slides still use the older one-word group names (Shell, Files, Text and so on). `cmd-table` also has a fixed 11-character Group column, so these longer names need the script changed before they can go on a slide.
- Some ideas have no command. They sit in the group they belong to: Job control in Manage running programs; Regular expressions and Chop and print in Transform text; ASCII and Unicode and UTF-8 in Encode and inspect data; Functions and the shebang line in Write scripts.

| Group | What it is for | Commands | Count |
| --- | --- | --- | --- |
| Control the shell | Tell the shell what to do, and shape how it behaves: names, aliases, history and variables. | `type` ✔, `xargs` ✔, `bash` ✔, `alias`, `command`, `which`, `history`, `clear`, `env`, `printenv`, `set`, `export`, `source` | 13 |
| Get help | Find out how a command works. | `man` ✔, `help` ✔, `info` ✔ | 3 |
| Send output | Print text, or copy it to the screen and a file at once. | `tee` ✔, `echo` ✔, `printf` ✔ | 3 |
| Navigate the file system | Know where you are and move around. | `pwd` ✔, `cd` ✔, `ls` ✔, `tree` ✔ | 4 |
| Read files | Look at a file without changing it, all of it or a piece, a screen at a time. | `more` ✔, `less` ✔, `cat` ✔, `head` ✔, `tail` ✔ | 5 |
| Manage files | Make, copy, move and remove files and folders, and control who may use them. | `mkdir` ✔, `touch` ✔, `mv` ✔, `cp` ✔, `rm` ✔, `file` ✔, `id`, `chmod`, `sudo`, `su`, `chgrp`, `chown`, `umask`, `passwd`, `ln` | 15 |
| Transform text | Count, order, cut apart, combine and rewrite lines of text in a pipeline. | `seq` ✔, `sort` ✔, `uniq` ✔, `wc` ✔, `cut`, `paste`, `tr`, `column`, `diff`, `sed`, `awk`, `jq`, `yq`, Regular expressions (idea), Chop and print (idea) | 13 |
| Search text and files | Find lines, files and things to pick from. | `grep` ✔, `fzf`, `find`, `fd`, `rg` | 5 |
| Edit files | Change a file by hand. | `nano`, `nvim`, `vi`, `vim` | 4 |
| Manage running programs | Start, pause, list, watch and stop programs. | Job control (idea), `&`, `bg`, `fg`, `jobs`, `sleep`, `ps`, `kill`, `killall`, `top`, `htop`, `shutdown` | 11 |
| Save and share work | Keep a history of your files and put them on GitHub. | `git`, `gh` | 2 |
| Encode and inspect data | See the bytes, change the character set and turn data into safe text. | ASCII (idea), Unicode and UTF-8 (idea), `xxd`, `iconv`, `base64`, `strings`, `sha256sum` | 5 |
| Show the date | Ask the system for the date and the calendar. | `cal`, `date` | 2 |
| Manage disks and space | See drives and free space, and prepare and mount them. | `df`, `du`, `ncdu`, `free`, `lsblk`, `mount`, `umount`, `dd`, `fdisk`, `fsck`, `mkfs` | 11 |
| Investigate files and programs | Find out what a file is and what a program does. | `stat`, `exiftool`, `ldd`, `readelf`, `nm`, `objdump`, `binwalk`, `lsof`, `fuser`, `strace`, `ltrace`, `gdb`, `lldb`, `radare2` | 14 |
| Compress and bundle files | Squash files and pack folders into one file. | `bzip2`, `gzip`, `tar`, `unzip`, `zip` | 5 |
| Install software | Add, update and remove programs. | `apt`, `apt-get`, `dpkg`, `dnf`, `rpm`, `yum` | 6 |
| Reach other computers | Test the network, fetch from the web and log in elsewhere. | `ping`, `ip`, `curl`, `wget`, `netstat`, `ss`, `traceroute`, `ssh`, `rsync`, `scp`, `sftp`, `lynx`, `w3m` | 13 |
| Keep terminal sessions | Keep a terminal session alive and split it into panes. | `tmux`, `screen` | 2 |
| Write scripts | Save commands in a file, and make decisions and loops. | Shebang line (idea), Functions (idea), `[[`, `if`, `test`, `read`, `until`, `while`, `for`, `case`, `getopts`, `shift`, `declare`, `let`, `trap`, `wait`, `make`, `bc` | 16 |

## Notes

- **One group each.** A few commands could fit two places. `xargs` sits in Control the shell because it builds commands. `tee` sits in Send output because it copies a stream. `kill` sits in Manage running programs, with `ps` and `top`. `file` sits in Manage files, and `stat` in Investigate files and programs.
- **Manage files holds the permission commands.** `chmod`, `chown`, `chgrp` and `umask` are about files. `id`, `sudo`, `su` and `passwd` are really about people, but they sit here too so that "who may do what" stays in one place, as decided.
- **Two old groups are gone.** Pagers and View became Read files, and Output lost its name to Send output, which also holds `tee`.
- **Variants stay with their command.** `kill %1` is part of `kill`, `chmod +x` is part of `chmod`, and `\NAME` is part of `command`.
- **Left out on purpose.** The commands in the Skip list of the learning order (such as `groff`, `apropos` and `nl`) are not in any group.
