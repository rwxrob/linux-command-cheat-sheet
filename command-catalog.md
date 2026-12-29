# Command Catalog

A planning notebook that aims to name every Linux command anyone might come across, with a one-line summary and whether it is current or on its way out. It is not part of the guide, so the site does not publish it. Which commands get an entry in the guide is decided in [command-ideas.md](command-ideas.md).

## Plan

1. **This system first.** Every keyword, built-in and program found on the machine this was started on (Ubuntu 26.04 LTS under WSL). That is the first table below.
2. **Then the rest.** Old and modern Linux commands that are not installed here, such as ones from other distributions and ones that have since been replaced. The catalog is for Linux only, so commands that exist only on macOS, the BSDs or other Unix systems are left out.
3. **Keep it current.** Add new commands as they appear, and mark old ones as deprecated (still works, but avoid it) or removed (gone), with what replaced them.

## Status Values

| Status | Meaning |
| --- | --- |
| current | Fine to use and teach. |
| deprecated | Still works, but newer tools replaced it. Name the replacement in Notes. |
| removed | No longer shipped on common systems. |
| unreviewed | Not looked at yet. Leave blank until reviewed. |

## How This Table Was Made

- Programs are the executable files in `/usr/bin`, `/usr/sbin`, `/usr/local/bin`, `/usr/local/sbin` and `/usr/games`. Personal and tool-specific folders in `PATH` were left out on purpose.
- Keywords and built-ins come from Bash (`compgen -k` and `compgen -b`), with summaries from `help -d NAME`.
- Program summaries come from the manual page index (`whatis`), sections 1, 6 and 8. A blank summary means the program has no manual page.
- A name can appear twice when it is both a built-in and a program, such as `[`.
- Status and Notes are blank until each command is reviewed.

## On This System

