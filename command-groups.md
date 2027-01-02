---
---

# Command Groups

[Back to the field guide](README.md)

Every planned command belongs to one main group. Each group is named for the action that all of its commands share, as a verb and a noun, such as "Navigate the file system". A few commands are also listed in a second group when they do a second job, such as `sed` reading specific lines.

- Commands are in teaching order inside each group. The step comes from the learning order, `learning-order.md` in the repository.
- The Commands column lists everything that can appear in a shell command: programs, built-ins, keywords and the punctuation that joins them, such as `|`, `&&`, `;`, `:` and `$?`. Some ideas have no command, so they are not in it. Each belongs to the group named here: Job control in Manage running programs; Regular expressions, Chop and print and Capture, then write in Transform text and lines; ASCII and Unicode and UTF-8 in Encode and inspect data; vi mode at the prompt in Configure the shell; line editing keys in Configure the shell; the shebang line in Write shell scripts.
- A command that appears in two groups is listed, and counted, in both. The Notes at the bottom say which ones and why.

| Group | What it is for | Commands | Count |
| --- | --- | --- | --- |
| Identify commands | Find out what a name stands for: a program, a built-in, an alias or a function. | `type`, `command`, `which` | 3 |
| Run commands | Start programs and scripts, and build commands from other output. | `xargs`, `bash`, `bash -c` | 3 |
| Combine and chain commands | Join commands into one line: pipe output along, run the next one only if the last worked (or failed), run them in order or in the background, and check how they ended. | <code>&#124;</code>, <code>&#124;&amp;</code>, `&&`, <code>&#124;&#124;</code>, `;`, `&`, `!`, `$?`, `PIPESTATUS`, `:`, `true`, `false`, `( )`, `{ }`, `$( )`, `$(< file)` | 16 |
| Redirect input and output | Send output to a file, read input from a file or from text, send errors somewhere else, and choose whether an existing file may be replaced. | `>`, `>>`, <code>&gt;&#124;</code>, `<`, `<>`, `2>`, `2>>`, `2>&1`, `>&2`, `&>`, `&>>`, `<<`, `<<-`, `<<<`, `<( )`, `/dev/null` | 16 |
| Expand and quote words | Tell the shell to leave words alone, or to replace them: variables, math, file name patterns, lists of names and the home folder. | `'`, `"`, `\`, `$'...'`, `$VAR`, `$(( ))`, `{a,b}`, `{1..10}`, `*`, `?`, `[ ]`, `~` | 12 |
| Configure the shell | Shape how the shell behaves: aliases, variables, history and startup files. | `alias`, `history`, `!!`, `!$`, `env`, `printenv`, `set` | 7 |
| Get help | Find out how a command works. | `man`, `help`, `info` | 3 |
| Create output | Print text and values to the screen, a file or a pipe. | `echo`, `printf` | 2 |
| Navigate the file system | Know where you are and move around. | `pwd`, `cd`, `ls`, `tree` | 4 |
| Read files | Look at a file without changing it: all of it, a piece, specific lines, or a screen at a time. | `more`, `less`, `tee`, `cat`, `head`, `tail`, `grep`, `sed`, `awk` | 9 |
| Read and lint Markdown | Read Markdown in the terminal, check it for mistakes and format it, and convert it to other formats. | `less`, `bat`, `glow`, `pandoc`, `rumdl` | 5 |
| Manage files | Make, copy, move and remove files and folders, and set who may use them. | `mkdir`, `touch`, `mv`, `cp`, `rm`, `chmod`, `chgrp`, `chown`, `umask`, `ln` | 10 |
| Transform text and lines | Order, cut apart, combine and rewrite lines of text in a pipeline. | `sort`, `uniq`, `cut`, `paste`, `tr`, `column`, `fold`, `diff`, `sed`, `awk` | 10 |
| Query and generate structured data | Read, search, change and build JSON, YAML and TOML, with a small programming language (`jq`) or a few lines of Python when the job needs real logic. | `jq`, `yq`, `python3`, `python3 -c`, `python3 -m json.tool`, `python3 -` | 6 |
| Find and filter text and files | Find lines, files and things to pick from. | `grep`, `fzf`, `awk`, `find`, `fd`, `rg` | 6 |
| Edit files | Change a file by hand. | `nano`, `nvim`, `vi`, `vim`, `ed`, `ex` | 6 |
| Manage running programs | Start, pause, list, watch and stop programs. | `&`, `bg`, `fg`, `jobs`, `sleep`, `ps`, `kill`, `killall`, `top`, `htop`, `shutdown` | 11 |
| Save and share work | Keep a history of your files and put them on GitHub. | `git`, `gh` | 2 |
| Encode and inspect data | See the bytes, change the character set and turn data into safe text. | `xxd`, `iconv`, `base64`, `strings`, `sha256sum` | 5 |
| Manage users and privileges | Find out who you are, become another user and change passwords. | `id`, `sudo`, `su`, `passwd` | 4 |
| Work with date and time | Read and format the date and time, work out other dates, show the calendar, set the time on a file, time a command and run commands on a schedule. | `touch`, `cal`, `date`, `time`, `watch`, `timedatectl`, `crontab` | 7 |
| Manage disks and space | See drives and free space, and prepare and mount them. | `df`, `du`, `ncdu`, `free`, `lsblk`, `mount`, `umount`, `dd`, `fdisk`, `fsck`, `mkfs` | 11 |
| Investigate files and programs | Find out what a file is, how big it is and what a program does. | `file`, `wc`, `stat`, `exiftool`, `ldd`, `readelf`, `nm`, `objdump`, `binwalk`, `lsof`, `fuser`, `strace`, `ltrace`, `gdb`, `lldb`, `radare2` | 16 |
| Compress and bundle files | Squash files and pack folders into one file. | `bzip2`, `gzip`, `tar`, `unzip`, `zip` | 5 |
| Install and remove software | Add, update and remove programs. | `apt`, `apt-get`, `dpkg`, `dnf`, `rpm`, `yum` | 6 |
| Test and inspect the network | Check that a computer answers, and see your addresses, routes, open ports, what a computer offers and the packets on the wire. | `ping`, `ip`, `netstat`, `ss`, `traceroute`, `nmap`, `tcpdump`, `tshark`, `ngrep`, `termshark` | 10 |
| Fetch and browse the web | Download pages and files, talk to web services and read websites in the terminal. | `curl`, `wget`, `lynx`, `w3m` | 4 |
| Log in and copy files securely | Work on another computer over a secure connection, and copy files to and from it. | `ssh`, `rsync`, `scp`, `sftp` | 4 |
| Manage terminal sessions | Keep the terminal usable, and keep its sessions alive and split into panes. | `clear`, `reset`, `stty`, `tmux`, `screen` | 5 |
| Write shell scripts | Save commands in a file, pass variables to them, run them in your shell, and make decisions and loops. | `bash`, `bash -c`, `bash -n`, `bash -x`, `seq`, `python3`, `set`, `:`, `export`, `source`, `function`, `${ }`, `$1`, `$@`, `$#`, `#`, `[`, `[[`, `if`, `test`, `read`, `until`, `while`, `for`, `case`, `getopts`, `shift`, `declare`, `let`, `(( ))`, `$(( ))`, `trap`, `wait`, `shellcheck`, `shfmt`, `make`, `bc` | 37 |

