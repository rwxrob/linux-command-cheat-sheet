# Command Groups

Every planned command belongs to one main group. Each group is named for the action that all of its commands share, as a verb and a noun, such as "Navigate the file system". A few commands are also listed in a second group when they do a second job, such as `sed` reading specific lines. A planning notebook, not part of the guide, so the site does not publish it.

- A ✔ after a command means it has been taught.
- "(also)" marks a command listed here as a second home. Its main group is where it is counted once.
- Commands are in teaching order inside each group. The step comes from [learning-order.md](learning-order.md).
- The stream slides still use the older one-word group names (Shell, Files, Text and so on). `cmd-table` also has a fixed 11-character Group column, so these longer names need the script changed before they can go on a slide.
- Some ideas have no command. They sit in the group they belong to: Job control in Manage running programs; Regular expressions and Chop and print in Transform text; ASCII and Unicode and UTF-8 in Encode and inspect data; Functions and the shebang line in Write shell scripts.

| Group | What it is for | Commands | Count |
| --- | --- | --- | --- |
| Identify commands | Find out what a name stands for: a program, a built-in, an alias or a function. | `type` ✔, `command`, `which` | 3 |
| Run commands | Start programs and scripts, and build commands from other output. | `xargs` ✔, `bash` ✔ | 2 |
| Configure the shell | Shape how the shell behaves: aliases, variables, history and startup files. | `alias`, `history`, `env`, `printenv`, `set`, `export`, `source` | 7 |
| Get help | Find out how a command works. | `man` ✔, `help` ✔, `info` ✔ | 3 |
| Create output | Print text and values to the screen, a file or a pipe. | `echo` ✔, `printf` ✔ | 2 |
| Navigate the file system | Know where you are and move around. | `pwd` ✔, `cd` ✔, `ls` ✔, `tree` ✔ | 4 |
| Read files | Look at a file without changing it: all of it, a piece, specific lines, or a screen at a time. | `more` ✔, `less` ✔, `tee` ✔, `cat` ✔, `head` ✔, `tail` ✔, `grep` ✔ (also), `sed` (also), `awk` (also) | 9 |
| Manage files | Make, copy, move and remove files and folders, and set who may use them. | `mkdir` ✔, `touch` ✔, `mv` ✔, `cp` ✔, `rm` ✔, `chmod`, `chgrp`, `chown`, `umask`, `ln` | 10 |
| Transform text | Count, order, cut apart, combine and rewrite lines of text in a pipeline. | `seq` ✔, `sort` ✔, `uniq` ✔, `wc` ✔, `cut`, `paste`, `tr`, `column`, `diff`, `sed`, `awk`, `jq`, `yq`, Regular expressions (idea), Chop and print (idea) | 13 |
| Find and filter text and files | Find lines, files and things to pick from. | `grep` ✔, `fzf`, `find`, `fd`, `rg` | 5 |
| Edit files | Change a file by hand. | `nano`, `nvim`, `vi`, `vim` | 4 |
| Manage running programs | Start, pause, list, watch and stop programs. | Job control (idea), `&`, `bg`, `fg`, `jobs`, `sleep`, `ps`, `kill`, `killall`, `top`, `htop`, `shutdown` | 11 |
| Save and share work | Keep a history of your files and put them on GitHub. | `git`, `gh` | 2 |
| Encode and inspect data | See the bytes, change the character set and turn data into safe text. | ASCII (idea), Unicode and UTF-8 (idea), `xxd`, `iconv`, `base64`, `strings`, `sha256sum` | 5 |
| Manage users and privileges | Find out who you are, become another user and change passwords. | `id`, `sudo`, `su`, `passwd` | 4 |
| Show the date | Ask the system for the date and the calendar. | `cal`, `date` | 2 |
| Manage disks and space | See drives and free space, and prepare and mount them. | `df`, `du`, `ncdu`, `free`, `lsblk`, `mount`, `umount`, `dd`, `fdisk`, `fsck`, `mkfs` | 11 |
| Investigate files and programs | Find out what a file is and what a program does. | `file` ✔, `stat`, `exiftool`, `ldd`, `readelf`, `nm`, `objdump`, `binwalk`, `lsof`, `fuser`, `strace`, `ltrace`, `gdb`, `lldb`, `radare2` | 15 |
| Compress and bundle files | Squash files and pack folders into one file. | `bzip2`, `gzip`, `tar`, `unzip`, `zip` | 5 |
| Install and remove software | Add, update and remove programs. | `apt`, `apt-get`, `dpkg`, `dnf`, `rpm`, `yum` | 6 |
| Reach other computers | Test the network, fetch from the web and log in elsewhere. | `ping`, `ip`, `curl`, `wget`, `netstat`, `ss`, `traceroute`, `ssh`, `rsync`, `scp`, `sftp`, `lynx`, `w3m` | 13 |
| Manage terminal sessions | Keep the terminal usable, and keep its sessions alive and split into panes. | `clear`, `reset`, `stty`, `tmux`, `screen` | 5 |
| Write shell scripts | Save commands in a file, and make decisions and loops. | Shebang line (idea), Functions (idea), `[[`, `if`, `test`, `read`, `until`, `while`, `for`, `case`, `getopts`, `shift`, `declare`, `let`, `trap`, `wait`, `make`, `bc` | 16 |

## Notes

- **Main group versus second home.** `sed` and `awk` belong mainly to Transform text, and `grep` to Find and filter text and files. All three also appear under Read files, because each can print specific lines of a file. Add more second homes to `also.tsv` in the generator when a command really does two jobs.
- **`tee` reads.** It sits in Read files, next to the pagers, because it lets you watch a stream while it is saved.
- **Permissions are split.** File permissions (`chmod`, `chown`, `chgrp`, `umask`) belong to Manage files. Who you are and what you may do (`id`, `sudo`, `su`, `passwd`) belong to Manage users and privileges.
- **`file` investigates.** It tells you what a file really is, so it sits with `stat` and `strings` in Investigate files and programs.
- **The shell is in three parts.** Identify commands holds `type`, `which` and `command`. Run commands holds `xargs` and `bash`. Configure the shell holds `alias`, `export`, `env`, `printenv`, `set`, `source` and `history`.
- **Terminal sessions cover the window and the session.** `clear`, `reset` and `stty` clear, repair and tune the terminal window. `tmux` and `screen` keep a session alive and split it. They are taught far apart, in the shell habits part and the networks part.
- **Variants stay with their command.** `kill %1` is part of `kill`, `chmod +x` is part of `chmod`, and `\NAME` is part of `command`.
- **Left out on purpose.** The commands in the Skip list of the learning order (such as `groff`, `apropos` and `nl`) are not in any group.