| Command | Kind | Summary | Status | Notes |
| --- | --- | --- | --- | --- |
| `!` | keyword | Execute PIPELINE, which can be a simple command, and negate PIPELINE's | | |
| `[[` | keyword | Execute conditional command. | | |
| `]]` | keyword |  | | |
| `case` | keyword | Execute commands based on pattern matching. | | |
| `coproc` | keyword | Create a coprocess named NAME. | | |
| `do` | keyword |  | | |
| `done` | keyword |  | | |
| `elif` | keyword |  | | |
| `else` | keyword |  | | |
| `esac` | keyword |  | | |
| `fi` | keyword |  | | |
| `for` | keyword | Execute commands for each member in a list. | | |
| `function` | keyword | Define shell function. | | |
| `if` | keyword | Execute commands based on conditional. | | |
| `in` | keyword |  | | |
| `select` | keyword | Select words from a list and execute commands. | | |
| `then` | keyword |  | | |
| `time` | keyword | Report time consumed by pipeline's execution. | | |
| `until` | keyword | Execute commands as long as a test does not succeed. | | |
| `while` | keyword | Execute commands as long as a test succeeds. | | |
| `{` | keyword | Group commands as a unit. | | |
| `}` | keyword |  | | |
| `.` | built-in | Execute commands from a file in the current shell. | | |
| `:` | built-in | Null command. | | |
| `[` | built-in | Evaluate conditional expression. | | |
| `alias` | built-in | Define or display aliases. | | |
| `bg` | built-in | Move jobs to the background. | | |
| `bind` | built-in | Set Readline key bindings and variables. | | |
| `break` | built-in | Exit for, while, or until loops. | | |
| `builtin` | built-in | Execute shell builtins. | | |
| `caller` | built-in | Return the context of the current subroutine call. | | |
| `cd` | built-in | Change the shell working directory. | | |
| `command` | built-in | Execute a simple command or display information about commands. | | |
| `compgen` | built-in | Display possible completions depending on the options. | | |
| `complete` | built-in | Specify how arguments are to be completed by Readline. | | |
| `compopt` | built-in | Modify or display completion options. | | |
| `continue` | built-in | Resume for, while, or until loops. | | |
| `declare` | built-in | Set variable values and attributes. | | |
| `dirs` | built-in | Display directory stack. | | |
| `disown` | built-in | Remove jobs from current shell. | | |
| `echo` | built-in | Write arguments to the standard output. | | |
| `enable` | built-in | Enable and disable shell builtins. | | |
| `eval` | built-in | Execute arguments as a shell command. | | |
| `exec` | built-in | Replace the shell with the given command. | | |
| `exit` | built-in | Exit the shell. | | |
| `export` | built-in | Set export attribute for shell variables. | | |
| `false` | built-in | Return an unsuccessful result. | | |
| `fc` | built-in | Display or execute commands from the history list. | | |
| `fg` | built-in | Move job to the foreground. | | |
| `getopts` | built-in | Parse option arguments. | | |
| `hash` | built-in | Remember or display program locations. | | |
| `help` | built-in | Display information about builtin commands. | | |
| `history` | built-in | Display or manipulate the history list. | | |
| `jobs` | built-in | Display status of jobs. | | |
| `kill` | built-in | Send a signal to a job. | | |
| `let` | built-in | Evaluate arithmetic expressions. | | |
| `local` | built-in | Define local variables. | | |
| `logout` | built-in | Exit a login shell. | | |
| `mapfile` | built-in | Read lines from the standard input into an indexed array variable. | | |
| `popd` | built-in | Remove directories from stack. | | |
| `printf` | built-in | Formats and prints ARGUMENTS under control of the FORMAT. | | |
| `pushd` | built-in | Add directories to stack. | | |
| `pwd` | built-in | Print the name of the current working directory. | | |
| `read` | built-in | Read a line from the standard input and split it into fields. | | |
| `readarray` | built-in | Read lines from a file into an array variable. | | |
| `readonly` | built-in | Mark shell variables as unchangeable. | | |
| `return` | built-in | Return from a shell function. | | |
| `set` | built-in | Set or unset values of shell options and positional parameters. | | |
| `shift` | built-in | Shift positional parameters. | | |
| `shopt` | built-in | Set and unset shell options. | | |
| `source` | built-in | Execute commands from a file in the current shell. | | |
| `suspend` | built-in | Suspend shell execution. | | |
| `test` | built-in | Evaluate conditional expression. | | |
| `times` | built-in | Display process times. | | |
| `trap` | built-in | Trap signals and other events. | | |
| `true` | built-in | Return a successful result. | | |
| `type` | built-in | Display information about command type. | | |
| `typeset` | built-in | Set variable values and attributes. | | |
| `ulimit` | built-in | Modify shell resource limits. | | |
| `umask` | built-in | Display or set file mode mask. | | |
| `unalias` | built-in | Remove each NAME from the list of defined aliases. | | |
| `unset` | built-in | Unset values and attributes of shell variables and functions. | | |
| `wait` | built-in | Wait for job completion and return exit status. | | |
| `NF` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `X11` | program |  | | |
| `[` | program | Check file types and compare values. | | |
| `aa-enabled` | program | test whether AppArmor is enabled | | |
| `aa-exec` | program | confine a program with the specified AppArmor profile | | |
| `aa-features-abi` | program | Extract, validate and manipulate AppArmor feature abis | | |
| `aa-load` | program | load precompiled AppArmor policy from cache location(s) | | |
| `aa-remove-unknown` | program | remove unknown AppArmor profiles | | |
| `aa-status` | program | display various information about the current AppArmor policy. | | |
| `aa-teardown` | program | unload all AppArmor profiles | | |
| `accessdb` | program | dumps the content of a man-db database in a human readable format | | |
| `aclocal` | program | Generate aclocal.m4 by scanning configure.ac | | |
| `aclocal-1.18` | program | Generate aclocal.m4 by scanning configure.ac | | |
| `acorn` | program | parse JavaScript file | | |
| `activate-global-python-argcomplete` | program | activate-global-python-argcomplete - argcomplete utility script | | |
| `add-apt-repository` | program | Adds a repository into the /etc/apt/sources.list or /etc/apt/sources.list.d or removes an existing one | | |
| `add-shell` | program | add shells to the list of valid login shells | | |
| `addgnupghome` | program | Create .gnupg home directories | | |
| `addgroup` | program | add or manipulate users or groups | | |
| `addr2line` | program | convert addresses or symbol+offset into file names and line numbers | | |
| `adduser` | program | add or manipulate users or groups | | |
| `agetty` | program | alternative Linux getty | | |
| `apparmor_parser` | program | loads AppArmor profiles into the kernel | | |
| `apparmor_status` | program | display various information about the current AppArmor policy. | | |
| `applygnupgdefaults` | program | Run gpgconf --apply-defaults for all users. | | |
| `apport-bug` | program | file a bug report using Apport, or update an existing report | | |
| `apport-cli` | program | Apport user interfaces for reporting problems | | |
| `apport-collect` | program | file a bug report using Apport, or update an existing report | | |
| `apport-unpack` | program | extract the fields of a problem report to separate files | | |
| `appstreamcli` | program | Handle AppStream metadata formats and query AppStream data | | |
| `apropos` | program | search the manual page names and descriptions | | |
| `apt` | program | command-line interface | | |
| `apt-add-repository` | program | Adds a repository into the /etc/apt/sources.list or /etc/apt/sources.list.d or removes an existing one | | |
| `apt-cache` | program | query the APT cache | | |
| `apt-cdrom` | program | APT CD-ROM management utility | | |
| `apt-config` | program | APT Configuration Query program | | |
| `apt-get` | program | APT package handling utility -- command-line interface | | |
| `apt-mark` | program | show, set and unset various settings for a package | | |
| `apt_hook_ubuntu_virt` | program |  | | |
| `ar` | program | create, modify, and extract from archives | | |
| `arch` | program | Display machine architecture | | |
| `arp` | program | manipulate the system ARP cache | | |
| `arpd` | program | userspace arp daemon. | | |
| `as` | program | the portable GNU assembler. | | |
| `atobm` | program | bitmap editor and converter utilities for the X Window System | | |
| `attr` | program | legacy tool to handle extended attributes on filesystem objects | | |
| `autoconf` | program | Generate configuration scripts | | |
| `autoheader` | program | Create a template header for configure | | |
| `autom4te` | program | Generate files and scripts thanks to M4 | | |
| `automake` | program | Generate Makefile.in files for configure from Makefile.am | | |
| `automake-1.18` | program | Generate Makefile.in files for configure from Makefile.am | | |
| `automat-visualize3` | program |  | | |
| `autoreconf` | program | Update generated configuration files | | |
| `autoscan` | program | Generate a preliminary configure.ac | | |
| `autoupdate` | program | Update a configure.ac to a newer Autoconf | | |
| `awk` | program | pattern scanning and processing language | | |
| `b2sum` | program |  | | |
| `badblocks` | program | search a device for bad blocks | | |
| `base32` | program | encode/decode data and print to standard output With no FILE, or when FILE is -, read standard input. | | |
| `base64` | program | encode/decode data and print to standard output With no FILE, or when FILE is -, read standard input. | | |
| `basename` | program | Print NAME with any leading directory components removed If specified, also remove a trailing SUFFIX | | |
| `basenc` | program | Encode/decode data and print to standard output With no FILE, or when FILE is -, read standard input. | | |
| `bash` | program | GNU Bourne-Again SHell | | |
| `bashbug` | program | report a bug in bash | | |
| `batcat` | program | a cat(1) clone with syntax highlighting and Git integration. | | |
| `bc` | program | An arbitrary precision calculator language | | |
| `bitmap` | program | bitmap editor and converter utilities for the X Window System | | |
| `blkdeactivate` | program | utility to deactivate block devices | | |
| `blkdiscard` | program | discard sectors on a device | | |
| `blkid` | program | locate/print block device attributes | | |
| `blockdev` | program | call block device ioctls from the command line | | |
| `bmtoa` | program | bitmap editor and converter utilities for the X Window System | | |
| `bridge` | program | show / manipulate bridge addresses and devices | | |
| `broadwayd` | program | Broadway display server | | |
| `bundle3.3` | program |  | | |
| `bundler3.3` | program |  | | |
| `bunzip2` | program | a block-sorting file compressor, v1.0.8 | | |
| `busctl` | program | Introspect the bus | | |
| `bwrap` | program | container setup utility | | |
| `byobu` | program | wrapper script for seeding a user's byobu configuration and launching a text based window manager (either screen or tmux) | | |
| `byobu-config` | program | Configuration utility for byobu | | |
| `byobu-ctrl-a` | program | Configure Byobu's ctrl-a behavior | | |
| `byobu-disable` | program | wrapper script for enabling/disabling automatic startup of byobu after login into text console | | |
| `byobu-disable-prompt` | program | add and remove a nice color prompt with a previous command timer to your shell configuration | | |
| `byobu-enable` | program | wrapper script for enabling/disabling automatic startup of byobu after login into text console | | |
| `byobu-enable-prompt` | program | add and remove a nice color prompt with a previous command timer to your shell configuration | | |
| `byobu-export` | program | DEPRECATED | | |
| `byobu-janitor` | program | script for cleaning and upgrading environment after upgrades | | |
| `byobu-keybindings` | program | toggle on/off Byobu's keybindings | | |
| `byobu-launch` | program | Byobu Launcher | | |
| `byobu-launcher` | program | Byobu Launcher | | |
| `byobu-launcher-install` | program | Byobu Launcher installation utility | | |
| `byobu-launcher-uninstall` | program | Byobu Launcher uninstallation utility | | |
| `byobu-layout` | program | Save and restore byobu-tmux layouts | | |
| `byobu-prompt` | program | add and remove a nice color prompt with a previous command timer to your shell configuration | | |
| `byobu-quiet` | program | Silence all of Byobu's status indicators and eliminate the hardstatus line | | |
| `byobu-reconnect-sockets` | program | Sourcable script that updates GPG_AGENT_INFO and DBUS_SESSION_BUS_ADDRESS in the environment | | |
| `byobu-screen` | program | Launch byobu with screen as the backend | | |
| `byobu-select-backend` | program | select your default Byobu backend window manager | | |
| `byobu-select-profile` | program | select your Byobu foreground and background colors | | |
| `byobu-select-session` | program | select and connect to a byobu session | | |
| `byobu-shell` | program | Print the message of the day and launch a shell | | |
| `byobu-silent` | program | Silence all of Byobu's status indicators, eliminate the hardstatus line, and the window list | | |
| `byobu-status` | program | displays status suitable for printing by the BYOBU_BACKEND | | |
| `byobu-status-detail` | program | Wrapper that uses a sensible pager | | |
| `byobu-tmux` | program | Launch byobu with tmux as the backend | | |
| `byobu-ugraph` | program | helper script for notification history graphs | | |
| `byobu-ulevel` | program | helper script for notification level indicators | | |
| `bzcat` | program | decompresses files to stdout | | |
| `bzcmp` | program | compare bzip2 compressed files | | |
| `bzdiff` | program | compare bzip2 compressed files | | |
| `bzegrep` | program | search possibly bzip2 compressed files for a regular expression | | |
| `bzexe` | program | compress executable files in place | | |
| `bzfgrep` | program | search possibly bzip2 compressed files for a regular expression | | |
| `bzgrep` | program | search possibly bzip2 compressed files for a regular expression | | |
| `bzip2` | program | a block-sorting file compressor, v1.0.8 | | |
| `bzip2recover` | program | recovers data from damaged bzip2 files | | |
| `bzless` | program | file perusal filter for crt viewing of bzip2 compressed text | | |
| `bzmore` | program | file perusal filter for crt viewing of bzip2 compressed text | | |
| `c++` | program | GNU project C and C++ compiler | | |
| `c++filt` | program | demangle C++ and Java symbols | | |
| `c89` | program | ANSI (1989) C compiler | | |
| `c89-gcc` | program | ANSI (1989) C compiler | | |
| `c99` | program | ANSI (1999) C compiler | | |
| `c99-gcc` | program | ANSI (1999) C compiler | | |
| `c_rehash` | program | Create symbolic links to files named by the hash values | | |
| `capsh` | program | capability shell wrapper | | |
| `captoinfo` | program | convert a termcap description into a terminfo description | | |
| `cat` | program | Concatenate FILE(s), or standard input, to standard output With no FILE, or when FILE is -, read standard input. | | |
| `catman` | program | create or update the pre-formatted manual pages | | |
| `cautious-launcher` | program |  | | |
| `cc` | program | GNU project C and C++ compiler | | |
| `cfdisk` | program | display or manipulate a disk partition table | | |
| `cftp3` | program |  | | |
| `cgdisk` | program | Curses-based GUID partition table (GPT) manipulator | | |
| `chage` | program | change user password expiry information | | |
| `chardet` | program | universal character encoding detector | | |
| `chardetect` | program | universal character encoding detector | | |
| `chattr` | program | change file attributes on a Linux file system | | |
| `chcon` | program | Change the SELinux security context of each FILE to CONTEXT. With --reference, change the security context of each FILE to that of RFILE. | | |
| `check-bios-nx` | program | determine if BIOS has blocked CPU's NX capabilities | | |
| `chfn` | program | change real user name and information | | |
| `chgpasswd` | program | update group passwords in batch mode | | |
| `chgrp` | program | Change the group of each FILE to GROUP. | | |
| `chkfont` | program | checks figlet 2.0 and up font files for format errors | | |
| `chmod` | program | Change the mode of each FILE to MODE. With --reference, change the mode of each FILE to that of RFILE. | | |
| `choom` | program | display and adjust OOM-killer score. | | |
| `chown` | program | Change file owner and group | | |
| `chpasswd` | program | update passwords in batch mode | | |
| `chronyc` | program | command-line interface for chrony daemon | | |
| `chronyd` | program | chrony daemon | | |
| `chroot` | program | Run COMMAND with root directory set to NEWROOT. | | |
| `chrt` | program | manipulate the real-time attributes of a process | | |
| `chsh` | program | change login shell | | |
| `chvt` | program | change foreground virtual terminal | | |
| `ckbcomp` | program | compile a XKB keyboard description to a keymap suitable for loadkeys or kbdcontrol | | |
| `ckeygen3` | program |  | | |
| `cksum` | program | Print CRC and size for each file | | |
| `clear` | program | clear the terminal screen | | |
| `clear_console` | program | clear the console | | |
| `cloud-id` | program | Report the canonical cloud-id for this instance | | |
| `cloud-init` | program | Cloud instance initialization | | |
| `cloud-init-per` | program | Run a command with arguments at a specific frequency | | |
| `cmp` | program | compare two files byte by byte | | |
| `codepage` | program | extract a codepage from an MSDOS codepage file | | |
| `col` | program | filter reverse line feeds from input | | |
| `col1` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col2` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col3` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col4` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col5` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col6` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col7` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col8` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `col9` | program | awk and print a column (based on the name of the program, 1-9) | | |
| `colcrt` | program | filter nroff output for CRT previewing | | |
| `colrm` | program | remove columns from a file | | |
| `column` | program | columnate lists | | |
| `comm` | program | Compare two sorted files line by line. | | |
| `compose` | program | execute programs via entries in the mailcap file | | |
| `conch3` | program |  | | |
| `config_data` | program | Query or change configuration of Perl modules | | |
| `cool-retro-term` | program | terminal emulator mimicking the old cathode display | | |
| `corelist` | program | a commandline frontend to Module::CoreList | | |
| `corepack` | program | Access npm, Yarn and pnpm without having to install them | | |
| `coreutils` | program | (unknown subject) | | |
| `cp` | program | copy files and directories | | |
| `cpan` | program | easily interact with CPAN from the command line | | |
| `cpan5.40-x86_64-linux-gnu` | program | easily interact with CPAN from the command line | | |
| `cpanfile-dump` | program | Dump prerequisites from a cpanfile | | |
| `cpanm` | program | get, unpack build and install modules from CPAN | | |
| `cpansign` | program | (unknown subject) | | |
| `cpp` | program |  | | |
| `cpp-15` | program |  | | |
| `cron` | program | daemon to execute scheduled commands (Vixie Cron) | | |
| `crontab` | program | maintain crontab files for individual users (Vixie Cron) | | |
| `csplit` | program | Split a file into sections determined by context lines | | |
| `ctail` | program | watch and colorize a logfile | | |
| `ctstat` | program | unified linux network statistics | | |
| `curl` | program | transfer a URL | | |
| `cut` | program | Prints specified byte or field columns from each line of stdin or the input files | | |
| `cvtsudoers.ws` | program | convert between sudoers file formats | | |
| `dash` | program | command interpreter (shell) | | |
| `date` | program | Print or set the system date and time | | |
| `dbus-cleanup-sockets` | program | clean up leftover sockets in a directory | | |
| `dbus-daemon` | program | Message bus daemon | | |
| `dbus-launch` | program | Utility to start a message bus from a shell script | | |
| `dbus-monitor` | program | debug probe to print message bus messages | | |
| `dbus-run-session` | program | start a process as a new D-Bus session | | |
| `dbus-send` | program | Send a message to a message bus | | |
| `dbus-update-activation-environment` | program | update environment used for D-Bus session services | | |
| `dbus-uuidgen` | program | Utility to generate UUIDs | | |
| `dcb` | program | show / manipulate DCB (Data Center Bridging) settings | | |
| `dd` | program | Copy, and optionally convert, a file system resource | | |
| `deallocvt` | program | deallocate unused virtual consoles | | |
| `deb-systemd-helper` | program | subset of systemctl for machines not running systemd | | |
| `deb-systemd-invoke` | program | wrapper around systemctl, respecting policy-rc.d | | |
| `debconf` | program | run a debconf-using program | | |
| `debconf-apt-progress` | program | install packages using debconf to display a progress bar | | |
| `debconf-communicate` | program | communicate with debconf | | |
| `debconf-copydb` | program | copy a debconf database | | |
| `debconf-escape` | program | helper when working with debconf's escape capability | | |
| `debconf-set-selections` | program | insert new values into the debconf database | | |
| `debconf-show` | program | query the debconf database | | |
| `debian-distro-info` | program | provides information about Debian's distributions | | |
| `debugfs` | program | ext2/ext3/ext4 file system debugger | | |
| `delgroup` | program | remove a user or group from the system | | |
| `deluser` | program | remove a user or group from the system | | |
| `depmod` | program | Generate modules.dep and map files. | | |
| `devlink` | program | Devlink tool | | |
| `df` | program | report file system space usage | | |
| `dh_autotools-dev_restoreconfig` | program | restore config.sub and config.guess | | |
| `dh_autotools-dev_updateconfig` | program | update config.sub and config.guess | | |
| `dh_bash-completion` | program | install bash completions for package | | |
| `dh_installxmlcatalogs` | program | install and register XML catalog files | | |
| `dhcpcd` | program | a DHCP client | | |
| `diff` | program | compare files line by line | | |
| `diff3` | program | compare three files line by line | | |
| `dir` | program | List directory contents. Ignore files and directories starting with a '.' by default | | |
| `dircolors` | program | Output commands to set the LS_COLORS environment variable. | | |
| `dirmngr` | program | GnuPG's network access daemon | | |
| `dirmngr-client` | program | Tool to access the Dirmngr services | | |
| `dirname` | program | Strip last component from file name | | |
| `distro-info` | program | provides information about the distributions' releases | | |
| `dmesg` | program | print or control the kernel ring buffer | | |
| `dmsetup` | program | low level logical volume management | | |
| `dmstats` | program | device-mapper statistics management | | |
| `dnsdomainname` | program | show the system's DNS domain name | | |
| `dnsmasq` | program | A lightweight DHCP and caching DNS server. | | |
| `do-release-upgrade` | program | upgrade operating system to latest release | | |
| `domainname` | program | show or set the system's NIS/YP domain name | | |
| `dpkg` | program | package manager for Debian | | |
| `dpkg-architecture` | program | set and determine the architecture for package building | | |
| `dpkg-buildapi` | program | returns the build API level to use during package build | | |
| `dpkg-buildflags` | program | returns build flags to use during package build | | |
| `dpkg-buildpackage` | program | build binary or source packages from sources | | |
| `dpkg-buildtree` | program | helper for build tree operations during package builds | | |
| `dpkg-checkbuilddeps` | program | check build dependencies and conflicts | | |
| `dpkg-deb` | program | Debian package archive (.deb) manipulation tool | | |
| `dpkg-distaddfile` | program | add entries to debian/files | | |
| `dpkg-divert` | program | override a package's version of a file | | |
| `dpkg-genbuildinfo` | program | generate Debian .buildinfo files | | |
| `dpkg-genchanges` | program | generate Debian .changes files | | |
| `dpkg-gencontrol` | program | generate Debian control files | | |
| `dpkg-gensymbols` | program | generate symbols files (shared library dependency information) | | |
| `dpkg-maintscript-helper` | program | works around known dpkg limitations in maintainer scripts | | |
| `dpkg-mergechangelogs` | program | 3-way merge of debian/changelog files | | |
| `dpkg-name` | program | rename Debian packages to full package names | | |
| `dpkg-parsechangelog` | program | parse Debian changelog files | | |
| `dpkg-preconfigure` | program | let packages ask questions prior to their installation | | |
| `dpkg-query` | program | a tool to query the dpkg database | | |
| `dpkg-realpath` | program | print the resolved pathname with DPKG_ROOT support | | |
| `dpkg-reconfigure` | program | reconfigure an already installed package | | |
| `dpkg-scanpackages` | program | create Packages index files | | |
| `dpkg-scansources` | program | create Sources index files | | |
| `dpkg-shlibdeps` | program | generate shared library substvar dependencies | | |
| `dpkg-source` | program | Debian source package (.dsc) manipulation tool | | |
| `dpkg-split` | program | Debian package archive split/join tool | | |
| `dpkg-statoverride` | program | override ownership and mode of files | | |
| `dpkg-trigger` | program | a package trigger utility | | |
| `dpkg-vendor` | program | queries information about distribution vendors | | |
| `dpll` | program | Digital Phase Locked Loop (DPLL) subsystem management | | |
| `du` | program | Estimate file space usage | | |
| `dumpe2fs` | program | dump ext2/ext3/ext4 file system information | | |
| `dumpkeys` | program | dump keyboard translation tables | | |
| `e2freefrag` | program | report free space fragmentation information | | |
| `e2fsck` | program | check a Linux ext2/ext3/ext4 file system | | |
| `e2image` | program | Save critical ext2/ext3/ext4 file system metadata to a file | | |
| `e2label` | program | Change the label on an ext2/ext3/ext4 file system | | |
| `e2mmpstatus` | program | Check MMP status of an ext4 file system | | |
| `e2scrub` | program | check the contents of a mounted ext[234] file system | | |
| `e2scrub_all` | program | check all mounted ext[234] file systems for errors. | | |
| `e2undo` | program | Replay an undo log for an ext2/ext3/ext4 file system | | |
| `e4crypt` | program | ext4 file system encryption utility | | |
| `e4defrag` | program | online defragmenter for ext4 file system | | |
| `eatmydata` | program | transparently disable fsync() and other data-to-disk synchronization calls | | |
| `ec2metadata` | program |  | | |
| `echo` | program | Display a line of text | | |
| `ed` | program | line-oriented text editor | | |
| `edit` | program | execute programs via entries in the mailcap file | | |
| `editor` | program | Nano's ANOther text editor, inspired by Pico | | |
| `egrep` | program | print lines that match patterns | | |
| `eject` | program | eject removable media | | |
| `elfedit` | program | update ELF header and program property of ELF files | | |
| `enc2xs` | program | - Perl Encode Module Generator | | |
| `encguess` | program | guess character encodings of files | | |
| `env` | program | Set each NAME to VALUE in the environment and run COMMAND | | |
| `envsubst` | program | substitutes environment variables in shell format strings | | |
| `eqn` | program | format mathematics (equations) for groff or MathML | | |
| `erb` | program | Ruby Templating | | |
| `erb3.3` | program | Ruby Templating | | |
| `ethtool` | program | query or control network driver and hardware settings | | |
| `ex` | program | Vi IMproved, a programmer's text editor | | |
| `expand` | program | Convert tabs in each FILE to spaces, writing to standard output. With no FILE, or when FILE is -, read standard input. | | |
| `expiry` | program | check and enforce password expiration policy | | |
| `expr` | program | Print the value of EXPRESSION to standard output | | |
| `factor` | program | Print the prime factors of the given NUMBER(s). If none are specified, read from standard input. | | |
| `faillock` | program | Tool for displaying and modifying the authentication failure record files | | |
| `faked-sysv` | program | daemon that remembers fake ownership/permissions of files manipulated by fakeroot processes. | | |
| `faked-tcp` | program | daemon that remembers fake ownership/permissions of files manipulated by fakeroot processes. | | |
| `fakeroot` | program | run a command in an environment faking root privileges for file manipulation | | |
| `fakeroot-sysv` | program | run a command in an environment faking root privileges for file manipulation | | |
| `fakeroot-tcp` | program | run a command in an environment faking root privileges for file manipulation | | |
| `fallocate` | program | preallocate or deallocate space to a file | | |
| `false` | program | Returns false, an unsuccessful exit status. | | |
| `fc-cache` | program | build font information cache files | | |
| `fc-cat` | program | read font information cache files | | |
| `fc-conflist` | program | list the configuration files processed by Fontconfig | | |
| `fc-list` | program | list available fonts | | |
| `fc-match` | program | match available fonts | | |
| `fc-pattern` | program | parse and show pattern | | |
| `fc-query` | program | query font files | | |
| `fc-scan` | program | scan font files or directories | | |
| `fc-validate` | program | validate font files | | |
| `fdisk` | program | manipulate disk partition table | | |
| `ffmpeg` | program | ffmpeg media converter | | |
| `ffplay` | program | FFplay media player | | |
| `ffprobe` | program | ffprobe media prober | | |
| `fgconsole` | program | print the number of the active VT. | | |
| `fgrep` | program | print lines that match patterns | | |
| `figlet` | program | display large characters made up of ordinary screen characters | | |
| `figlet-figlet` | program | display large characters made up of ordinary screen characters | | |
| `figlet-utf8` | program | display large characters made up of ordinary screen characters | | |
| `figlist` | program | lists figlet fonts and control files | | |
| `file` | program | determine file type | | |
| `filefrag` | program | report on file fragmentation | | |
| `find` | program | search for files in a directory hierarchy | | |
| `findfs` | program | find a filesystem by label or UUID | | |
| `findmnt` | program | find a filesystem | | |
| `fixparts` | program | MBR partition table repair utility | | |
| `flock` | program | manage locks from shell scripts | | |
| `fmt` | program | Reformat paragraphs from input (or standard input) to stdout. | | |
| `fold` | program | Writes each file (or standard input if no files are given) to standard output whilst breaking long lines | | |
| `free` | program | Display amount of free and used memory in the system | | |
| `fsck` | program | check and repair a Linux filesystem | | |
| `fsck.ext2` | program | check a Linux ext2/ext3/ext4 file system | | |
| `fsck.ext3` | program | check a Linux ext2/ext3/ext4 file system | | |
| `fsck.ext4` | program | check a Linux ext2/ext3/ext4 file system | | |
| `fsfreeze` | program | suspend access to a filesystem (Ext3/4, ReiserFS, JFS, XFS) | | |
| `fstab-decode` | program | run a command with fstab-encoded arguments | | |
| `fstrim` | program | discard unused blocks on a mounted filesystem | | |
| `funzip` | program | filter for extracting from a ZIP archive in a pipe | | |
| `fuser` | program | identify processes using files or sockets | | |
| `fusermount` | program | mount and unmount FUSE filesystems | | |
| `fusermount3` | program | mount and unmount FUSE filesystems | | |
| `g++` | program | GNU project C and C++ compiler | | |
| `g++-15` | program | GNU project C and C++ compiler | | |
| `gapplication` | program | D-Bus application launcher | | |
| `gawk` | program | pattern scanning and processing language | | |
| `gawkbug` | program | report a bug in gawk | | |
| `gcc` | program | GNU project C and C++ compiler | | |
| `gcc-15` | program | GNU project C and C++ compiler | | |
| `gcc-ar` | program | a wrapper around ar adding the --plugin option | | |
| `gcc-ar-15` | program | a wrapper around ar adding the --plugin option | | |
| `gcc-nm` | program | a wrapper around nm adding the --plugin option | | |
| `gcc-nm-15` | program | a wrapper around nm adding the --plugin option | | |
| `gcc-ranlib` | program | a wrapper around ranlib adding the --plugin option | | |
| `gcc-ranlib-15` | program | a wrapper around ranlib adding the --plugin option | | |
| `gcov` | program | coverage testing tool | | |
| `gcov-15` | program | coverage testing tool | | |
| `gcov-dump` | program | offline gcda and gcno profile dump tool | | |
| `gcov-dump-15` | program | offline gcda and gcno profile dump tool | | |
| `gcov-tool` | program | offline gcda profile processing tool | | |
| `gcov-tool-15` | program | offline gcda profile processing tool | | |
| `gdbus` | program | Tool for working with D-Bus objects | | |
| `gdisk` | program | Interactive GUID partition table (GPT) manipulator | | |
| `gem` | program |  | | |
| `gem3.3` | program | frontend to RubyGems, the Ruby package manager | | |
| `gencat` | program | Generate message catalog | | |
| `genl` | program | generic netlink utility frontend | | |
| `gensquashfs` | program | generate squashfs images | | |
| `geqn` | program | format mathematics (equations) for groff or MathML | | |
| `getcap` | program | examine file capabilities | | |
| `getconf` | program | Query system configuration variables (sysconf) | | |
| `getent` | program | get entries from Name Service Switch libraries | | |
| `getfattr` | program | get extended attributes of filesystem objects | | |
| `getkeycodes` | program | print kernel scancode-to-keycode mapping table | | |
| `getopt` | program | parse command options (enhanced) | | |
| `getpcaps` | program | display process capabilities | | |
| `getsubids` | program | get the subordinate id ranges for a user | | |
| `gettext` | program | translate message | | |
| `gettext.sh` | program |  | | |
| `getty` | program | alternative Linux getty | | |
| `gh` | program | GitHub CLI | | |
| `ginstall-info` | program | update info/dir entries | | |
| `gio` | program | GIO commandline tool | | |
| `gio-querymodules` | program | GIO module cache creation | | |
| `git` | program | the stupid content tracker | | |
| `git-receive-pack` | program | Receive what is pushed into the repository | | |
| `git-shell` | program | Restricted login shell for Git-only SSH access | | |
| `git-upload-archive` | program | Send archive back to git-archive | | |
| `git-upload-pack` | program | Send objects packed back to git-fetch-pack | | |
| `glib-compile-schemas` | program | GSettings schema compiler | | |
| `glow` | program | Render markdown on the CLI, with pizzazz! | | |
| `glycin-thumbnailer` | program |  | | |
| `gmake` | program | GNU Make utility to maintain groups of programs | | |
| `gnu[` | program |  | | |
| `gnuarch` | program | print machine hardware name (same as uname -m) | | |
| `gnub2sum` | program | compute and check BLAKE2 message digest | | |
| `gnubase32` | program | base32 encode/decode data and print to standard output | | |
| `gnubase64` | program | base64 encode/decode data and print to standard output | | |
| `gnubasename` | program | strip directory and suffix from filenames | | |
| `gnubasenc` | program | Encode/decode data and print to standard output | | |
| `gnucat` | program | concatenate files and print on the standard output | | |
| `gnuchcon` | program | change file security context | | |
| `gnuchgrp` | program | change group ownership | | |
| `gnuchmod` | program | change file mode bits | | |
| `gnuchown` | program | change file owner and group | | |
| `gnuchroot` | program | run command or interactive shell with special root directory | | |
| `gnucksum` | program | compute and verify file checksums | | |
| `gnucomm` | program | compare two sorted files line by line | | |
| `gnucp` | program | copy files and directories | | |
| `gnucsplit` | program | split a file into sections determined by context lines | | |
| `gnucut` | program | remove sections from each line of files | | |
| `gnudate` | program | print or set the system date and time | | |
| `gnudd` | program | convert and copy a file | | |
| `gnudf` | program | report file system space usage | | |
| `gnudir` | program | list directory contents | | |
| `gnudircolors` | program | color setup for ls | | |
| `gnudirname` | program | strip last component from file name | | |
| `gnudu` | program | estimate file space usage | | |
| `gnuecho` | program | display a line of text | | |
| `gnuenv` | program | run a program in a modified environment | | |
| `gnuexpand` | program | convert tabs to spaces | | |
| `gnuexpr` | program | evaluate expressions | | |
| `gnufactor` | program | factor numbers | | |
| `gnufalse` | program | do nothing, unsuccessfully | | |
| `gnufmt` | program | simple optimal text formatter | | |
| `gnufold` | program | wrap each input line to fit in specified width | | |
| `gnugroups` | program | print the groups a user is in | | |
| `gnuhead` | program | output the first part of files | | |
| `gnuhostid` | program | print the numeric identifier for the current host | | |
| `gnuid` | program | print real and effective user and group IDs | | |
| `gnuinstall` | program | copy files and set attributes | | |
| `gnujoin` | program | join lines of two files on a common field | | |
| `gnulink` | program | call the link function to create a link to a file | | |
| `gnuln` | program | make links between files | | |
| `gnulogname` | program | print user's login name | | |
| `gnuls` | program | list directory contents | | |
| `gnumd5sum` | program | compute and check MD5 message digest | | |
| `gnumkdir` | program | make directories | | |
| `gnumkfifo` | program | make FIFOs (named pipes) | | |
| `gnumknod` | program | make block or character special files | | |
| `gnumktemp` | program | create a temporary file or directory | | |
| `gnumv` | program | move (rename) files | | |
| `gnunice` | program | run a program with modified scheduling priority | | |
| `gnunl` | program | number lines of files | | |
| `gnunohup` | program | run a command immune to hangups, with output to a non-tty | | |
| `gnunproc` | program | print the number of processing units available | | |
| `gnunumfmt` | program | Convert numbers from/to human-readable strings | | |
| `gnuod` | program | dump files in octal and other formats | | |
| `gnupaste` | program | merge lines of files | | |
| `gnupathchk` | program | check whether file names are valid or portable | | |
| `gnupinky` | program | lightweight finger | | |
| `gnupr` | program | convert text files for printing | | |
| `gnuprintenv` | program | print all or part of environment | | |
| `gnuprintf` | program | format and print data | | |
| `gnuptx` | program | produce a permuted index of file contents | | |
| `gnupwd` | program | print name of current/working directory | | |
| `gnureadlink` | program | print resolved symbolic links or canonical file names | | |
| `gnurealpath` | program | print the resolved path | | |
| `gnurm` | program | remove files or directories | | |
| `gnurmdir` | program | remove empty directories | | |
| `gnuruncon` | program | run command with specified security context | | |
| `gnuseq` | program | print a sequence of numbers | | |
| `gnusha1sum` | program | compute and check SHA1 message digest | | |
| `gnusha224sum` | program | compute and check SHA224 message digest | | |
| `gnusha256sum` | program | compute and check SHA256 message digest | | |
| `gnusha384sum` | program | compute and check SHA384 message digest | | |
| `gnusha512sum` | program | compute and check SHA512 message digest | | |
| `gnushred` | program | overwrite a file to hide its contents, and optionally delete it | | |
| `gnushuf` | program | generate random permutations | | |
| `gnusleep` | program | delay for a specified amount of time | | |
| `gnusort` | program | sort lines of text files | | |
| `gnusplit` | program | split a file into pieces | | |
| `gnustat` | program | display file or file system status | | |
| `gnustdbuf` | program | Run COMMAND, with modified buffering operations for its standard streams. | | |
| `gnustty` | program | change and print terminal line settings | | |
| `gnusum` | program | checksum and count the blocks in a file | | |
| `gnusync` | program | Synchronize cached writes to persistent storage | | |
| `gnutac` | program | concatenate and print files in reverse | | |
| `gnutail` | program | output the last part of files | | |
| `gnutee` | program | read from standard input and write to standard output and files | | |
| `gnutest` | program | check file types and compare values | | |
| `gnutimeout` | program | run a command with a time limit | | |
| `gnutouch` | program | change file timestamps | | |
| `gnutr` | program | translate or delete characters | | |
| `gnutrue` | program | do nothing, successfully | | |
| `gnutruncate` | program | shrink or extend the size of a file to the specified size | | |
| `gnutsort` | program | perform topological sort | | |
| `gnutty` | program | print the file name of the terminal connected to standard input | | |
| `gnuuname` | program | print system information | | |
| `gnuunexpand` | program | convert spaces to tabs | | |
| `gnuuniq` | program | report or omit repeated lines | | |
| `gnuunlink` | program | call the unlink function to remove the specified file | | |
| `gnuusers` | program | print the user names of users currently logged in to the current host | | |
| `gnuvdir` | program | list directory contents | | |
| `gnuwc` | program | print newline, word, and byte counts for each file | | |
| `gnuwho` | program | show who is logged on | | |
| `gnuwhoami` | program | print effective user name | | |
| `gnuyes` | program | output a string repeatedly until killed | | |
| `gp-archive` | program |  | | |
| `gp-collect-app` | program |  | | |
| `gp-display-html` | program |  | | |
| `gp-display-src` | program |  | | |
| `gp-display-text` | program |  | | |
| `gpasswd` | program | administer /etc/group and /etc/gshadow | | |
| `gpg` | program | OpenPGP encryption and signing tool | | |
| `gpg-agent` | program | Secret key management for GnuPG | | |
| `gpg-connect-agent` | program | Communicate with a running agent | | |
| `gpg-mail-tube` | program | Encrypt rfc822 formatted mail in a pipeline | | |
| `gpg-wks-client` | program | Client for the Web Key Service | | |
| `gpgconf` | program | Modify .gnupg home directories | | |
| `gpgparsemail` | program | Parse a mail message into an annotated format | | |
| `gpgsm` | program | CMS encryption and signing tool | | |
| `gpgsplit` | program | Split an OpenPGP message into packets | | |
| `gpgtar` | program | Encrypt or sign files into an archive | | |
| `gpgv` | program | Verify OpenPGP signatures | | |
| `gpic` | program | compile pictures for troff or TeX | | |
| `gprof` | program | display call graph profile data | | |
| `gprofng` | program | The next generation GNU application profiling tool | | |
| `gprofng-archive` | program | Archive gprofng experiment data | | |
| `gprofng-collect-app` | program | Collect performance data for the target application | | |
| `gprofng-display-html` | program | Generate an HTML based directory structure to browse the profiles | | |
| `gprofng-display-src` | program | Display source code and optionally disassembly of the target object | | |
| `gprofng-display-text` | program | Display the performance data in plain text format | | |
| `gprofng-gmon` | program |  | | |
| `grep` | program | print lines that match patterns | | |
| `gresource` | program | GResource tool | | |
| `groff` | program | front end to the GNU roff document formatting system | | |
| `grog` | program | “groff guess”-infer the groff command a document requires | | |
| `grops` | program | groff output driver for PostScript | | |
| `grotty` | program | groff output driver for typewriter-like (terminal) devices | | |
| `groupadd` | program | create a new group | | |
| `groupdel` | program | delete a group | | |
| `groupmod` | program | modify a group definition on the system | | |
| `groups` | program | Print group memberships for each USERNAME or, if no USERNAME is specified, for the current process (which may differ if the groups data‐base has changed). | | |
| `growpart` | program | extend a partition in a partition table to fill available space | | |
| `grpck` | program | verify integrity of group files | | |
| `grpconv` | program | convert to and from shadow passwords and groups | | |
| `grpunconv` | program | convert to and from shadow passwords and groups | | |
| `gsettings` | program | GSettings configuration tool | | |
| `gtbl` | program | prepare tables for groff documents | | |
| `gtk-builder-tool` | program | GtkBuilder file utility | | |
| `gtk-encode-symbolic-svg` | program | Symbolic icon conversion utility | | |
| `gtk-launch` | program | Launch an application | | |
| `gtk-query-settings` | program | Utility to print name and value of all GtkSettings properties | | |
| `gtk-update-icon-cache` | program | Icon theme caching utility | | |
| `gtk4-update-icon-cache` | program | Icon theme caching utility | | |
| `gunzip` | program | compress or expand files | | |
| `gzexe` | program | compress executable files in place | | |
| `gzip` | program | compress or expand files | | |
| `h2ph` | program | convert .h C header files to .ph Perl header files | | |
| `h2xs` | program | convert .h C header files to Perl extensions | | |
| `halt` | program | Power off, reboot, or halt the machine | | |
| `hardlink` | program | link multiple copies of a file | | |
| `hashsum` | program |  | | |
| `hd` | program | display file contents in hexadecimal, decimal, octal, or ascii | | |
| `head` | program | Print the first 10 lines of each FILE to standard output. With more than one FILE, precede each with a header giving the file name. With no FILE, or when FILE is -, read standard input. | | |
| `helpztags` | program | generate the help tags file for directory | | |
| `hexdump` | program | display file contents in hexadecimal, decimal, octal, or ascii | | |
| `hostid` | program | Print the numeric identifier (in hexadecimal) for the current host | | |
| `hostname` | program | show or set the system's host name | | |
| `hostnamectl` | program | Control the system hostname | | |
| `hwe-support-status` | program |  | | |
| `i386` | program | change reported architecture in new program environment and/or set personality flags | | |
| `ico` | program | animate an icosahedron or other polyhedron | | |
| `iconv` | program | convert text from one character encoding to another | | |
| `iconvconfig` | program | create iconv module configuration cache | | |
| `id` | program | Print user and group information for each specified USER, or (when USER omitted) for the current user. | | |
| `ifconfig` | program | configure a network interface | | |
| `ifnames` | program | Extract CPP conditionals from a set of files | | |
| `incus` | program | Command line client for Incus | | |
| `info` | program | read Info documents | | |
| `infobrowser` | program | read Info documents | | |
| `infocmp` | program | compare or print out terminfo descriptions | | |
| `infotocap` | program | convert a terminfo description into a termcap description | | |
| `init` | program | systemd system and service manager | | |
| `init.lxc` | program |  | | |
| `init.lxc.static` | program |  | | |
| `insmod` | program | Simple program to insert a module into the Linux Kernel | | |
| `install` | program | Copy SOURCE to DEST or multiple SOURCE(s) to the existing DIRECTORY, while setting permission modes and owner/group | | |
| `install-info` | program | update info/dir entries | | |
| `install-sgmlcatalog` | program | maintain transitional SGML catalog | | |
| `installkernel` | program | install a new kernel image | | |
| `instmodsh` | program | A shell to examine installed modules | | |
| `invoke-rc.d` | program | executes System-V style init script actions | | |
| `ionice` | program | set or get process I/O scheduling class and priority | | |
| `ip` | program | show / manipulate routing, network devices, interfaces and tunnels | | |
| `ipcmk` | program | make various IPC resources | | |
| `ipcrm` | program | remove certain IPC resources | | |
| `ipcs` | program | show information on IPC facilities | | |
| `ipmaddr` | program | adds, changes, deletes, and displays multicast addresses | | |
| `iptunnel` | program | Create and manage IP tunnels | | |
| `irb` | program | Interactive Ruby Shell | | |
| `irb3.3` | program | Interactive Ruby Shell | | |
| `ischroot` | program | detect if running in a chroot | | |
| `join` | program | For each pair of input lines with identical join fields, write a line to standard output. The default join field is the first, delimited by blanks. | | |
| `journalctl` | program | Print log entries from the systemd journal | | |
| `jq` | program | Command-line JSON processor | | |
| `js` | program | server-side JavaScript runtime | | |
| `json-patch-jsondiff` | program |  | | |
| `json_pp` | program | JSON::PP command utility | | |
| `jsondiff` | program |  | | |
| `jsonpatch` | program |  | | |
| `jsonpointer` | program |  | | |
| `jsonschema` | program |  | | |
| `kbd_mode` | program | report or set the keyboard mode | | |
| `kbdinfo` | program | obtain information about the status of a console | | |
| `kbdrate` | program | reset the keyboard repeat rate and delay time | | |
| `kbxutil` | program | List, export, import Keybox data | | |
| `keep-one-running` | program | run just one instance at a time of some command and unique set of arguments (useful for cronjobs, eg) | | |
| `kernel-install` | program | Add and remove kernel and initrd images to and from the boot partition | | |
| `kill` | program | send a signal to a process | | |
| `killall` | program | kill processes by name | | |
| `killall5` | program | send a signal to all processes | | |
| `kmod` | program | Program to manage Linux Kernel modules | | |
| `kvm` | program | QEMU User Documentation | | |
| `kvm-ok` | program | determine if this system is capable of running hardware accelerated KVM virtual machines (ie, possesses Virtualization Technology) | | |
| `kvm-spice` | program | compatibility names for qemu-system-x86_64 | | |
| `landscape-broker` | program |  | | |
| `landscape-client` | program | Landscape system client | | |
| `landscape-config` | program | configure the Landscape management client | | |
| `landscape-manager` | program |  | | |
| `landscape-monitor` | program |  | | |
| `landscape-package-changer` | program |  | | |
| `landscape-package-reporter` | program |  | | |
| `landscape-release-upgrader` | program |  | | |
| `landscape-sysinfo` | program | Display a summary of the current system status | | |
| `ld` | program | The GNU linker | | |
| `ld.bfd` | program | The GNU linker | | |
| `ld.so` | program | dynamic linker/loader | | |
| `ldconfig` | program | configure dynamic linker run-time bindings | | |
| `ldd` | program | print shared object dependencies | | |
| `less` | program | display the contents of a file in a terminal | | |
| `lessecho` | program | expand metacharacters | | |
| `lessfile` | program | "input preprocessor" for less. | | |
| `lesskey` | program | customize key bindings for less | | |
| `lesspipe` | program | "input preprocessor" for less. | | |
| `lexgrog` | program | parse header information in man pages | | |
| `libnetcfg` | program | configure libnet | | |
| `link` | program | Call the link function to create a link named FILE2 to an existing FILE1. | | |
| `linux32` | program | change reported architecture in new program environment and/or set personality flags | | |
| `linux64` | program | change reported architecture in new program environment and/or set personality flags | | |
| `ln` | program | Make links between files. | | |
| `lnstat` | program | unified linux network statistics | | |
| `loadkeys` | program | load keyboard translation tables | | |
| `loadunimap` | program | load the kernel unicode-to-font mapping table | | |
| `locale` | program | get locale-specific information | | |
| `locale-check` | program |  | | |
| `locale-gen` | program | generate localisation files from templates | | |
| `localectl` | program | Control the system locale and keyboard layout settings | | |
| `localedef` | program | compile locale definition files | | |
| `logger` | program | enter messages into the system log | | |
| `login` | program | begin session on the system | | |
| `loginctl` | program | Control the systemd login manager | | |
| `logname` | program | Print user's login name | | |
| `logrotate` | program | rotates, compresses, and mails system logs | | |
| `logsave` | program | save the output of a command in a logfile | | |
| `lolcat` | program | rainbow coloring effect for text console display | | |
| `look` | program | display lines beginning with a given string | | |
| `losetup` | program | set up and control loop devices | | |
| `ls` | program | List directory contents. Ignore files and directories starting with a '.' by default | | |
| `lsattr` | program | list ext2/ext3/ext4 file attributes | | |
| `lsb_release` | program | print distribution-specific information (minimal implementation). | | |
| `lsblk` | program | list block devices | | |
| `lscpu` | program | display information about the CPU architecture | | |
| `lshw` | program | list hardware | | |
| `lsipc` | program | show information on IPC facilities currently employed in the system | | |
| `lslocks` | program | list local system locks | | |
| `lsmod` | program | Show the status of modules in the Linux Kernel | | |
| `lsns` | program | list namespaces | | |
| `lsof` | program | list open files | | |
| `lspgpot` | program | extracts the ownertrust values from PGP keyrings and list them in GnuPG ownertrust format. | | |
| `lto-dump` | program |  | | |
| `lto-dump-15` | program | Tool for dumping LTO object files | | |
| `lxcfs` | program | Set up cgroup fs for containers | | |
| `lynx` | program | a general purpose distributed information browser for the World Wide Web | | |
| `lzcat` | program | Compress or decompress .xz and .lzma files | | |
| `lzcmp` | program | compare compressed files | | |
| `lzdiff` | program | compare compressed files | | |
| `lzegrep` | program | search possibly-compressed files for patterns | | |
| `lzfgrep` | program | search possibly-compressed files for patterns | | |
| `lzgrep` | program | search possibly-compressed files for patterns | | |
| `lzless` | program | view xz or lzma compressed (text) files | | |
| `lzma` | program | Compress or decompress .xz and .lzma files | | |
| `lzmainfo` | program | show information stored in the .lzma file header | | |
| `lzmore` | program | view xz or lzma compressed (text) files | | |
| `m4` | program | macro processor | | |
| `mailmail3` | program |  | | |
| `make` | program | GNU Make utility to maintain groups of programs | | |
| `make-first-existing-target` | program | runs make on one of several targets | | |
| `man` | program | an interface to the system reference manuals | | |
| `man-recode` | program | convert manual pages to another encoding | | |
| `mandb` | program | create or update the manual page index caches | | |
| `manifest` | program | import or export a package list | | |
| `manpath` | program | determine search path for manual pages | | |
| `mapscrn` | program | load screen output mapping table | | |
| `markdown-it` | program |  | | |
| `mawk` | program | pattern scanning and text processing language | | |
| `mcookie` | program | generate magic cookies for xauth | | |
| `md5sum` | program |  | | |
| `mesa-overlay-control.py` | program |  | | |
| `mesa-screenshot-control.py` | program |  | | |
| `migrate-pubring-from-classic-gpg` | program | Migrate a public keyring from "classic" to "modern" GnuPG | | |
| `mii-tool` | program | view, manipulate media-independent interface status | | |
| `mk_modmap` | program | translate a Linux keytable file into an xmodmap file | | |
| `mkdir` | program | Create the given DIRECTORY(ies) if they do not exist | | |
| `mke2fs` | program | create an ext2/ext3/ext4 file system | | |
| `mkfifo` | program | Create a FIFO with the given name. | | |
| `mkfs` | program | build a Linux filesystem | | |
| `mkfs.ext2` | program | create an ext2/ext3/ext4 file system | | |
| `mkfs.ext3` | program | create an ext2/ext3/ext4 file system | | |
| `mkfs.ext4` | program | create an ext2/ext3/ext4 file system | | |
| `mkhomedir_helper` | program | Helper binary that creates home directories | | |
| `mklost+found` | program | create a lost+found directory on a mounted ext2/ext3/ext4 file system | | |
| `mknod` | program | Create the special file NAME of the given TYPE. | | |
| `mksquashfs` | program | tool to create and append to squashfs filesystems | | |
| `mkswap` | program | set up a Linux swap area | | |
| `mktemp` | program | Create a temporary file or directory. | | |
| `modinfo` | program | Show information about a Linux Kernel module | | |
| `modprobe` | program | Add and remove modules from the Linux Kernel | | |
| `more` | program | display the contents of a file in a terminal | | |
| `mount` | program | mount a filesystem | | |
| `mount.drvfs` | program |  | | |
| `mount.fuse` | program | configuration and mount options for FUSE file systems | | |
| `mount.fuse3` | program | configuration and mount options for FUSE file systems | | |
| `mountpoint` | program | see if a directory or file is a mountpoint | | |
| `mv` | program | move (rename) files | | |
| `mymeta-cpanfile` | program | Dump cpanfile out of (MY)META files | | |
| `namei` | program | follow a pathname until a terminal point is found | | |
| `nameif` | program | name network interfaces based on MAC addresses | | |
| `nano` | program | Nano's ANOther text editor, inspired by Pico | | |
| `nawk` | program | pattern scanning and processing language | | |
| `nc` | program | arbitrary TCP and UDP connections and listens | | |
| `nc.openbsd` | program | arbitrary TCP and UDP connections and listens | | |
| `ncurses6-config` | program | configuration helper for ncurses libraries | | |
| `ncursesw6-config` | program | configuration helper for ncurses libraries | | |
| `neo` | program | simulate the digital rain from "The Matrix" | | |
| `neqn` | program | format equations for character-cell terminal output | | |
| `netcat` | program | arbitrary TCP and UDP connections and listens | | |
| `netplan` | program | Netplan runtime CLI | | |
| `netshaper` | program | show / manipulate network device hardware shaping configuration | | |
| `netstat` | program | Print network connections, routing tables, interface statistics, masquerade connections, and multicast memberships | | |
| `networkctl` | program | Query or modify the status of network links | | |
| `networkd-dispatcher` | program | Dispatcher service for systemd-networkd connection status changes | | |
| `newgidmap` | program | set the gid mapping of a user namespace | | |
| `newuidmap` | program | set the uid mapping of a user namespace | | |
| `newusers` | program | update and create new users in batch | | |
| `nft` | program | Administration tool of the nftables framework for packet filtering and classification | | |
| `ngettext` | program | translate message and choose plural form | | |
| `nice` | program | Run COMMAND with an adjusted niceness, which affects process scheduling. With no COMMAND, print the current niceness. Niceness values range from-20 (most favorable to the process) to 19 (least favorable to the process). | | |
| `nisdomainname` | program | show or set the system's NIS/YP domain name | | |
| `nl` | program | Number lines of files | | |
| `nm` | program | list symbols from object files | | |
| `nmap` | program | Network exploration tool and security / port scanner | | |
| `node` | program | server-side JavaScript runtime | | |
| `nodejs` | program | server-side JavaScript runtime | | |
| `nohup` | program | Run COMMAND ignoring hangup signals. | | |
| `nologin` | program | politely refuse a login | | |
| `nping` | program | Network packet generation tool / ping utility | | |
| `nproc` | program | Print the number of cores available to the current process. If the OMP_NUM_THREADS or OMP_THREAD_LIMIT environment variables are set, then they will determine the minimum and maximum returned value respectively. | | |
| `nroff` | program | format documents with groff for TTY (terminal) devices | | |
| `nsenter` | program | run program in different namespaces | | |
| `nstat` | program | network statistics tools. | | |
| `numfmt` | program | Convert numbers from/to human-readable strings | | |
| `nvim` | program | edit text | | |
| `objcopy` | program | copy and translate object files | | |
| `objdump` | program | display information from object files | | |
| `oclock` | program | round X clock | | |
| `od` | program | Dump files in octal and other formats | | |
| `oem-getlogs` | program |  | | |
| `open` | program | execute programs via entries in the mailcap file | | |
| `openssl` | program | OpenSSL command line program | | |
| `openvt` | program | start a program on a new virtual terminal (VT). | | |
| `pager` | program | display the contents of a file in a terminal | | |
| `pam-auth-update` | program | manage PAM configuration using packaged profiles | | |
| `pam_extrausers_chkpwd` | program |  | | |
| `pam_extrausers_update` | program |  | | |
| `pam_getenv` | program | get environment variables from /etc/environment | | |
| `pam_namespace_helper` | program | Helper binary that creates home directories | | |
| `pam_timestamp_check` | program | Check to see if the default timestamp is valid | | |
| `pandoc` | program | general markup converter | | |
| `partx` | program | tell the kernel about the presence and numbering of on-disk partitions | | |
| `passwd` | program | change user password | | |
| `paste` | program | Write lines consisting of the sequentially corresponding lines from each FILE, separated by TABs, to standard output. | | |
| `pastebinit` | program | command-line pastebin client | | |
| `patch` | program | apply a diff file to an original | | |
| `pathchk` | program | Check whether file names are valid or portable | | |
| `pbget` | program | compress and encode arbitrary files to pastebin.com | | |
| `pbput` | program | compress and encode arbitrary files to pastebin.com | | |
| `pbputs` | program | compress and encode arbitrary files to pastebin.com | | |
| `pdb3` | program | the Python debugger | | |
| `pdb3.14` | program | the Python debugger | | |
| `peekfd` | program | peek at file descriptors of running processes | | |
| `perl` | program | The Perl 5 language interpreter | | |
| `perl5.40-x86_64-linux-gnu` | program | The Perl 5 language interpreter | | |
| `perl5.40.1` | program | The Perl 5 language interpreter | | |
| `perlbug` | program | how to submit bug reports on Perl | | |
| `perldoc` | program |  | | |
| `perlivp` | program | Perl Installation Verification Procedure | | |
| `perlthanks` | program | how to submit bug reports on Perl | | |
| `pgrep` | program | look up, signal, or wait for processes based on name and other attributes | | |
| `pic` | program | compile pictures for troff or TeX | | |
| `pico` | program | Nano's ANOther text editor, inspired by Pico | | |
| `piconv` | program | - iconv(1), reinvented in perl | | |
| `pidof` | program | find the process ID of a running program | | |
| `pidwait` | program | look up, signal, or wait for processes based on name and other attributes | | |
| `pinentry` | program | PIN or pass-phrase entry dialog for GnuPG | | |
| `pinentry-curses` | program | PIN or pass-phrase entry dialog for GnuPG | | |
| `ping` | program | send ICMP ECHO_REQUEST to network hosts | | |
| `ping4` | program | send ICMP ECHO_REQUEST to network hosts | | |
| `ping6` | program | send ICMP ECHO_REQUEST to network hosts | | |
| `pinky` | program | Displays brief user information on Unix-based systems | | |
| `pkaction` | program | Get details about a registered action | | |
| `pkcheck` | program | Check whether a process is authorized | | |
| `pkgcli` | program | command-line client for PackageKit | | |
| `pkill` | program | look up, signal, or wait for processes based on name and other attributes | | |
| `pkttyagent` | program | Textual authentication helper | | |
| `pl2pm` | program | Rough tool to translate Perl4 .pl files to Perl5 .pm modules. | | |
| `pldd` | program | display dynamic shared objects linked into a process | | |
| `plipconfig` | program | fine tune PLIP device parameters | | |
| `pmap` | program | report memory map of a process | | |
| `pod2html` | program | convert .pod files to .html files | | |
| `pod2man` | program | Convert POD data to formatted *roff input | | |
| `pod2markdown` | program | Convert POD text to Markdown | | |
| `pod2readme` | program | Intelligently generate a README file from POD | | |
| `pod2text` | program | Convert POD data to formatted ASCII text | | |
| `pod2usage` | program | print usage messages from embedded pod docs in files | | |
| `podchecker` | program | check the syntax of POD format documentation files | | |
| `poweroff` | program | Power off, reboot, or halt the machine | | |
| `pr` | program | paginate or columnate FILE(s) for printing | | |
| `preconv` | program | prepare files for typesetting with groff | | |
| `print` | program | execute programs via entries in the mailcap file | | |
| `printenv` | program | Display the values of the specified environment VARIABLE(s), or (with no VARIABLE) display name and value pairs for them all. | | |
| `printf` | program | Print output based off of the format string and proceeding arguments. | | |
| `prlimit` | program | get and set process resource limits | | |
| `pro` | program | Manage Ubuntu Pro services from Canonical | | |
| `prove` | program | Run tests through a TAP harness. | | |
| `prtstat` | program | print statistics of a process | | |
| `ps` | program | report a snapshot of the current processes. | | |
| `psfaddtable` | program | add a Unicode character table to a console font | | |
| `psfgettable` | program | extract the embedded Unicode character table from a console font | | |
| `psfstriptable` | program | remove the embedded Unicode character table from a console font | | |
| `psfxtable` | program | handle Unicode character tables for console fonts | | |
| `pslog` | program | report current logs path of a process | | |
| `pstree` | program | display a tree of processes | | |
| `pstree.x11` | program | display a tree of processes | | |
| `ptar` | program | a tar-like program written in perl | | |
| `ptardiff` | program | program that diffs an extracted archive against an unextracted one | | |
| `ptargrep` | program | Apply pattern matching to the contents of files in a tar archive | | |
| `ptx` | program | Produce a permuted index of file contents Output a permuted index, including context, of the words in the input files. Mandatory arguments to long options are mandatory for short options too. With no FILE, or when FILE is -, read standard input. Default is '-F /'. | | |
| `purge-old-kernels` | program | remove old kernel and header packages from the system | | |
| `pwck` | program | verify the integrity of password files | | |
| `pwconv` | program | convert to and from shadow passwords and groups | | |
| `pwd` | program | Display the full filename of the current working directory. | | |
| `pwdx` | program | report current working directory of a process | | |
| `pwhistory_helper` | program | Helper binary that transfers password hashes from passwd or shadow to opasswd | | |
| `pwunconv` | program | convert to and from shadow passwords and groups | | |
| `py3clean` | program | removes .pyc and .pyo files | | |
| `py3compile` | program | byte compile Python 3 source files | | |
| `py3versions` | program | print python3 version information | | |
| `pybabel` | program |  | | |
| `pybabel-python3` | program |  | | |
| `pydoc3` | program | the Python documentation tool | | |
| `pydoc3.14` | program | the Python documentation tool | | |
| `pygettext3` | program | Python equivalent of xgettext(1) | | |
| `pygettext3.14` | program | Python equivalent of xgettext(1) | | |
| `pygmentize` | program | highlights the input file | | |
| `pyhtmlizer3` | program |  | | |
| `pynvim-python` | program |  | | |
| `pyserial-miniterm` | program |  | | |
| `pyserial-ports` | program |  | | |
| `python-argcomplete-check-easy-install-script` | program | python-argcomplete-check-easy-install-script - argcomplete utility script | | |
| `python3` | program | an interpreted, interactive, object-oriented programming language | | |
| `python3.14` | program | an interpreted, interactive, object-oriented programming language | | |
| `qemu-img` | program | QEMU disk image utility | | |
| `qemu-io` | program | QEMU Disk exerciser | | |
| `qemu-nbd` | program | QEMU Disk Network Block Device Server | | |
| `qemu-pr-helper` | program | QEMU persistent reservation helper | | |
| `qemu-storage-daemon` | program | QEMU storage daemon | | |
| `qemu-system-amd64` | program | QEMU User Documentation | | |
| `qemu-system-i386` | program | QEMU User Documentation | | |
| `qemu-system-x86_64` | program | QEMU User Documentation | | |
| `qemu-system-x86_64-microvm` | program | QEMU User Documentation | | |
| `qemu-system-x86_64-spice` | program | compatibility names for qemu-system-x86_64 | | |
| `qemu-vmsr-helper` | program |  | | |
| `qt-faststart` | program | utility for Quicktime files | | |
| `racc3.3` | program |  | | |
| `rake` | program | make-like build utility for Ruby | | |
| `rake3.3` | program |  | | |
| `ranlib` | program | generate an index to an archive | | |
| `rarp` | program | manipulate the system RARP table | | |
| `rbash` | program | restricted bash, see bash(1) | | |
| `rbs3.3` | program |  | | |
| `rdbg` | program |  | | |
| `rdbg3.3` | program |  | | |
| `rdma` | program | RDMA tool | | |
| `rdmsr` | program | tool for reading CPU machine specific registers (MSR) | | |
| `rdoc` | program | Generate documentation from Ruby script files | | |
| `rdoc3.3` | program | Generate documentation from Ruby script files | | |
| `rdsquashfs` | program | tool to examine or uncompress SquashFS filesystems | | |
| `readelf` | program | display information about ELF files | | |
| `readlink` | program | Print value of a symbolic link or canonical file name. | | |
| `readprofile` | program | read kernel profiling information | | |
| `realpath` | program | Print the resolved path | | |
| `reboot` | program | Power off, reboot, or halt the machine | | |
| `red` | program | line-oriented text editor | | |
| `register-python-argcomplete` | program | register-python-argcomplete - argcomplete utility script | | |
| `remove-shell` | program | remove shells from the list of valid login shells | | |
| `rendercheck` | program | simple tests of the X Render extension. | | |
| `renice` | program | alter priority of running processes | | |
| `reset` | program | initialize or reset terminal state | | |
| `resize2fs` | program | ext2/ext3/ext4 file system resizer | | |
| `resizecons` | program | change kernel idea of the console size | | |
| `resolvconf` | program | Resolve domain names, IPV4 and IPv6 addresses, DNS resource records, and services; introspect and reconfigure the DNS resolver | | |
| `resolvectl` | program | Resolve domain names, IPV4 and IPv6 addresses, DNS resource records, and services; introspect and reconfigure the DNS resolver | | |
| `rev` | program | reverse lines characterwise | | |
| `rgrep` | program | print lines that match patterns | | |
| `ri` | program | Ruby API reference front end | | |
| `ri3.3` | program | Ruby API reference front end | | |
| `rm` | program | remove files or directories | | |
| `rmdir` | program | Remove the DIRECTORY(ies), if they are empty. | | |
| `rmmod` | program | Simple program to remove a module from the Linux Kernel | | |
| `rmt` | program | remote magnetic tape server | | |
| `rmt-tar` | program | remote magnetic tape server | | |
| `rnano` | program | a restricted nano | | |
| `route` | program | show / manipulate the IP routing table | | |
| `routel` | program | list routes with pretty output format | | |
| `rpcgen` | program | an RPC protocol compiler | | |
| `rrsync` | program | a script to setup restricted rsync users via ssh logins | | |
| `rsync` | program | a fast, versatile, local/remote file-copying tool | | |
| `rsync-ssl` | program | a helper script for connecting to an ssl rsync daemon | | |
| `rsyslogd` | program | reliable and extended syslogd | | |
| `rtacct` | program | network statistics tools. | | |
| `rtcwake` | program | enter a system sleep state until specified wakeup time | | |
| `rtmon` | program | listens to and monitors RTnetlink | | |
| `rtstat` | program | unified linux network statistics | | |
| `ruby` | program | Interpreted object-oriented scripting language | | |
| `ruby3.3` | program | Interpreted object-oriented scripting language | | |
| `ruff` | program |  | | |
| `rumdl` | program |  | | |
| `run-mailcap` | program | execute programs via entries in the mailcap file | | |
| `run-one` | program | run just one instance at a time of some command and unique set of arguments (useful for cronjobs, eg) | | |
| `run-one-constantly` | program | run just one instance at a time of some command and unique set of arguments (useful for cronjobs, eg) | | |
| `run-one-until-failure` | program | run just one instance at a time of some command and unique set of arguments (useful for cronjobs, eg) | | |
| `run-one-until-success` | program | run just one instance at a time of some command and unique set of arguments (useful for cronjobs, eg) | | |
| `run-parts` | program | run scripts or programs in a directory | | |
| `run-this-one` | program | run just one instance at a time of some command and unique set of arguments (useful for cronjobs, eg) | | |
| `run0` | program | Elevate privileges | | |
| `runcon` | program | Run command with specified security context under SELinux enabled systems. | | |
| `runuser` | program | run a command with substitute user and group ID | | |
| `rview` | program | Vi IMproved, a programmer's text editor | | |
| `rvim` | program | Vi IMproved, a programmer's text editor | | |
| `rzsh` | program | the Z shell | | |
| `savelog` | program | save a log file | | |
| `scalar` | program | A tool for managing large Git repositories | | |
| `scp` | program | OpenSSH secure file copy | | |
| `screen` | program | screen manager with VT100/ANSI terminal emulation | | |
| `screendump` | program | dump the contents of a virtual console to stdout | | |
| `script` | program | make typescript of terminal session | | |
| `scriptlive` | program | re-run session typescripts, using timing information | | |
| `scriptreplay` | program | play back typescripts, using timing information | | |
| `sdiff` | program | side-by-side merge of file differences | | |
| `sed` | program | stream editor for filtering and transforming text | | |
| `see` | program | execute programs via entries in the mailcap file | | |
| `select-editor` | program | select your default sensible-editor from all installed editors | | |
| `semver` | program | The semantic versioner for npm | | |
| `sensible-browser` | program | sensible web browsing | | |
| `sensible-editor` | program | launch sensibly chosen text editor | | |
| `sensible-pager` | program | sensible paging | | |
| `sensible-terminal` | program | sensible terminal emulator | | |
| `seq` | program | Display numbers from FIRST to LAST, in steps of INCREMENT. | | |
| `service` | program | run a System V init script | | |
| `setarch` | program | change reported architecture in new program environment and/or set personality flags | | |
| `setcap` | program | set file capabilities | | |
| `setfattr` | program | set extended attributes of filesystem objects | | |
| `setfont` | program | load EGA/VGA console screen font | | |
| `setkeycodes` | program | load kernel scancode-to-keycode mapping table entries | | |
| `setleds` | program | set the keyboard leds | | |
| `setlogcons` | program | Send kernel messages to console N | | |
| `setmetamode` | program | define the keyboard meta key handling | | |
| `setpriv` | program | run a program with different Linux privilege settings | | |
| `setsid` | program | run a program in a new session | | |
| `setterm` | program | set terminal attributes | | |
| `setupcon` | program | sets up the font and the keyboard on the console | | |
| `setvesablank` | program | Turn VESA screen blanking on or off | | |
| `setvtrgb` | program | customize the console color map | | |
| `sfdisk` | program | display or manipulate a disk partition table | | |
| `sftp` | program | OpenSSH secure file transfer | | |
| `sgdisk` | program | Command-line GUID partition table (GPT) manipulator for Linux and Unix | | |
| `sh` | program | command interpreter (shell) | | |
| `sha1sum` | program |  | | |
| `sha224sum` | program |  | | |
| `sha256sum` | program |  | | |
| `sha3-224sum` | program |  | | |
| `sha3-256sum` | program |  | | |
| `sha3-384sum` | program |  | | |
| `sha3-512sum` | program |  | | |
| `sha384sum` | program |  | | |
| `sha3sum` | program |  | | |
| `sha512sum` | program |  | | |
| `shadowconfig` | program | turn shadow passwords on | | |
| `shake128sum` | program |  | | |
| `shake256sum` | program |  | | |
| `shasum` | program | Print or Check SHA Checksums | | |
| `shell-quote` | program | quote arguments for safe use, unmodified in a shell command | | |
| `shellcheck` | program | Shell script analysis tool | | |
| `shfmt` | program | Format shell programs | | |
| `showconsolefont` | program | Show the current EGA/VGA console screen font | | |
| `showfigfonts` | program | prints a list of available figlet fonts | | |
| `showkey` | program | examine the codes sent by the keyboard | | |
| `shred` | program | Overwrite the specified FILE(s) repeatedly, in order to make it harder for even very expensive hardware probing to recover the data. | | |
| `shuf` | program | Shuffle the input by outputting a random permutation of input lines. Each output permutation is equally likely. With no FILE, or when FILE is -, read standard input. | | |
| `shutdown` | program | Halt, power off or reboot the machine | | |
| `size` | program | list section sizes and total size of binary files | | |
| `skill` | program | send a signal or report process status | | |
| `slabtop` | program | display kernel slab cache information in real time | | |
| `slattach` | program | attach a network interface to a serial line | | |
| `sleep` | program | Pause for NUMBER seconds. | | |
| `snap` | program | Tool to interact with snaps | | |
| `snapctl` | program |  | | |
| `snapfuse` | program |  | | |
| `snice` | program | send a signal or report process status | | |
| `soelim` | program | recursively interpolate source requests in roff or other text files | | |
| `sort` | program | Display sorted concatenation of all FILE(s). With no FILE, or when FILE is -, read standard input. | | |
| `splain` | program | produce verbose warning diagnostics | | |
| `split` | program | Create output files containing consecutive or interleaved sections of input | | |
| `splitfont` | program | extract characters from an ISO-type font. | | |
| `sqfs2tar` | program | turn a SquashFS image into a tar archive | | |
| `sqfscat` | program | tool to cat files from a squashfs filesystem to stdout | | |
| `sqfsdiff` | program | compare two squashfs images by contents and metadata | | |
| `sqfstar` | program | tool to create a squashfs filesystem from a tar archive | | |
| `ss` | program | another utility to investigate sockets | | |
| `ssh` | program | OpenSSH remote login client | | |
| `ssh-add` | program | adds private key identities to the OpenSSH authentication agent | | |
| `ssh-agent` | program | OpenSSH authentication agent | | |
| `ssh-argv0` | program | replaces the old ssh command-name as hostname handling | | |
| `ssh-copy-id` | program | use locally available keys to authorise logins on a remote machine | | |
| `ssh-keygen` | program | OpenSSH authentication key utility | | |
| `ssh-keyscan` | program | gather SSH public keys from servers | | |
| `sshpass` | program | noninteractive ssh password provider | | |
| `start-stop-daemon` | program | start and stop system daemon programs | | |
| `stat` | program | Display file or file system status. | | |
| `stdbuf` | program | Run COMMAND, with modified buffering operations for its standard streams. | | |
| `strace` | program | trace system calls and signals | | |
| `strace-log-merge` | program | merge strace -ff -tt output | | |
| `streamzip` | program | create a zip file from stdin | | |
| `strings` | program | print the sequences of printable characters in files | | |
| `strip` | program | discard symbols and other data from object files | | |
| `stty` | program | Print or change terminal characteristics. | | |
| `su` | program | run a command with substitute user and group ID | | |
| `su-rs` | program | run a shell or command as another user | | |
| `sudo` | program | execute a command as another user | | |
| `sudo-rs` | program | execute a command as another user | | |
| `sudo.ws` | program | execute a command as another user | | |
| `sudo_logsrvd` | program | sudo event and I/O log server | | |
| `sudo_sendlog.ws` | program | send sudo I/O log to log server | | |
| `sudoedit` | program | execute a command as another user | | |
| `sudoedit-rs` | program | execute a command as another user | | |
| `sudoreplay.ws` | program | replay sudo session logs | | |
| `sulogin` | program | single-user login | | |
| `sum` | program | Checksum and count the blocks in a file. | | |
| `swaplabel` | program | print or change the label or UUID of a swap area | | |
| `swapoff` | program | enable/disable devices and files for paging and swapping | | |
| `swapon` | program | enable/disable devices and files for paging and swapping | | |
| `swtpm` | program | TPM Emulator for TPM 1.2 and 2.0 | | |
| `sync` | program | Synchronize cached writes to persistent storage | | |
| `syntax_suggest3.3` | program |  | | |
| `sysctl` | program | configure kernel parameters at runtime | | |
| `systemctl` | program | Control the systemd system and service manager | | |
| `systemd-ac-power` | program | Report whether we are connected to an external power source | | |
| `systemd-analyze` | program | Analyze and debug system manager | | |
| `systemd-ask-password` | program | Query the user for a system password | | |
| `systemd-cat` | program | Connect a pipeline or program's output with the journal | | |
| `systemd-cgls` | program | Recursively show control group contents | | |
| `systemd-cgtop` | program | Show top control groups by their resource usage | | |
| `systemd-confext` | program | Activates System Extension Images | | |
| `systemd-creds` | program | Lists, shows, encrypts and decrypts service credentials | | |
| `systemd-cryptenroll` | program | Enroll PKCS#11, FIDO2, TPM2 token/devices to LUKS2 encrypted volumes | | |
| `systemd-cryptsetup` | program | Full disk decryption logic | | |
| `systemd-delta` | program | Find overridden configuration files | | |
| `systemd-detect-virt` | program | Detect execution in a virtualized environment | | |
| `systemd-escape` | program | Escape strings for usage in systemd unit names | | |
| `systemd-firstboot` | program | Initialize basic system settings on or before the first boot-up of a system | | |
| `systemd-hwdb` | program | hardware database management tool | | |
| `systemd-id128` | program | Generate and print sd-128 identifiers | | |
| `systemd-inhibit` | program | Execute a program with an inhibition lock taken | | |
| `systemd-machine-id-setup` | program | Initialize the machine ID in /etc/machine-id | | |
| `systemd-mount` | program | Establish and destroy transient mount or auto-mount points | | |
| `systemd-mute-console` | program | Temporarily mute kernel log output and service manager status output to the system console | | |
| `systemd-notify` | program | Notify service manager about start-up completion and other daemon status changes | | |
| `systemd-path` | program | List and query system and user paths | | |
| `systemd-pty-forward` | program | Run a command with a custom terminal background color or title | | |
| `systemd-run` | program | Run programs in transient scope units, service units, or path-, socket-, or timer-triggered service units | | |
| `systemd-socket-activate` | program | Test socket activation of daemons | | |
| `systemd-stdio-bridge` | program | D-Bus proxy | | |
| `systemd-sysext` | program | Activates System Extension Images | | |
| `systemd-sysusers` | program | Allocate system users and groups | | |
| `systemd-tmpfiles` | program | Create, delete, and clean up files and directories | | |
| `systemd-tty-ask-password-agent` | program | List or process pending systemd password requests | | |
| `systemd-umount` | program | Establish and destroy transient mount or auto-mount points | | |
| `systemd-vpick` | program | Resolve paths to ".v/" versioned directories | | |
| `tabs` | program | set terminal tab stops | | |
| `tac` | program | Write each file to standard output, last line first. | | |
| `tail` | program | Print the last 10 lines of each FILE to standard output. With more than one FILE, precede each with a header giving the file name. With no FILE, or when FILE is -, read standard input. Mandatory arguments to long flags are mandatory for short flags too. | | |
| `tar` | program | an archiving utility | | |
| `tar2sqfs` | program | create a SquashFS image from a tar archive | | |
| `tarcat` | program | concatenates the pieces of a GNU tar multi-volume archive | | |
| `taskset` | program | set or retrieve a process's CPU affinity | | |
| `tbl` | program | prepare tables for groff documents | | |
| `tc` | program | show / manipulate traffic control settings | | |
| `tee` | program | Copy standard input to each FILE, and also to standard output. | | |
| `tempfile` | program | create a temporary file in a safe manner | | |
| `test` | program | Check file types and compare values. | | |
| `tic` | program | compile terminal descriptions for terminfo or termcap | | |
| `tidy_changelog` | program | command-line tool for CPAN::Changes | | |
| `time` | program | run programs and summarize system resource usage | | |
| `timedatectl` | program | Control the system time and date | | |
| `timeout` | program | Start COMMAND, and kill it if still running after DURATION. | | |
| `tipc` | program | a TIPC configuration and management tool | | |
| `tkconch3` | program |  | | |
| `tload` | program | graphic representation of system load average | | |
| `tmux` | program | terminal multiplexer | | |
| `toe` | program | list table of entries of terminfo terminal types | | |
| `top` | program | display Linux processes | | |
| `touch` | program | Update the access and modification times of each FILE to the current time. | | |
| `tput` | program | initialize a terminal, exercise its capabilities, or query terminfo database | | |
| `tr` | program | Translate or delete characters | | |
| `transset` | program | Set transparency on a window | | |
| `tree` | program | list contents of directories in a tree-like format. | | |
| `trial3` | program | run unit tests | | |
| `troff` | program | GNU roff typesetter and document formatter | | |
| `true` | program | do nothing, successfully | | |
| `truncate` | program | Shrink or extend the size of each file to the specified size. | | |
| `tset` | program | initialize or reset terminal state | | |
| `tsort` | program | Topological sort the strings in FILE. Strings are defined as any sequence of tokens separated by whitespace (tab, space, or newline), ordering them based on dependencies in a directed acyclic graph (DAG). Useful for scheduling and determining execution order. If FILE is not passed in, stdin is used instead. | | |
| `tty` | program | Print the file name of the terminal connected to standard input. | | |
| `tune2fs` | program | adjust tunable file system parameters on ext2/ext3/ext4 file systems | | |
| `twist3` | program |  | | |
| `twistd3` | program | run Twisted applications (TACs, TAPs) | | |
| `typeprof3.3` | program |  | | |
| `tzselect` | program | view timezones | | |
| `ua` | program | Manage Ubuntu Pro services from Canonical | | |
| `ubuntu-advantage` | program | Manage Ubuntu Pro services from Canonical | | |
| `ubuntu-bug` | program | file a bug report using Apport, or update an existing report | | |
| `ubuntu-distro-info` | program | provides information about Ubuntu's distributions | | |
| `ubuntu-insights` | program | A transparent tool to collect and share anonymous insights about your system | | |
| `ubuntu-security-status` | program |  | | |
| `ubuntu_virt_helper` | program |  | | |
| `ucf` | program | Update Configuration File: preserve user changes in configuration files | | |
| `ucfq` | program | query ucf database | | |
| `ucfr` | program | Update Configuration File Registry: associate packages with configuration files | | |
| `uclampset` | program | manipulate the utilization clamping attributes of the system or a process | | |
| `udevadm` | program | udev management tool | | |
| `ul` | program | do underlining | | |
| `umount` | program | unmount filesystems | | |
| `uname` | program | Print certain system information. With no OPTION, same as -s. | | |
| `unattended-upgrade` | program | automatic installation of security (and other) upgrades | | |
| `unattended-upgrades` | program | automatic installation of security (and other) upgrades | | |
| `uncompress` | program | compress or expand files | | |
| `unexpand` | program | Convert blanks in each FILE to tabs, writing to standard output. With no FILE, or when FILE is -, read standard input. | | |
| `unicode_start` | program | put keyboard and console in unicode mode | | |
| `unicode_stop` | program | revert keyboard and console from unicode mode | | |
| `uniq` | program | Report or omit repeated lines. | | |
| `unix_chkpwd` | program | Helper binary that verifies the password of the current user | | |
| `unix_update` | program | Helper binary that updates the password of a given user | | |
| `unlink` | program | Unlink the file at FILE. | | |
| `unlzma` | program | Compress or decompress .xz and .lzma files | | |
| `unshare` | program | run program in new namespaces | | |
| `unsquashfs` | program | tool to uncompress, extract and list squashfs filesystems | | |
| `unxz` | program | Compress or decompress .xz and .lzma files | | |
| `unzip` | program | list, test and extract compressed files in a ZIP archive | | |
| `unzipsfx` | program | self-extracting stub for prepending to ZIP archives | | |
| `update-alternatives` | program | maintain symbolic links determining default commands | | |
| `update-ca-certificates` | program | update /etc/ssl/certs and ca-certificates.crt | | |
| `update-catalog` | program | create or update entry in SGML catalog file | | |
| `update-icon-caches` | program | Update wrapper script for the icon caches | | |
| `update-info-dir` | program | update or create index file from all installed info files in directory | | |
| `update-locale` | program | Modify global locale settings | | |
| `update-mime` | program | create or update MIME information | | |
| `update-mime-database` | program | a program to build the Shared MIME-Info database cache | | |
| `update-motd` | program | immediately update the dynamic MOTD and print it to stdout | | |
| `update-passwd` | program | safely update /etc/passwd, /etc/shadow and /etc/group | | |
| `update-rc.d` | program | install and remove System-V style init script links | | |
| `update-shells` | program | update the list of valid login shells | | |
| `update-xmlcatalog` | program | maintain XML catalog files | | |
| `update_rubygems` | program |  | | |
| `uptime` | program | Tell how long the system has been running. | | |
| `user-session-migration` | program | Migrate in-session user data. | | |
| `useradd` | program | create a new user or update default new user information | | |
| `userdel` | program | delete a user account and related files | | |
| `usermod` | program | modify a user account | | |
| `users` | program | Print the user names of users currently logged in to the current host. | | |
| `validlocale` | program | Test if a given locale is available | | |
| `varlinkctl` | program | Introspect with and invoke Varlink services | | |
| `vcs-run` | program |  | | |
| `vcstime` | program | Show time in upper right hand corner of the console screen | | |
| `vdir` | program | List directory contents. Ignore files and directories starting with a '.' by default | | |
| `vdpa` | program | vdpa management tool | | |
| `vi` | program | Vi IMproved, a programmer's text editor | | |
| `view` | program | Vi IMproved, a programmer's text editor | | |
| `vigpg` | program | open and edit an encrypted file | | |
| `vigr` | program | edit the password, group, shadow-password or shadow-group file | | |
| `vim` | program | Vi IMproved, a programmer's text editor | | |
| `vim.basic` | program |  | | |
| `vim.tiny` | program |  | | |
| `vimdiff` | program | edit between two and eight versions of a file with Vim and show differences | | |
| `vimtutor` | program | the Vim tutor | | |
| `vipw` | program | edit the password, group, shadow-password or shadow-group file | | |
| `virgl_test_server` | program | rendering server for separating OpenGL clients from host hardware | | |
| `visudo` | program | safely edit the sudoers file | | |
| `visudo-rs` | program | safely edit the sudoers file | | |
| `visudo.ws` | program | edit the sudoers file | | |
| `vmstat` | program | Report virtual memory statistics | | |
| `w` | program | Show who is logged on and what they are doing. | | |
| `wall` | program | write a message to all users | | |
| `watch` | program | execute a program periodically, showing output fullscreen | | |
| `watchgnupg` | program | Read and print logs from a socket | | |
| `wc` | program | Print newline, word, and byte counts for each FILE, and a total line if more than one FILE is specified. | | |
| `wcurl` | program | a simple wrapper around curl to easily download files. | | |
| `wget` | program | The non-interactive network downloader. | | |
| `whatis` | program | display one-line manual page descriptions | | |
| `whereis` | program | locate the binary, source, and manual page files for a command | | |
| `which` | program | locate a command | | |
| `which.debianutils` | program | locate a command | | |
| `whiptail` | program | display dialog boxes from shell scripts | | |
| `who` | program | Print information about users who are currently logged in. | | |
| `whoami` | program | Print the current username. | | |
| `wifi-status` | program | monitor the wireless interface | | |
| `wipefs` | program | wipe a signature from a device | | |
| `wrmsr` | program | tool for writing CPU machine specific registers (MSR) | | |
| `wslinfo` | program |  | | |
| `wslpath` | program |  | | |
| `www-browser` | program | a general purpose distributed information browser for the World Wide Web | | |
| `x-terminal-emulator` | program |  | | |
| `x11perf` | program | X11 server performance test program | | |
| `x11perfcomp` | program | X11 server performance comparison program | | |
| `x86_64` | program | change reported architecture in new program environment and/or set personality flags | | |
| `x86_64-linux-gnu-addr2line` | program | convert addresses or symbol+offset into file names and line numbers | | |
| `x86_64-linux-gnu-ar` | program | create, modify, and extract from archives | | |
| `x86_64-linux-gnu-as` | program | the portable GNU assembler. | | |
| `x86_64-linux-gnu-c++filt` | program | demangle C++ and Java symbols | | |
| `x86_64-linux-gnu-cpp` | program | The C Preprocessor | | |
| `x86_64-linux-gnu-cpp-15` | program | The C Preprocessor | | |
| `x86_64-linux-gnu-elfedit` | program | update ELF header and program property of ELF files | | |
| `x86_64-linux-gnu-g++` | program | GNU project C and C++ compiler | | |
| `x86_64-linux-gnu-g++-15` | program | GNU project C and C++ compiler | | |
| `x86_64-linux-gnu-gcc` | program | GNU project C and C++ compiler | | |
| `x86_64-linux-gnu-gcc-15` | program | GNU project C and C++ compiler | | |
| `x86_64-linux-gnu-gcc-ar` | program | a wrapper around ar adding the --plugin option | | |
| `x86_64-linux-gnu-gcc-ar-15` | program | a wrapper around ar adding the --plugin option | | |
| `x86_64-linux-gnu-gcc-nm` | program | a wrapper around nm adding the --plugin option | | |
| `x86_64-linux-gnu-gcc-nm-15` | program | a wrapper around nm adding the --plugin option | | |
| `x86_64-linux-gnu-gcc-ranlib` | program | a wrapper around ranlib adding the --plugin option | | |
| `x86_64-linux-gnu-gcc-ranlib-15` | program | a wrapper around ranlib adding the --plugin option | | |
| `x86_64-linux-gnu-gcov` | program | coverage testing tool | | |
| `x86_64-linux-gnu-gcov-15` | program | coverage testing tool | | |
| `x86_64-linux-gnu-gcov-dump` | program | offline gcda and gcno profile dump tool | | |
| `x86_64-linux-gnu-gcov-dump-15` | program | offline gcda and gcno profile dump tool | | |
| `x86_64-linux-gnu-gcov-tool` | program | offline gcda profile processing tool | | |
| `x86_64-linux-gnu-gcov-tool-15` | program | offline gcda profile processing tool | | |
| `x86_64-linux-gnu-gprof` | program | display call graph profile data | | |
| `x86_64-linux-gnu-ld` | program | The GNU linker | | |
| `x86_64-linux-gnu-ld.bfd` | program | The GNU linker | | |
| `x86_64-linux-gnu-lto-dump` | program | Tool for dumping LTO object files | | |
| `x86_64-linux-gnu-lto-dump-15` | program | Tool for dumping LTO object files | | |
| `x86_64-linux-gnu-nm` | program | list symbols from object files | | |
| `x86_64-linux-gnu-objcopy` | program | copy and translate object files | | |
| `x86_64-linux-gnu-objdump` | program | display information from object files | | |
| `x86_64-linux-gnu-ranlib` | program | generate an index to an archive | | |
| `x86_64-linux-gnu-readelf` | program | display information about ELF files | | |
| `x86_64-linux-gnu-size` | program | list section sizes and total size of binary files | | |
| `x86_64-linux-gnu-strings` | program | print the sequences of printable characters in files | | |
| `x86_64-linux-gnu-strip` | program | discard symbols and other data from object files | | |
| `xargs` | program | build and execute command lines from standard input | | |
| `xauth` | program | X authority file utility | | |
| `xbiff` | program | mailbox flag for X | | |
| `xcalc` | program | scientific calculator for X | | |
| `xclip` | program | command line interface to X selections (clipboard) | | |
| `xclip-copyfile` | program | copy and move files via the X clipboard | | |
| `xclip-cutfile` | program | copy and move files via the X clipboard | | |
| `xclip-pastefile` | program | copy and move files via the X clipboard | | |
| `xclipboard` | program | X clipboard client | | |
| `xclock` | program | analog / digital clock for X | | |
| `xconsole` | program | monitor system console messages with X | | |
| `xcursorgen` | program | create an X cursor file from a collection of PNG images | | |
| `xcutsel` | program | interchange between cut buffer and selection | | |
| `xdg-user-dir` | program | Find an XDG user dir | | |
| `xdg-user-dirs-update` | program | Update XDG user dir configuration | | |
| `xditview` | program | display ditroff output | | |
| `xedit` | program | simple text editor for X | | |
| `xeyes` | program | a follow the mouse X demo | | |
| `xgc` | program | X graphics demo | | |
| `xload` | program | system load average display for X | | |
| `xlogo` | program | X Window System logo | | |
| `xmag` | program | magnify parts of the screen | | |
| `xman` | program | Manual page display program for the X Window System | | |
| `xmore` | program | plain text display program for the X Window System | | |
| `xsubpp` | program | compiler to convert Perl XS code into C code | | |
| `xwd` | program | dump an image of an X window | | |
| `xwud` | program | image displayer for X | | |
| `xxd` | program | make a hex dump or do the reverse. | | |
| `xz` | program | Compress or decompress .xz and .lzma files | | |
| `xzcat` | program | Compress or decompress .xz and .lzma files | | |
| `xzcmp` | program | compare compressed files | | |
| `xzdiff` | program | compare compressed files | | |
| `xzegrep` | program | search possibly-compressed files for patterns | | |
| `xzfgrep` | program | search possibly-compressed files for patterns | | |
| `xzgrep` | program | search possibly-compressed files for patterns | | |
| `xzless` | program | view xz or lzma compressed (text) files | | |
| `xzmore` | program | view xz or lzma compressed (text) files | | |
| `yes` | program | Repeatedly display a line with STRING (or 'y') | | |
| `ypdomainname` | program | show or set the system's NIS/YP domain name | | |
| `zcat` | program | compress or expand files | | |
| `zcmp` | program | compare compressed files | | |
| `zdiff` | program | compare compressed files | | |
| `zdump` | program | timezone dumper | | |
| `zegrep` | program | search possibly compressed files for a regular expression | | |
| `zfgrep` | program | search possibly compressed files for a regular expression | | |
| `zforce` | program | force a '.gz' extension on all gzip files | | |
| `zgrep` | program | search possibly compressed files for a regular expression | | |
| `zic` | program | timezone compiler | | |
| `zip` | program | package and compress (archive) files | | |
| `zipcloak` | program | encrypt entries in a zipfile | | |
| `zipdetails` | program | display the internal structure of zip files | | |
| `zipgrep` | program | search files in a ZIP archive for lines matching a pattern | | |
| `zipinfo` | program | list detailed information about a ZIP archive | | |
| `zipnote` | program | write the comments in zipfile to stdout, edit comments and rename files in zipfile | | |
| `zipsplit` | program | split a zipfile into smaller zipfiles | | |
| `zless` | program | file perusal filter for crt viewing of compressed text | | |
| `zmore` | program | file perusal filter for crt viewing of compressed text | | |
| `znew` | program | recompress .Z files to .gz files | | |
| `zramctl` | program | set up and control zram devices | | |
| `zsh` | program | the Z shell | | |
| `zsh5` | program |  | | |