## Notes

- **Main group versus second home.** `sed` and `awk` belong mainly to Transform text and lines, and `grep` to Find and filter text and files. All three also appear under Read files, because each can print specific lines of a file. `awk` also appears under Find and filter text and files, because `awk '/pattern/'` keeps the lines that match, as `grep` does. `touch` also appears under Work with date and time, because `touch -d '2020-01-01' file` sets a file's modified time to any date you name. `set` also appears under Write shell scripts, because `set -e`, `set -u`, `set -x` and `set -o pipefail` are the safety switches of a script. `$(( ))` is mainly a scripting tool, next to `let` and `bc`, and it also appears under Expand and quote words, because it is an expansion and works at the prompt as a calculator. `:` is mainly a way to chain and test commands, and it also appears under Write shell scripts, because it is the "do nothing" command that `if`, `while`, `case` and functions need where a command is required, and the way to start a line with a parameter expansion and nothing else. `python3` is mainly a way to read and build structured data, and it also appears under Write shell scripts, because agents put whole scripts in `python3 - <<'PY'` blocks. `bash` is mainly the way to run commands and scripts, and it also appears under Write shell scripts, because a script is a file you run with `bash script.sh`, and agents run `bash -c '...'` constantly. `less` is mainly a way to read files, and it also appears under Read and lint Markdown, because raw Markdown is made to be read in a pager. Add more second homes here when a command really does two jobs.
- **`tee` reads.** It sits in Read files, next to the pagers, because it lets you watch a stream while it is saved.
- **Permissions are split.** File permissions (`chmod`, `chown`, `chgrp`, `umask`) belong to Manage files. Who you are and what you may do (`id`, `sudo`, `su`, `passwd`) belong to Manage users and privileges.
- **`file` investigates.** It tells you what a file really is, so it sits with `stat` and `strings` in Investigate files and programs.
- **The shell is in three parts.** Identify commands holds `type`, `which` and `command`. Run commands holds `xargs` and `bash`. Configure the shell holds `alias`, `env`, `printenv`, `set` and `history`. `export` and `source` sit in Write shell scripts, since they pass variables to scripts and run them in your shell. They are still taught early, in the shell habits part.
- **Terminal sessions cover the window and the session.** `clear`, `reset` and `stty` clear, repair and tune the terminal window. `tmux` and `screen` keep a session alive and split it. They are taught far apart, in the shell habits part and the networks part.
- **`jq` and `yq` have a group of their own.** They are full languages, not filters. They read structured text (JSON and YAML), and they also build it, with conditions, loops and functions. Regular expressions and `grep` cannot do that.
- **`seq` is a scripting tool.** It is taught early, next to brace ranges like `{1..10}`, but it belongs to Write shell scripts. It is the way to count when braces are not available, such as in a plain `sh` script or when the end of the range is in a variable.
- **The network is in three groups.** Testing the network (`ping`, `ip`, `ss`), the web (`curl`, `wget`, `lynx`) and secure shell (`ssh`, `scp`, `sftp`). `rsync` sits with secure shell because it usually copies over `ssh`, though it also works between two folders on one computer.
- **Punctuation counts as a command.** The guide is read by people who scan for what they just saw in a command, or in an agent's output. So `|`, `&&`, `||`, `;`, `:`, `$?`, `>` and the rest have rows, even though only some are programs. `:`, `true` and `false` are built-ins. `!`, `{` and `[[` are shell keywords. `;` and the redirections are syntax. Quoting and expansion marks (`"`, `'`, `$VAR`, `{a,b}`, `*`, `~`) are in Expand and quote words, and the older backtick form of `$( )` is covered with `$( )`.
- **Packet sniffers live with the network tools.** `tcpdump` is the classic one. `tshark` is the command-line version of Wireshark, `ngrep` is `grep` for network traffic and `termshark` is a Wireshark-style screen in the terminal. Wireshark itself is a graphical program, so it is not a command here, but it is where you open a capture file. Only capture on computers and networks you own or may monitor.
- **Variants stay with their command.** `kill %1` is part of `kill`, `chmod +x` is part of `chmod`, and `\NAME` is part of `command`.
- **Left out on purpose.** A few commands are rare or have better replacements, such as `groff`, `apropos` and `nl`. They are in no group.
