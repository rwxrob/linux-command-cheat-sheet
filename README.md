# Linux Command Line Field Guide

A friendly, step-by-step field guide to the Linux command line, for anyone. You may know this kind of thing as a Linux command line cheat sheet. It is that, and it also teaches you how each command works. The command line is a way to control a computer by typing short written commands instead of clicking. You type into a program called the terminal, which is a window for typing commands and reading the answers. You might be brand new to the terminal, coming from Windows or macOS, or a longtime user with gaps to fill. You do not need a project, a job or any special equipment. Work through it in order and you will end up a confident command line power user.

This is a **field guide**, like one for birds or trees. It does not list every command that exists. It covers the commands and ideas you will meet most often, so you can read it from the first page to the last, or open it to look something up.

> **Join In:** This field guide is free to read, use and share under a [Creative Commons Attribution-ShareAlike license](#license). It is built live, a few commands at a time, during streams on [rwxrob's YouTube channel](https://youtube.com/rwxrob). Come watch, ask questions and follow along as it grows.

## Why Learn the Command Line

The command line is a way to talk to a computer by typing. It is one of the most useful computer skills, because it works almost everywhere. The same few commands work on:

- your own laptop
- a server in the cloud (a computer you reach over the internet)
- a tiny single-board computer (a whole computer about the size of a credit card)
- a virtual machine (a pretend computer that runs inside a real one)
- a broken system that you are trying to rescue

Once you can see what a computer is doing and tell it what to do, you can:

- make it do boring work for you
- fix problems that other people cannot
- work on almost any machine you sit down at

It is also much less scary than it looks. Each command is small, and the pieces fit together.

## Two Ways to Use This Field Guide

1. **Learn it.** Start at the top and read to the end. Each entry builds on the ones before it, so it only uses commands and ideas that were explained earlier. When it points ahead, it says so with a link. Type the examples yourself instead of pasting them, then change them and see what happens. Breaking things safely is how the skill sticks.
2. **Look it up.** Forgot a command? Use the [Contents](#contents) to jump straight to it. Each command entry begins with the examples most people need, then explains them. You can stop reading as soon as you have your answer.

> **Tip:** If you only have time for one habit, make it this one. When something surprises you, run `type NAME` and then `help NAME` or `man NAME`. (`NAME` stands for the name of the command you are curious about.) The first entries teach exactly that.
>
> **Tip:** The other habit worth building from day one is pressing **Tab**. It finishes names for you, and pressing it twice shows the choices. Try it for everything. See [Tab Completion](#tab-completion) in the `type` entry.

### How Each Entry Works

- Each command entry opens with a block of commands to try, then explains them, then adds notes about mistakes people often make.
- In an example that shows a `$` prompt, do not type the `$`. The prompt is the little mark the computer shows to say it is ready for your command. The lines after the command without a `$` are what the command prints. A block with no prompt is just commands for you to type.
- A line starting with 🐚 under a command's heading means the command is a **built-in**. That means it is part of Bash itself. Bash is the shell, the program that reads what you type and runs it. Get help for built-ins with `help NAME`. A command with no such line is a **program**, a separate file stored on the computer's disk. Get help for programs with `man NAME`. Aliases, keywords and functions are other kinds you may meet, and the `type` entry explains them.
- This is not a replacement for the manual (the long official help pages that come with the system). It has only the main things, the ones people use all the time. Half of every manual page covers things most people never touch. For opinions and answers to common questions, see the [FAQ](faq.md).

> **Note:** This field guide says Linux, but the commands are almost the same on Unix and macOS, with very few exceptions. Unix is the older system that Linux was modeled on. Where the commands differ, the entry says so.

## Contents

[`type`](#type) [`man`](#man) [`help`](#help) [`info`](#info) [`more`](#more) [`less`](#less) [`tee`](#tee) [`cat`](#cat) [`echo`](#echo) [`printf`](#printf) [`xargs`](#xargs) [`pwd`](#pwd) [`cd`](#cd) [`ls`](#ls) [`bash`](#bash)

Some ideas are shared by several commands. Each one is explained inside the first entry that needs it: [redirection and pipelines](#redirection-and-pipelines) under `cat`, [variables](#variables), [quoting](#quoting) and [command substitution](#command-substitution) under `echo`, and [arguments](#arguments) under `printf`. Looking for an idea and not sure which command it goes with? Try the [concept index](concepts.md). Answers to common questions and a few opinions are in the [FAQ](faq.md). It starts with whether `man`, `help` and `info` still matter.

## `type`

🐚 **Bash built-in.** Help: `help type`.

```text
type cd
type ls
type -t cd
type -a echo
type -p ls
```

The `type` command tells you what kind of thing a command name is. The kind decides where to look for its help. It is a Bash built-in, so `help type` explains it.

A name can be one of five kinds, and `type -t NAME` prints the kind in one word:

| Kind | `type -t` | Example | Where its help is |
|---|---|---|---|
| Alias (a short nickname for a longer command) | `alias` | `ll` (if you defined it) | `type NAME` shows what it stands for |
| Keyword (a special word Bash reads as part of its own language) | `keyword` | `if`, `while`, `[[` | `help if` |
| Function (a named group of commands, often written by you) | `function` | one you wrote | `type NAME` prints its code |
| Built-in | `builtin` | `cd`, `echo`, `pwd` | `help cd` |
| Program (file) | `file` | `ls`, `cat` | `man ls` |

```text
$ type cd
cd is a shell builtin
$ type ls
ls is /usr/bin/ls
$ type -t if
keyword
$ type nosuchcmd
bash: type: nosuchcmd: not found
```

- **`-a`** shows every match, in the order Bash would pick them. `type -a echo` shows both the built-in and `/bin/echo`.
- **`-p`** prints just the file path (the location of the file, such as `/usr/bin/ls`), and prints nothing for built-ins.
- **Exit status.** Every command ends by handing back a small number. That number is its exit status. Zero usually means it worked, and other numbers mean it did not. `type` returns 0 when it finds the name and 1 when it does not. A script (a file of commands that run one after another) can use that to check that a tool is installed. Exit status is covered under [Variables](#variables).

### Why This Explains `help` Versus `man`

Built-ins and keywords are part of Bash itself, not separate programs, so they have no man page (a page in the manual) of their own. Programs stored on disk are the opposite. `help` is Bash's own documentation for its built-ins, and `man` covers the files on your system:

```text
help cd      # works: cd is a built-in
man cd       # No manual entry for cd
man ls       # works: ls is a program
help ls      # bash: help: no help topics match `ls'
```

When you are not sure which to use, run `type NAME` first and let the answer pick the command. Some names are both a built-in and a program (like `echo` or `pwd`). The two can behave a little differently, and `type -a` shows you both.

> **Note:** `type` is the way to ask this question that works on the most systems. The older `which` is a separate program that only looks for files, so it cannot see aliases, built-ins or keywords. `command -v NAME` is the other way to ask that is part of POSIX (a written standard that many systems follow).

### Arguments, Options and Flags

Every line you type is a command name followed by more words. You have already seen several in this entry:

```text
type cd         # command: type, one argument: cd
type -t cd      # command: type, two arguments: -t and cd
cat --help      # command: cat, one argument: --help
```

People use these words loosely, so here is how this field guide uses them:

| Word | What it means | Example |
|---|---|---|
| **Argument** | Anything you type after the command name. The shell splits the line into words and hands the command the list. | `cd` and `-t` in `type -t cd` |
| **Option** | An argument that starts with `-` (short) or `--` (long). The command treats it as a setting, not as data to work on. | `-t` and `--help` |
| **Flag** | An option that only switches something on, with no value of its own. Many people use "flag" for any option. | `-a` in `type -a echo` |
| **Option with a value** | An option that takes the next word as its own argument. | `-n 1` in `xargs -n 1`, covered later |
| **Plain argument** | What is left after the options: a file name, a name to look up, a pattern. Some call these operands. | `cd` in `type cd` |

**Options and flags are arguments.** The shell does not treat a word that starts with a dash any differently from any other word. It only splits the line into words. The command receives all of them as one list and decides what each one means. So `-t` is an option only because `type` says so. That is also why the same letter can mean different things in different commands.

A few more things to know:

- **Short options can be combined.** `-lah` usually means `-l -a -h`. Many commands also accept a value stuck on the end (`-n1`) or as the next word (`-n 1`).
- **Long options start with two dashes** and are whole words, such as `--help` or `--version`. Many commands accept `--help` and print a short summary of their own options.
- **`--` ends the options.** Many commands treat everything after a lone `--` as plain arguments. So `cat -- -x` reads a file named `-x` instead of seeing an option.
- **Not every command has options.** Some take only plain arguments. The kind of command decides how its words are read.

The idea of an argument is covered in more depth under [Arguments](#arguments) in the `printf` entry. That entry also shows how the number of arguments can change what a command does, and the difference between a **parameter** and an **argument**.

> **Note:** All this dash-and-letter business is easy to mix up, and every command makes up its own rules. The [Bonzai framework](https://github.com/rwxrob/bonzai) was created, in part, to avoid that confusion. Commands built with it are organized as trees of subcommands (commands inside commands, like folders inside folders). That way a command takes plain arguments instead of piles of flags and options. Some other programs also use arguments only. You will meet both kinds, so learn to read a command's own help to see which it is.

### Tab Completion

Before going any further, learn this one habit: **press the Tab key**. Tab asks Bash to finish the word you are typing. It works almost everywhere you type commands:

```text
ty<Tab>                   # completes to type
type -<Tab><Tab>          # lists the options type accepts, if completion for it is installed
cat /etc/os-<Tab>         # completes the file name
echo $HO<Tab>             # completes the variable name to $HOME
```

Here is how it behaves:

- **If there is only one match,** Tab finishes the word for you. It adds a space or a slash when that makes sense.
- **If there are several matches,** Tab fills in the part they all share and then stops. Press **Tab a second time** and Bash **prints all the choices**, so you can see what you could type next.
- **If there is no match,** nothing happens. That is a useful hint too: you misspelled the word, or the thing does not exist.
- **On an empty line,** pressing Tab twice offers to list every command you can use.
- **What it completes:** command names (programs, built-ins and aliases), file and directory (folder) names, variable names after a `$`, and user names after a `~`. A variable is a named place that holds a value. For many commands, Tab also completes their options and arguments. That part comes from an add-on package called `bash-completion`, which small systems often leave out. Try it anyway.

> **Tip:** Try Tab for **everything**. Make it a habit before you type a whole name. It saves typing, catches typos before you press Enter, and shows you what exists. When you are not sure what comes next, press Tab twice and read the list. It is one of the fastest ways to learn a system, because the choices are printed right there on the screen.

## `man`

```text
man man
man ls
man pwd
man info
man -k partition
man -f ls
```

The `man` command is the main help system on Linux and Unix. The name is short for "manual". Each command has a help page called a man page. Long ago, these pages were printed on paper and kept on a bookshelf.

> **Note:** RTFM ("Read The Fine Manual") is a saying in the Linux and Unix world. People say it to someone who asks a question before they have looked up the answer. It is a lot like saying "let me Google that for you."
>
> Most of the time you won't need this command, because you can just ask your AI agent. Sometimes you won't have one, though. Many modern Linux systems leave `man` out because all the man pages take up too much space. Ubuntu Minimal, for example, does not include it. Many virtual machine images leave it out too. (A virtual machine is a pretend computer that runs inside a real one.) It is still good to know in case you can't reach your agent, even though most people use it less and less. See the [FAQ](faq.md#do-man-help-and-info-still-matter) at the end.

### Searching the Manuals

What if you do not know the name of the command you need? You can search the manuals.

```text
man -k partition
man -f ls
tldr tar
```

- **`man -k WORD`** lists every man page whose one-line summary has that word. The `k` is for "keyword". Try `man -k partition` to find the tools for splitting up a disk.
- **`man -f NAME`** shows the one-line summary for a command. Use it when you only want to know what a command is for.
- **`apropos` and `whatis`** are the older names for the same two searches. You may see them in other books.
- **`tldr`** is a separate program that is not on most systems, so you may need to install it. It shows a few of the most common examples for a command, such as `tldr tar`, so you can copy one without reading the whole page. The name is short for "too long; didn't read."

> **Note:** `man -k` and `man -f` read an index that the system builds from the man pages. On a fresh system or in a small container, the index may be empty, and you will see `nothing appropriate`.

## `help`

🐚 **Bash built-in.** Help: `help help`.

```text
help
help echo
help cd
help -d cd
```

A built-in is a command that lives inside the shell (the program that reads your commands), not in its own separate file. The `help` command is a Bash built-in that shows help for other built-ins (like `cd`, `echo` and `type`). Use it when `man` has nothing to say. That happens because built-ins are not separate programs, so they often have no man page of their own.

> **Note:** Running `help` alone lists every built-in. Use `help -d NAME` for a one-line description. For outside programs (like `ls`), use `man` or try `ls --help` instead.

## `info`

```text
info
info ls
info coreutils
info --usage ls
```

The `info` command reads GNU Info manuals. GNU is a big collection of free tools that many Linux systems use. Info manuals are longer and better organized than man pages. They are split into linked sections, called nodes, that you can move between, much like web pages. It is mostly useful for GNU tools such as `coreutils` (a set of basic everyday commands), `bash` and `sed`.

> **Note:** Basic keys: `n` next node, `p` previous node, `u` up a level, `Enter` follow a link, `/` search, `q` quit. If a tool has no info page, `info` usually shows its man page instead. Are `info`, `man` and `help` still worth learning? For an opinion, see the [FAQ](faq.md#do-man-help-and-info-still-matter).

## `more`

```text
more file.txt
more /etc/passwd
```

A pager is a program that shows text one screen at a time, so it doesn't fly past you. The `more` command is the oldest pager. It is on nearly every Unix and Linux system. That includes small systems where `less` is missing. Learn it because sometimes it is the only pager you have.

> **Note:** Keys: `Space` next page, `Enter` next line, `/pattern` search forward, `q` quit. Going backward is limited or missing, depending on the version. Many versions also quit on their own at the end of the file.

## `less`

```text
less file.txt
less /etc/passwd
less +F /var/log/syslog
```

The `less` command does the same job as `more`, but better. The name is a joke: "less is more." Use it whenever it is available.

Keys you will use most while `less` is open:

- `Space` or `f`: go forward one screen.
- `b`: go back one screen.
- Arrow keys, `PageUp` and `PageDown`: move around.
- `/pattern`: search forward for `pattern`. `?pattern` searches backward.
- `n` and `N`: jump to the next or the previous match.
- `g` and `G`: jump to the top or the bottom.
- `F`: follow a file that keeps growing, such as a log. Press `Ctrl-C` to stop.
- `q`: quit.

### `more` Versus `less`

| | `more` | `less` |
|---|---|---|
| Scroll back | Limited or missing | Yes |
| Search | Forward only | Forward and backward, with `n`/`N` |
| Large files | May read the whole file first | Starts at once |
| At end of file | Often quits | Stays open until `q` |
| Availability | Nearly everywhere | Almost everywhere, sometimes missing on small systems |

Try `less` first. If it says `command not found`, use `more`. Both quit with `q`, and both go forward one page with `Space`.

## `tee`

```text
echo hello | tee greeting.txt
echo more | tee -a greeting.txt
command | tee out.txt | less
command 2>&1 | tee log.txt
echo text | sudo tee /etc/file
```

The `tee` command copies what it reads to the screen and to a file at the same time. It is named for the T-shaped pipe fitting that sends water two ways. A **pipe**, `|`, sends the output of one command into the next command. (The `cat` entry, next, explains pipes in full under [Redirection and Pipelines](#redirection-and-pipelines).) In a pipeline, `tee` sits in the middle. Everything that goes in comes out the other end unchanged, and a copy goes into a file on the side.

```text
$ echo hello | tee greeting.txt
hello
$ cat greeting.txt
hello
```

`tee` is a program (see `man tee`). It has two uses you will meet again and again.

- **Keep a copy of output you are reading.** `command | tee out.txt | less` pages through the output and also saves it. `command 2>&1 | tee log.txt` saves the error messages too, because `2>&1` sends them down the pipe along with the normal output.
- **Write a file you need permission for.** `echo text | sudo tee /etc/file` puts the text into a file that only the administrator may change. `sudo` runs a command as the administrator, the account that may change any file. (It gets its own entry later.)

> **Warning:** A plain `tee file` replaces the file without asking, the same as `>`. Add `-a` to add to the end of the file instead.
>
> **Note:** `sudo echo text > /etc/file` fails, because your own shell does the `>`, not `sudo`. `echo text | sudo tee /etc/file` works, because `tee` does the writing, and `sudo` runs it. To hide the copy that `tee` also prints on the screen, add `> /dev/null` at the end: `echo text | sudo tee /etc/file > /dev/null`.

## `cat`

```text
cat file.txt
cat file1.txt file2.txt
cat -n file.txt
cat /etc/os-release
```

The `cat` command prints files to the screen. The name comes from "concatenate", which means to join things one after another. `cat` joins files in that way and writes the result to standard output. Standard output is the place where a command sends its normal results, which is usually your screen. Standard input is the place where a command reads what goes in, which is usually your keyboard. With no file, `cat` copies standard input to standard output.

> **Note:** Use `cat` for short files. For long ones use `less`, so the text doesn't scroll past you. `cat -n` numbers the lines. With no file name, `cat` copies what you type to the screen until you press `Ctrl-D`. That becomes useful once you can redirect, which means sending output somewhere other than the screen. It is covered right below under [Redirection and Pipelines](#redirection-and-pipelines) in the `cat` entry.

### Related: `tac` and `bat`

```text
tac file.txt
bat file.txt
```

- **`tac`** is `cat` spelled backwards, and it does the same thing backwards. It prints the lines of a file in reverse order, last line first. It is handy for reading logs (files where a computer writes down what happened) with the newest line first, as in `tac /var/log/syslog`. It is part of GNU coreutils, so it is on most Linux systems, but often missing on macOS.
- **`bat`** is a nicer `cat`. It adds colors for code (called syntax highlighting), line numbers and automatic paging. It is not installed by default, so learn `cat` first. On Debian and Ubuntu the package is `bat` but the command is `batcat`. When its output goes to a pipe (a link that feeds one command's output into another command) or to a file, it acts like plain `cat`.

### Redirection and Pipelines

Every command reads input from somewhere and writes output to somewhere. By default it reads from the keyboard and writes to the terminal (the window where you type commands and see results). **Redirection** changes that. A command can then read from a file, write to a file, or hand its output to another command.

#### File Descriptors

A process is a program that is running right now. A file descriptor is a small number a process uses to name something it has open, such as a file or the keyboard. Three are set up for every program:

| FD | Name | Default | Redirect |
|---|---|---|---|
| 0 | stdin | Keyboard | `<` |
| 1 | stdout | Terminal | `>` or `>>` |
| 2 | stderr | Terminal | `2>` or `2>>` |

The names are short for **standard input** (stdin, where a command reads from), **standard output** (stdout, where it writes its results) and **standard error** (stderr, where it writes error messages). A pipe is a link from one command's output to another command's input. It is explained below.

`cat` reads from stdin (0) and writes to stdout (1). It reports errors on stderr (2). It does not care whether those are a terminal, a file or a pipe. That is why redirection works. Numbers 3 and up are free for your own use.

#### Redirection Operators

```text
cat a.txt > b.txt         # stdout to a file, overwriting it
cat a.txt >> b.txt        # stdout to a file, appending
cat < a.txt               # a file into stdin
cat a.txt b.txt > c.txt   # join two files into a third
cmd 2> err.txt        # stderr to a file
cmd > all.txt 2>&1    # both to the same file
cmd 2> /dev/null      # throw errors away
cmd <<< "text"        # a string into stdin (a here string)
```

To make a file to try these on, run `cat > a.txt`, type a line or two, and press `Ctrl-D` (hold `Ctrl` and press `D` to say "I am done typing"). With no file name, `cat` reads what you type, and the `>` sends it into `a.txt`.

> **Note:** `>` replaces the file without asking. `cat a.txt > a.txt` empties the file before `cat` reads anything. Order matters with `2>&1`: put it after `> file`.

#### Pipes

A **pipe**, `|`, connects the standard output of one command to the standard input of the next, with no file in between. It works like a real pipe: what goes in at one end comes out at the other.

```text
cat /etc/passwd | less
cat /etc/passwd | more
```

Here `cat` writes the file to stdout, and `less` reads it from stdin. (`less` shows text one screen at a time. A program like that is called a pager.)

Each side of a pipe runs in its own subshell. A subshell is a separate copy of the shell, explained under [Command Substitution](#command-substitution) in the `echo` entry. So a pipe cannot change variables in your shell. Variables are named values the shell remembers.

Many commands read only their arguments (the words you type after the command name) and never read stdin. A pipe does nothing for them. `xargs`, covered after `printf`, bridges that gap. To pipe the output of several commands together, such as `(a; b) | c`, see [Grouping Commands](#grouping-commands) under `bash`.

#### Here Strings (`<<<`)

A **here string** feeds a string (a piece of text) straight into a command's standard input, with no file and no pipe. Think of it as `<` for text you hold in your hand instead of text in a file.

```text
cat <<< "hi there"
cat <<< "$name"
cat <<< "hello $name"
cat <<< 'no $expansion here'
```

- **The word after `<<<` is expanded** like an ordinary argument. Expanded means the shell swaps names such as `$name` for their values before the command runs. Variables and `$(command)` work inside double quotes, as in `cat <<< "hello $name"`. Single quotes keep the text literal, which means exactly as typed. Variables are explained under [Variables](#variables) in the `echo` entry, which comes next.
- **A newline is added at the end.** A newline is the line break you get when you press `Enter`. `cat <<< "abc"` prints `abc` and then a newline, just as if you had written `echo abc | cat`.
- **It replaces `echo ... |`.** `echo "$text" | cat` and `cat <<< "$text"` give the same answer. The here string avoids the pipe and the extra subshell. It also keeps `echo`'s option problems (`-n`, `-e`) away from your data.
- **Not a file name.** Unlike `<(command)`, it goes into stdin and never appears as a path (the address of a file). So it only works for commands that read stdin.

Here strings matter more when we reach reading input and loops (steps that repeat). A pipe puts the loop in a subshell, so the loop loses the variables it sets. A here string does not.

> **Warning:** A here string (`<<<`, three) is **not** a here document (`<<`, two). They look alike and both end up on stdin. But they are different features with different rules. The next section covers the here document and puts the two side by side.

#### Here Documents (`<<`)

A **here document** sends a whole **block of text** into a command's standard input. You pick a made-up word as the delimiter, which is a marker that shows where the text ends. The shell reads the lines that follow, up to a line that contains only that word. It hands those lines to the command on stdin.

```text
cat <<EOF
Hello, $USER.
You are in $PWD.
EOF
```

The delimiter (`EOF` is just the usual choice, short for "end of file") can be any word. It must appear **alone on its own line**, with nothing before or after it. The lines in between are the text.

##### Here Document Versus Here String

| | Here string `<<<` | Here document `<<` |
|---|---|---|
| Looks like | `cmd <<< "text"` | `cmd <<EOF` ... `EOF` |
| Input is | **One** word or quoted string on the same line | A **block** of lines on the following lines |
| Ends at | The end of that one word | A line with only the delimiter |
| Delimiter needed | No | Yes |
| Newline added | Yes, one at the end | Each line has its own |
| Best for | A single value, such as a variable | Multi-line text, such as a message or config |
| Quoting rule | Quote the word as in any argument | Quote the **delimiter** to turn off expansion |

In short: `<<<` takes the string right in front of it, and `<<` takes the lines that come after. Mixing them up is a common mistake. `cat <<< EOF` prints the word `EOF`. `cat << "hi"` waits forever for a line that says `hi`.

##### Stripping Leading Tabs with `<<-`

Indented code makes the closing delimiter hard to place, since it must be alone on its line. Add a dash, `<<-`. Then the shell removes **leading tab characters** (the ones made by the `Tab` key) from every line of the text and from the delimiter line. This lets you indent a here document inside a function or loop:

```bash
if true; then
	cat <<-EOF
		Indented with tabs.
		Still prints flush left.
	EOF
fi
```

- **Only tabs are removed, never spaces.** Some editors turn the Tab key into spaces. If yours does, `<<-` will not help, and the closing `EOF` will not be recognized. The text then keeps its spaces, and the shell keeps waiting for the delimiter.
- **It removes tabs from all lines,** including extra levels of indentation. `\t\tdeeper` (where `\t` stands for one tab) prints as `deeper`.
- **A plain `<<` keeps everything,** and its delimiter has to start in the very first column.

> **Warning:** Indent with **tabs**, not spaces, in your shell scripts. A script is a file of commands that the shell runs for you. `<<-` only strips tabs, so a here document indented with spaces breaks. ShellCheck (a tool that finds mistakes in scripts) reports `SC1040: When using <<-, you can only indent with tabs`. `shfmt` (a tool that tidies scripts) fails with `unclosed here-document`. `shfmt` also indents with tabs by default, so tabs keep your scripts consistent with the usual tools.
>
> Writing whole scripts is outside this field guide. But it is worth knowing now, because this is the first place the difference causes trouble. Set your editor to insert a real tab character for shell files.

##### Quoting the Delimiter Turns off Expansion

```text
cat <<EOF       # variables and $(commands) are expanded
cat <<'EOF'     # nothing is expanded: text is literal
cat <<"EOF"     # same as single quotes
```

With `<<EOF`, `$USER` and `$PWD` in the text are replaced by their values, just as in double quotes. (They are variables, covered under [Variables](#variables) in the `echo` entry.) With `<<'EOF'`, they stay exactly as typed. That is what you want when you write a script or settings file that has its own `$` signs. A here string works differently, since its quoting is on the text itself.

> **Note:** Use a here string for one value you already have, and a here document for a block of text you are typing. A here document is the usual way to write a file with many lines: `cat > notes.txt <<EOF`, then the lines, then `EOF`.

#### Clobbering and Noclobber

To clobber a file is to overwrite it. By default `>` clobbers silently, which is how `cat a.txt > a.txt` empties a file. The `noclobber` setting is a safety switch that stops this.

```text
set -o noclobber      # same as set -C: > refuses to overwrite an existing file
cmd > out.txt         # error if out.txt exists: cannot overwrite existing file
cmd >| out.txt        # >| overrides noclobber for this one command
cmd >> out.txt        # appending still works
set +o noclobber      # turn it back off
```

> **Note:** `noclobber` is **off by default**, so `>` overwrites unless you turn it on. It only protects against `>`. It does not stop other commands that copy, move or delete files from overwriting them. It also does not stop you from appending the wrong thing with `>>`.

To make it permanent, you would put `set -o noclobber` in your `~/.bashrc`. That is the file Bash reads each time you start an interactive shell (one where you type commands yourself). The shell is the program that reads your commands and runs them. We are not ready to do this in the field guide, because `~/.bashrc` has not been covered yet. It is mentioned here only because you might land on this section out of order. Turning it on by default can also break scripts that rely on overwriting. So it is a choice and not a rule.

#### Process Substitution

Process substitution, written `<(command)`, runs a command and gives you a **file name** to read its output from. It is listed with the look-alikes under [Command Substitution](#command-substitution) in the `echo` entry.

```text
cat <(type -t cd)
cat <(type -t cd) <(type -t ls)
cat < <(type -t cd)
```

> **Warning:** `<(command)` is **not** a redirection. It does not connect anything to a command's input. Instead, the shell swaps it for a **file name**. When a command opens that file, it reads the output of your command. The name looks like `/dev/fd/63`. (It is a special name that lets you open a file descriptor as if it were a file.) Once you have met `echo`, you can see one for yourself: `echo <(true)` prints `/dev/fd/63`.
>
> So `<(command)` works with commands that take a **file name**, such as `cat <(type -t cd)`. To send the output to a command's **standard input** (the text it reads, as if you had typed it), you need your own `<` in front:
>
> ```text
> cat < <(type -t cd)     # works: the first < redirects the file name's contents into stdin
> cat <(type -t cd)       # also works, but only because cat accepts a file name
> ```
>
> The two `<` characters are different things. `< <(command)` is a redirection followed by a process substitution. Some commands read only standard input, such as `read`, which a later entry covers. They need the `< <(command)` form.

## `echo`

🐚 **Bash built-in.** (A built-in is a command that is part of the shell itself, not a separate program.) Help: `help echo`.

```text
echo hello
echo "hello   world"
echo -n "no newline"
echo "$HOME"
echo "$PWD"
```

The `echo` command prints its arguments (the words you type after the command name) to standard output (the normal place a command sends its results, which is usually your screen). It puts a single space between the words. Then it adds a newline, which is the "go to the next line" character. Use it to show a message or to look at what a variable holds.

> **Note:** `echo` is a Bash built-in (see `help echo`), and there is also a separate `/bin/echo` program. Their options differ between shells and systems. A value that looks like an option (such as `-n` or `-e`) is not printed, because `echo` treats it as an option. For anything exact or unpredictable, use `printf`, which comes next.

### Variables

A variable is a named place to keep a value. Think of a labeled box: the label is the name, and the box holds the value. Set one with `NAME=value`. Read it by putting a `$` in front of the name.

```text
name=rob              # set (no spaces around the =)
echo $name            # rob
echo "Hello, $name"   # Hello, rob
echo 'Hello, $name'   # Hello, $name (single quotes do not expand)
echo "${name}ish"     # robish (braces mark where the name ends)
name=                 # set to empty
unset name            # remove it
```

Here, "expand" means that the shell swaps `$name` for the value it holds.

- **No spaces around `=`.** `name = rob` tries to run a command called `name`.
- **Quote your expansions.** Write `"$name"`. Without quotes, a value that has spaces or `*` gets split into pieces and expanded again. Double quotes expand variables, and single quotes do not. See [Quoting](#quoting) below.
- **Names are case sensitive.** `Name` and `name` are two different variables. By convention, the variables the shell sets for you are `UPPERCASE`, and your own are `lowercase`.
- **Command substitution.** `$(cmd)` is replaced by the output of `cmd`, as in `kind=$(type -t cd)` or `echo "ls is a $(type -t ls)"`. See [Command Substitution](#command-substitution) for more.

#### Assigning a Variable

**Assigning** means giving a variable a value. The form is always `NAME=value`. The name is on the left, then an equals sign, then the value on the right, all without spaces:

```text
name=rob                       # a word
greeting="Hello, Rob Smith"    # quotes keep the spaces in the value
count=5                        # a number (stored as text; see Strings and numbers)
kind=$(type -t cd)             # the output of a command
full="$first $last"            # built from other variables
count=$((count + 1))           # the result of arithmetic
```

- **No spaces around the `=`.** In `name = rob`, Bash thinks `name` is a command and `=` and `rob` are its arguments. It reports `name: command not found`. In `name= rob`, it runs the command `rob`.
- **Quote values with spaces.** `bad=Rob Smith` does not set `bad` to `Rob Smith`. The shell reads it as the command `Smith` run with `bad=Rob`, and reports `Smith: command not found`. Write `bad="Rob Smith"`.
- **Assigning again replaces the old value.** `name=rob` and then `name=$name-smith` leaves `rob-smith`.
- **Several at once.** `a=1 b=2 c=3` sets all three on one line.
- **Append with `+=`.** `msg=a` then `msg+=b` and `msg+=c` gives `abc`. For a number, `+=` still joins text instead of adding, so use `$(( ))` to add.
- **An empty value is not the same as unset.** `x=` sets `x` to empty, and `unset x` removes it. Reading either one with `"$x"` gives an empty string, but the variable only exists in the first case.
- **Reading a variable that was never set** gives an empty string, with no error. A typo in a name quietly becomes nothing.
- **No `$` when assigning.** The `$` is only for reading. Write `name=rob`, not `$name=rob`.

##### Valid Names

A variable name follows three rules:

- It can use letters, digits and underscores (`_`).
- It **cannot start with a digit**.
- It cannot contain dashes or dots.

Here are some examples:

```text
user_name=rob      # fine
_tmp=1             # fine
count2=5           # fine
2count=5           # command not found: starts with a digit
my-var=5           # command not found: a dash is not allowed
```

##### Where an Assigned Variable Lives

A variable you assign exists in the **current shell** (the running Bash program you are typing into) and nowhere else. Programs you start from it cannot see the variable. Passing variables on to those programs is a separate topic, which we'll cover with the `export` command.

#### Strings and Numbers

A string is just text: a row of characters such as `hello`, `rob`, or `/home/rob`. Bash really has only one basic type, and it is the string. Every value you put in a variable is stored as text, even when it looks like a number.

```text
name="Rob Smith"      # a string (quotes keep the space in it)
count=5               # still stored as the text "5"
echo "$count"         # 5
```

A number here is a whole number (an integer) that you can do math with. Bash treats text as a number only when you ask it to do arithmetic. It can only do whole-number math:

```text
echo $((2 + 3))       # 5
echo $((count * 2))   # 10
count=$((count + 1))  # add one to count; now 6
echo $((7 / 2))       # 3 (the remainder is dropped, there are no decimals)
echo $((7 % 2))       # 1 (the remainder)
```

- **`$(( ))` is arithmetic.** Inside it you can leave out the `$` on variable names.
- **No decimals.** `$((7 / 2))` is `3`, not `3.5`. For decimals you will need another tool, which a later entry will cover.
- **Text is not a number.** `$((hello + 1))` treats `hello` as an unset variable, which counts as `0`. So you get `1` and no error.
- **Joining text is just writing it side by side.** `greeting="Hello, $name"` builds a longer string. `"$count$count"` gives `55`, not `10`.

> **Note:** Bash has other types, including arrays and associative arrays (a list, and a list of name-and-value pairs). We are not covering them yet. For now, think of everything as a string, and use `$(( ))` when you need to do math.

#### Variables the Shell Sets for You

The shell fills in some variables before you type anything. Here are the common ones:

```text
echo "$HOME"       # your home directory
echo "$USER"       # your login name
echo "$PATH"       # where the shell looks for commands
echo "$SHELL"      # your login shell
echo "$PWD"        # the current directory
echo "$OLDPWD"     # the previous directory
echo "$?"          # exit status of the last command (0 means success)
echo "$$"          # process ID of this shell
```

Some words in that list may be new:

- A **directory** is a folder that holds files.
- An **exit status** is a number a command leaves behind to say how it went. `0` means it worked. Any other number means something went wrong.
- A **process** is a program that is running right now. Its **process ID** is its number.

`PWD` and `OLDPWD` come up again under `pwd` and `cd`, which come later. The shell updates `PWD` every time you change directory with `cd`. So `echo "$PWD"` shows the same thing as `pwd`. And `cd -` uses `OLDPWD` to take you back.

### Quoting

`echo` is where most people first run into trouble with quoting. The reason is that the **shell** (the program that reads what you type and runs it) changes your command line **before** `echo` ever sees it. Spaces split the line into words. `*` turns into file names. `$` turns into values. `;` ends the command. **Quoting** means putting marks around text to tell the shell to leave it alone. (The words the shell hands to a command are called **arguments**. They are explained under [Arguments](#arguments) in the `printf` entry.)

```text
echo hello     world       # hello world (the extra spaces are gone)
echo "hello     world"     # hello     world
echo *                     # a.txt b.txt (every file here)
echo "*"                   # *
echo a;echo b              # two commands, so a then b
echo "a;b"                 # a;b
```

| Style | Example | What happens inside |
|---|---|---|
| None | `echo $HOME *` | Variables are replaced by their values, spaces split words, `*` becomes file names, and special characters do their jobs |
| Single quotes | `echo '$HOME *'` | **Nothing** is replaced. Every character means just itself. |
| Double quotes | `echo "$HOME *"` | `$`, `` ` `` and `\` still work, but spaces and `*` mean just themselves |
| Backslash | `echo \$HOME` | Makes the **next one character** mean just itself |
| ANSI-C | `echo $'a\tb'` | `$'...'` turns `\n` and `\t` into a newline (a line break) and a tab (a wide gap) |

"Expands" means the shell swaps text for something else, such as a variable name for its value. "Literal" means a character stands for itself and nothing more.

Rules of thumb:

- **Default to double quotes** around anything with a variable: `"$name"`, `"$PWD"`, `"$(type -t cd)"`.
- **Use single quotes** when you want text exactly as typed, such as `'$HOME'`, patterns, and anything with `$` or `!` in it.
- **Quote anything with a space** in a file name or argument, or it becomes two arguments.
- **`echo "a\nb"` does not make a newline.** The backslash stays. Use `echo $'a\nb'`, or better, `printf 'a\nb\n'`.

The shell treats these characters as special when they are not in quotes:

```text
space  tab  *  ?  [ ]  $  `  \  "  '  ;  &  |  <  >  (  )  #  !  ~
```

#### Getting a Quote Mark into the Text

A single quote cannot go inside single quotes. Inside them, nothing has a special meaning, so there is no way to mark a quote as "just a character". Pick one of these:

```text
echo "it's"              # double quotes around it
echo 'it'\''s'           # close, escaped quote, reopen
echo $'it\'s'            # ANSI-C allows \'
echo "say \"hi\""        # backslash inside double quotes
echo 'say "hi"'          # or single quotes around double
echo "cost: \$5"         # \$ keeps a dollar sign literal in double quotes
```

#### Errors That Quoting Causes

- **A `>` prompt that will not go away.** The **prompt** is the short text the shell shows when it is ready for you to type. `echo don't` opens a single quote that never closes, so Bash waits for more input and shows `>`. Press `Ctrl-C` to cancel, then fix the quote.
- **`event not found`.** `!` pulls up an older command from your history, and this is called history expansion. When you type at the prompt, `!` does this even inside double quotes: `echo "wow!ok"` fails with `bash: !ok: event not found`. Use single quotes (`'wow!ok'`) or a backslash outside the quotes. This only happens when you type at the prompt, not inside scripts. (A **script** is a file of commands that the shell runs for you.)
- **Files with spaces.** `cat my notes.txt` looks for two files. Write `cat "my notes.txt"`.
- **A `*` that turns into file names.** `echo *` prints the files in the folder. Quote it, as in `echo "*"`, to print the star.
- **Missing closing quote at the end of a script.** Bash reports `unexpected EOF while looking for matching`. (EOF means "end of file". Bash ran out of text before it found the closing quote.)

> **Note:** When you are unsure what the shell is going to hand a command, run it through `printf '[%s]\n' ARGS...`. It prints each argument on its own line inside brackets. That shows exactly where the shell split the words.

### Command Substitution

```text
kind=$(type -t cd)
echo "cd is a $kind"
echo "ls is a $(type -t ls)"
```

Command substitution, written `$(command)`, runs a command and **replaces itself with whatever that command prints**. Use it to save output in a variable or to put output in the middle of another command. Note the dollar sign: it is `$(command)`, not `(command)`.

```text
$ echo "ls is a $(type -t ls)"
ls is a file
```

The shell runs `type -t ls` first and puts the output into the line. Only then does it run `echo` with the finished text. This ties directly to arguments: `echo` never sees `$(type -t ls)`. It only gets the result, as an argument.

- **Quote it.** Write `"$(command)"`. Without quotes, the shell splits the output at spaces and expands it like any other words: `printf '[%s]\n' $(echo "a  b")` gives `[a]` and `[b]`, while `"$(echo "a  b")"` gives `[a  b]`.
- **Trailing newlines are removed.** A newline is a line break. `x=$(printf 'a\n\n\n')` leaves just `a`. Newlines in the middle stay.
- **It can nest.** That means one can sit inside another. Inside `$( )` you can use quotes and more `$( )` with no special tricks: `echo "$(echo "$(echo deep)")"`.
- **Old style: backticks.** `` `command` `` does the same thing, but use it only as a convenience. See [Backticks, the Older Form](#backticks-the-older-form) below.
- **It runs in a subshell.** A **subshell** is a separate copy of the shell that runs the command and then goes away. Changes it makes to variables disappear with it: `n=$(count=5; echo $count)` sets `n` to `5`, but `count` in your shell is unchanged.
- **The exit status** is a number a command leaves behind to say how it went (`0` means success). For an assignment like `kind=$(type -t nosuchcmd)`, it is the exit status of the command inside, so `$?` (which holds the last exit status) is `1`.

Do not mix it up with similar-looking marks:

| Syntax | What it is |
|---|---|
| `$(command)` | Command substitution: the command's output |
| `$((2 + 3))` | Math: the number `5` (see [Strings and Numbers](#strings-and-numbers) under Variables) |
| `$var` or `${var}` | A variable's value |
| `<(command)` | Process substitution: the output shows up as a temporary file name, as in `cat <(type -t cd)`. See [Process Substitution](#process-substitution) under [Redirection and Pipelines](#redirection-and-pipelines) in the `cat` entry |
| `(command)` | Runs the command in a subshell, but puts nothing back in the line. See [Grouping Commands](#grouping-commands) under `bash` |

> **Note:** Use command substitution when you need the output as a **value**. When you need the output as a **list of arguments** for another command, `xargs` is the other tool. It comes right after `printf`.

#### Backticks, the Older Form

Command substitution has an older way to write it. You put the command between backtick marks (the slanted quote mark) instead of `$( )`:

```text
kind=`type -t cd`
echo "cd is a `type -t cd`"
```

It does the same thing as `$(command)`: it runs the command and replaces itself with the output. You will see it in many older scripts, online answers and books, so you should know it when you see it. For your own writing, treat it as a **convenience** and nothing more. It is a little quicker to type. That makes it fine for a short, one-time command at the prompt that has only one level. Use `$(command)` for everything else, mostly because **backticks do not nest**.

- **They do not nest.** The opening mark and the closing mark are the same character, so the shell cannot tell an inner backtick from an outer one. To nest them, you put a backslash in front of each inner backtick, and add more backslashes for each level deeper: `` echo `echo \`echo deep\`` ``. With `$( )` the start and end look different, so nesting just works: `echo "$(echo "$(echo deep)")"`.
- **Backslashes behave differently.** Inside backticks the shell handles backslashes before it runs the command. `` echo `echo \\n` `` prints `n`, while `echo $(echo \\n)` prints `\n`. This often causes bugs that are hard to understand.
- **They are hard to see.** In many fonts a backtick looks a lot like a single quote. So `` `date` `` and `'date'` are easy to mix up, and they mean very different things.
- **They are awkward to write about.** In Markdown, text that holds a backtick needs extra backticks around it. That is why examples like the ones above look the way they do.

## `printf`

🐚 **Bash built-in.** A built-in is a command that is part of the shell itself (the program that reads what you type). Help: `help printf`.

```text
printf 'hello\n'
printf '%s\n' "hello world"
printf '%s is %d years old\n' Rob 30
printf '%5d|%-5d|%05d\n' 42 42 42
printf '%.2f\n' 3.14159
printf -v out '%03d' 7
```

The `printf` command prints text exactly as you describe it. The first argument is a **format**. A format is a pattern for the text. The rest of the arguments are values that fill in the format's placeholders. A placeholder is a marker like `%s` that stands for a spot where a value goes. Think of it as a blank on a form.

`printf` is the precise, predictable version of `echo`. Like `echo`, it is a Bash built-in, and a separate program with the same name exists too.

Unlike `echo`, `printf` adds **no newline** by itself. A newline is the invisible mark that starts a new line. You have to put `\n` in the format.

| Placeholder | Meaning | Example |
|---|---|---|
| `%s` | a string (a piece of text) | `printf '%s\n' hello` |
| `%d` | a whole number | `printf '%d\n' 42` |
| `%f` | a decimal number | `printf '%.2f\n' 3.14159` prints `3.14` |
| `%x` / `%o` | hexadecimal / octal (two other ways to write numbers) | `printf '%x\n' 255` prints `ff` |
| `%q` | quoted so the shell can use it again | `printf '%q\n' 'a b'` prints `a\ b` |
| `%%` | a plain percent sign | `printf '100%%\n'` |

- **Widths and padding.** `%5d` makes the number 5 characters wide by adding spaces on the left. `%-5d` adds the spaces on the right. `%05d` fills with zeros.
- **Reuses the format.** If there are more values than placeholders, the format starts over. `printf '%s\n' a b c` prints three lines. This is a handy way to print one item per line.
- **Escapes.** An escape is a backslash plus a letter that stands for a special character. `\n` is a newline, `\t` is a tab, and `\\` is a backslash.
- **`-v NAME`** saves the result in a variable instead of printing it. A variable is a named box that holds a value. This only works in Bash. For example, `printf -v out '%03d' 7` sets `out` to `007`.
- **Decimals work here.** Bash's own `$(( ))` math has no decimals, but `printf` can show them. It cannot calculate with them.
- **Bad numbers.** `printf '%d\n' abc` prints an error, returns a non-zero exit status, and uses `0`. An exit status is the number a command gives back when it ends. Zero means it went well.

### Arguments

Everything you type after a command's name is an **argument**. When you press `Enter`, the shell splits the line into **words**. It uses spaces and tabs to tell where one word ends. The first word is the command. Every word after it is an argument handed to that command.

```text
help -d cd           # 2 arguments: -d and cd
cat a.txt b.txt      # 2 arguments: two files
echo                 # 0 arguments: prints an empty line
echo "a b"           # 1 argument: a b
echo a b             # 2 arguments: a and b
```

`printf` is the best place to see why this matters, because **what it does depends on how many arguments it gets**. `echo` does not care. It prints every argument it gets, with one space between them. `printf` treats the first argument as the format. It uses the rest as values for the format's placeholders:

```text
printf '%s %s\n' a          # "a " (a missing value becomes empty)
printf '%d\n'               # 0 (a missing number becomes 0)
printf '%s-%s\n' a b c d    # a-b, then c-d (the format repeats)
```

- **Too few values:** a placeholder with no value prints as empty text, or as `0` for numbers.
- **Too many values:** the format starts over from the beginning until the values run out.
- **A different count means different output.** So the number of arguments is part of how the command behaves, not just something you give it.

#### Parameters and Arguments

People often mix up these two words. They are two sides of the same thing:

- A **parameter** is a named slot that says "a value goes here." It belongs to the command (or function) and is part of how the command was written. It describes what the command can receive.
- An **argument** is the real value you put into that slot when you run the command.

Think of a parameter as a blank on a form, and the argument as what you write in the blank. For example, `cat` has a parameter for "the file to read". `cat notes.txt` gives `notes.txt` as the argument that fills it. In `printf`, each placeholder like `%s` is a parameter. The values you give are the arguments that fill them.

In your own scripts and functions, which come in later entries, the parameters are the names `$1`, `$2` and so on. They are called positional because each one stands for a place in the list. The arguments are whatever the caller types.

`man` pages and `--help` list a command's parameters. They are often shown as `FILE` or `NAME` in capital letters. You supply the arguments.

#### More About Arguments

- **Options and flags are arguments too.** The command decides what a word starting with a dash means, not the shell. This is explained under [Arguments, Options and Flags](#arguments-options-and-flags) in the `type` entry. That is how `echo -n` is "an option". It is also why `echo "-n"` swallows your text: the argument looks like an option.
- **The shell does the splitting, not the command.** By the time a command runs, it has only the list of arguments. It cannot tell how many spaces you typed, or whether you used quotes.
- **Scripts and functions get arguments the same way.** A script is a file of commands that runs one after another. A function is a named group of commands. Inside them, `$1` is the first argument and `$2` is the second. `$#` is how many there are, and `"$@"` is all of them. We will use these when we reach scripts.

To see the arguments a command really receives, print them one per line in brackets:

```text
printf '[%s]\n' a   b "c d"
[a]
[b]
[c d]
```

Three words went in, but the quotes made `c d` a single argument. Quoting is how you control where one argument ends and the next begins. See [Quoting](#quoting) below.

### Why Prefer `printf` to `echo`

`echo` guesses. A value like `-n` or `-e` is taken as an option. Whether `\n` turns into a newline depends on the shell and the system. `printf` does what the format says every time:

```text
echo "-n"             # prints nothing: -n is taken as an option
printf '%s\n' "-n"    # prints -n
```

Put your data in a `%s` placeholder, and never in the format itself. If your data has a `%` or `\` in it, a format made from that data breaks. `printf "$line"` is a bug, and `printf '%s\n' "$line"` is correct. Variables such as `$line` are explained under [Variables](#variables) in the `echo` entry.

> **Note:** Use `echo` for quick messages you type yourself. Use `printf` whenever the text comes from a variable or a file, or when you need padding, numbers or exact control of the newline.

## `xargs`

```text
printf '%s\n' a b c | xargs echo
printf '%s\n' a b c | xargs -n 1 echo
printf '%s\n' a b c | xargs -I {} echo "item: {}"
printf '%s\0' a "b c" | xargs -0 printf '[%s]\n'
```

The `xargs` command turns **input** into **arguments**. It reads words from standard input (the text a command reads, which can come from the keyboard or from another command). Then it runs another command with those words as its arguments. This helps when a command only takes arguments, but your data is coming down a pipe. A pipe is a link that sends one command's output into the next command.

A pipe sends text to a command's stdin (short for standard input). Many commands (`echo`, `ls`, `printf`) never read stdin at all. They only look at their arguments. `xargs` bridges the gap:

```text
printf '%s\n' a b c | echo        # prints an empty line: echo ignores stdin
printf '%s\n' a b c | xargs echo  # a b c: the words became arguments
```

If you give it no command, `xargs` uses `echo`.

> **Note:** The pipe (`|`) that feeds `xargs` is a kind of redirection. It connects one command's standard output (the text a command prints) to the next command's standard input. For the details, see [File descriptors](#file-descriptors) and [Pipes](#pipes) under [Redirection and Pipelines](#redirection-and-pipelines). A pipe sends text to **stdin**, and `xargs` is what turns that stdin into **arguments**.

| Option | What it does |
|---|---|
| `-n 1` | Give the command at most 1 argument per run, so it runs once per word |
| `-I {}` | Run once per input line, putting the line wherever `{}` appears |
| `-0` | Input is separated by null bytes (a special invisible character) instead of whitespace, which is safe for any filename |
| `-r` | Do nothing if the input is empty (GNU; see below) |
| `-P 4` | Run up to 4 commands at the same time |
| `-p` | Ask before each run |

- **Splitting is by whitespace and quotes.** Whitespace means spaces, tabs and line breaks. `printf '%s\n' a "b c" | xargs printf '[%s]\n'` gives `[a]`, `[b]`, `[c]`, because `b c` was split in two. This is the same word splitting the shell does, so filenames with spaces break it.
- **Use `-0` when names can hold spaces.** `printf '%s\0' a "b c" | xargs -0 printf '[%s]\n'` keeps `b c` as one argument. That is because `printf '%s\0'` ends each item with a null byte, and `-0` splits on those. Some programs that list files can print null-separated output too. Later entries cover them.
- **Empty input still runs the command once.** `xargs echo none < /dev/null` prints `none`. With GNU `xargs` (the version that comes with most Linux systems), `-r` stops that. This matters for commands that delete things.
- **It batches.** If you give it thousands of words, `xargs` splits them into several runs. This keeps each run under the system's limit on how long the arguments can be. That is a reason to use it instead of `$(...)` for very long lists.
- **Parallel work.** `-P` is an easy way to run jobs side by side. But the order of the output is not guaranteed.

> **Note:** `xargs` is a program, not a built-in, so `man xargs` has the details. Options such as `-r` and `-0` differ slightly between GNU and BSD or macOS versions.

## `pwd`

🐚 **Bash built-in.** Help: `help pwd`. (A built-in is a command that is part of Bash itself, so it is not a separate program.)

```text
pwd
pwd -L
pwd -P
echo "$PWD"
dir=$(pwd)
```

The `pwd` command shows where you are. Its name stands for **p**rint **w**orking **d**irectory. Three words will help here:

- A **directory** is a folder.
- A **path** is the address of a file or folder, such as `/home/rob/repos`.
- A **relative path** is an address that starts from where you are now, such as `notes.txt` or `../src`.

`pwd` tells you the place that relative paths start from. It is the first command to try when you feel lost. It helps most when your prompt does not show where you are. (The **shell** is the program that reads your commands. The **prompt** is the text it shows before you type.)

```text
$ pwd
/home/rob/repos
```

It prints the **absolute** path. That means the whole address, starting from `/`, with nothing shortened. Your prompt may show only a short form like `~/repos`, but `pwd` always shows the whole thing.

### The PWD Variable

Bash keeps the same value in a variable named `PWD`. (A variable is a named box that holds a value. See [Variables the Shell Sets for You](#variables-the-shell-sets-for-you) under Variables.) The shell updates it every time you `cd`, so these give the same answer:

```text
pwd
echo "$PWD"
```

- **`$PWD` is faster** because it just reads a variable instead of running a command. It also works inside a quoted string: `echo "You are in $PWD"`.
- **`$OLDPWD`** holds the directory you were in before the last `cd`. That is what `cd -` uses to take you back.
- **Command substitution** saves the output of a command into a variable: `dir=$(pwd)`. See [Command Substitution](#command-substitution).
- **Always quote it:** `"$PWD"`. Without quotes, a path with a space in it would be cut into two pieces.

### Logical and Physical Paths

A symbolic link (a shortcut that points to another file or folder) can lead you into a directory. Then there are two correct answers:

```text
$ cd link              # link is a symlink to real
$ pwd -L
/tmp/work/link
$ pwd -P
/tmp/work/real
```

- **`-L` (logical)** shows the path the way you typed it, including the link. This is the default in Bash.
- **`-P` (physical)** shows the real path, with every symlink (symbolic link) replaced by the place it points to.

The two differ only when a symlink is involved. Use `-P` when you need to know where you really are on the disk.

### Built-in and Program

> **Note:** In Bash, `pwd` is a built-in, so use `help pwd` to read about it. There is also a separate program, `/bin/pwd`, which is what `man pwd` shows. `type -a pwd` lists both. The GNU program (the version from the GNU project) uses the physical path by default, like `pwd -P`. The built-in uses the logical one by default. So through a symlink, the two can print different answers.

## `cd`

🐚 **Bash built-in.** Help: `help cd`.

```text
cd /etc
cd ..
cd -
cd ~
cd
```

The `cd` command (**c**hange **d**irectory) moves you to another directory. It works as a pair with `pwd`: `pwd` tells you where you are, and `cd` changes it. After a `cd`, every relative path you type starts from the new place.

```text
$ pwd
/home/rob
$ cd repos
$ pwd
/home/rob/repos
```

When `cd` works, it prints nothing. When it cannot move, it prints an error, such as `cd: /nonexistent: No such file or directory`. It also ends with an exit status that is not zero. (The exit status is a number a command leaves behind to say how it went. Zero means success.)

### How `cd` Uses PWD and OLDPWD

`cd` works by updating two variables that the shell keeps (see [The PWD Variable](#the-pwd-variable) under `pwd`):

- **`PWD`** is set to the directory you moved **to**.
- **`OLDPWD`** is set to the directory you were in **before**.

```text
$ cd /usr
$ cd /tmp
$ echo "$PWD"       # where you are now
/tmp
$ echo "$OLDPWD"    # where you just came from
/usr
```

Every successful `cd` moves the old `PWD` value into `OLDPWD` and puts the new place in `PWD`. Besides that, `cd` only asks the system to change the directory of the running program (a running program is called a process). That is why `$PWD` and `pwd` agree.

### Special Directory Names

Some names always mean the same thing, no matter where you are:

| Name | Meaning | Example |
|---|---|---|
| `.` | The current directory | `cd .` stays where you are |
| `..` | The **parent** directory, one level up (the folder that holds this one) | `cd ..` |
| `../..` | Two levels up (you can chain them) | `cd ../..` |
| `/` | The root, the top of everything | `cd /` |
| `~` | Your **home** directory (your own personal folder) | `cd ~` |
| `~/dir` | A directory inside your home | `cd ~/repos` |
| `-` | The **previous** directory (`OLDPWD`) | `cd -` |

#### `..` Is the Parent

Every directory has a hidden entry named `..` that points to the directory above it. So `cd ..` goes up one level. You can chain them, and mix them with names:

```text
cd ..               # up one level
cd ../..            # up two levels
cd ../sibling       # up one, then down into a sibling directory
```

At the top, `/..` is just `/`. You cannot go higher than the root.

#### `.` Is Here

`.` means the current directory. `cd .` does nothing useful. But `.` is handy in other commands, such as `ls .`. It also makes a relative path clear, as in `./script.sh`.

#### `-` Is Back

`cd -` takes you back to the directory you were in before. That is whatever `OLDPWD` holds. It also **prints** the directory it moved to, so you can see where you landed:

```text
$ cd /usr
$ cd /tmp
$ cd -
/usr
$ cd -
/tmp
```

Running `cd -` twice puts you back where you started, so it flips between two places. That makes it a quick way to bounce between two directories. It remembers only **one** previous directory, not a list of them.

#### `~` Is Home

The shell replaces a `~` at the start of a word with your home directory. This is called expanding. The home path is stored in the `HOME` variable. So `cd ~` and `cd "$HOME"` go to the same place. `~/repos` means a directory called `repos` inside your home. The shell does this swap before `cd` runs. So `~` does nothing inside quotes: `cd "~"` looks for a directory whose name is literally `~`.

> **Note:** `cd` with **no arguments** is the same as `cd ~`: it takes you home. That is the quickest way to get back to a known place when you are lost. If `HOME` is not set, `cd` fails with `cd: HOME not set`.

### Built-In, and Why It Must Be

> **Note:** `cd` is a built-in (see `help cd`), and `man cd` finds nothing, as we saw under `type`. It has to be a built-in. A separate program runs as its own process, and a process can only change **its own** directory. A separate `cd` program would change its own location and then exit. Your shell would stay where it was. For the same reason, `$(cd /usr; pwd)` changes nothing in your shell. The `cd` happens inside a subshell (a separate copy of the shell, explained under [Command Substitution](#command-substitution)), and your `PWD` stays the same.

## `ls`

```text
ls
ls -l
ls -a
ls -la
ls -lh
ls -ld dir
ls -R dir
ls *.txt
```

The `ls` command **l**i**s**ts what is in a directory. (A directory is a folder that holds files.) With no arguments, it lists the current directory, which is the one `pwd` shows. An argument is an extra word you type after the command name. If you give directories, `ls` lists what is inside them. If you give files, it shows just their names.

```text
$ ls
a.txt  b.txt  dir  link
$ ls /etc
$ ls dir
sub
```

`ls` is a program (see `man ls`), and `type ls` shows where it lives. Your shell may also wrap it in an alias, a nickname that adds options such as colors. (The shell is the program that reads the commands you type.) `type ls` tells you.

### Hidden Files

Names that start with a dot, like `.bashrc` or `.git`, are **hidden**, and `ls` skips them by default.

```text
ls -a       # all: includes hidden files, plus . and ..
ls -A       # almost all: hidden files, but not . and ..
```

The dot only changes how `ls` and the shell's `*` treat the name. In every other way, it is a normal file.

- **It is a naming habit, not protection.** Anyone can read a hidden file. You can open it, edit it or delete it like any other file. Hiding only keeps your lists short and tidy.
- **They are called dotfiles.** Programs keep your settings in them, usually in your home directory (your own personal folder): `.bashrc` for Bash, `.ssh` for SSH keys, `.gitconfig` for Git. Your home directory has many that plain `ls` never shows, so run `ls -a ~` to see them.
- **`.` and `..` are real entries in every directory.** They mean the current directory and the one above it (its parent). That is why `ls -a` lists them and why `cd ..` works (see `cd`).
- **`*` does not match dotfiles.** The pattern `*` skips names that start with a dot, so `echo *` leaves out `.hidden`. To match them, write the dot yourself: `.*`.
- **`.*` may also match `.` and `..`.** Recent Bash (5.2 and later) leaves those two out. Older versions and some other shells include them. A command that deletes everything matching `.*` could then reach up into the parent directory. Be careful with `.*`, and name the files you mean instead.

### The Long Listing

`ls -l` shows one file per line, with details:

```text
$ ls -l
-rw-r--r-- 1 rob rob  3 Dec 26 13:16 a.txt
drwxr-xr-x 3 rob rob 60 Dec 26 13:16 dir
lrwxrwxrwx 1 rob rob  5 Dec 26 13:16 link -> a.txt
```

From left to right, you see:

1. The **type and permissions**.
2. The link count.
3. The **owner**.
4. The **group**.
5. The **size** in bytes.
6. The **modified time**.
7. The **name**.

- **The first character is the type.** `-` is a regular file. `d` is a directory. `l` is a symbolic link (a file that points to another file, like a shortcut), and it also shows `-> target`.
- **The next nine characters are permissions.** They are three groups of `rwx`, for the owner, the group and everyone else. Permissions say who may read, write or run the file. They get their own entry later.
- **`-h`** makes sizes easy for people to read (`4K`, `2M`) instead of raw bytes. Use `-lh` together.

### Common Options

An option is a letter after a dash that changes what a command does.

| Option | What it does |
|---|---|
| `-l` | Long listing, one per line with details |
| `-a` / `-A` | Include hidden files (`-a` also shows `.` and `..`) |
| `-h` | Easy-to-read sizes, used with `-l` |
| `-t` | Sort by modified time, newest first |
| `-S` | Sort by size, largest first |
| `-r` | Reverse the sort order |
| `-1` | One name per line |
| `-d` | Show the directory itself, not its contents |
| `-R` | Also list every directory inside, and every one inside those |
| `-F` | Add a marker: `/` for directories, `@` for links, `*` for programs |
| `-i` | Show the inode number of each file |

You can join options into one word, so `ls -lAh` means `-l -A -h`. A common pair is `ls -lt`, which puts the most recently changed file first. Another is `ls -ltr`, which reverses that, so the newest file is at the bottom, just above your prompt. (The prompt is the text that waits for you to type a command.)

- **`ls -ld dir`** shows the details of a directory itself. `ls -l dir` would list what is inside it, and `-d` stops that.
- **`tree`** is a separate program that draws a directory and everything inside it as a branching tree, which is much easier to read than `ls -R`. Try `tree -L 2` to stop two levels down. It is not installed by default on many systems, so you may need to install it.
- **`ls -i`** shows each file's **inode number**. An inode is the filesystem's record for a file. (The filesystem is how the computer stores and finds files.) The record holds the file's type, owner, permissions and size, and where its data lives. It does not hold the name. A directory is a list that matches names to inode numbers, so one file can have several names. Two names with the same inode number are hard links to the same file.

### The Shell and `ls`

The shell, not `ls`, expands patterns like `*`. To expand a pattern means to replace it with all the names that match it. By the time `ls` runs, `ls *.txt` has become `ls a.txt b.txt "c d.txt"`, a list of arguments. See [Arguments](#arguments) under `printf`.

```text
ls *.txt          # every file ending in .txt
ls ~              # your home directory
ls -l /etc/h*     # long listing of everything in /etc starting with h
```

Sometimes nothing matches a pattern. Then the shell passes it along as you wrote it, and `ls` complains: `ls: cannot access 'nofile': No such file or directory`. It also exits with a non-zero status (`2` here). The status is a number a command leaves behind to say how it went.

Sometimes the output of `ls` goes into a pipe or a file instead of the screen. A pipe sends one command's output into another command. In that case, `ls` prints **one name per line** with no columns, so it is easy to hand to other commands. Pipes are covered under [Redirection and Pipelines](#redirection-and-pipelines) in the `cat` entry.

> **Warning:** Do not use the output of `ls` as input to a script or to `xargs`. A name with a space, as in `c d.txt`, gets split into two words. Names can even contain a newline (a line break). To work with a list of files, let the shell expand a pattern such as `*.txt` and hand the names over as arguments. Later entries cover safe ways to loop over files.

## `bash`

```text
bash --version
bash -c 'echo hello; pwd'
bash hello.sh
bash hello.sh a "b c"
```

The `bash` command is the shell itself. It is the program that reads the commands you type, runs them, and gives you a prompt. Everything in this field guide so far has been typed into a `bash` that was already running. Running `bash` yourself lets you do three things. You can start a new shell. You can run one command line from a string of text. You can run a file full of commands.

This is the last entry on purpose. It is where **one-line scripting** comes together. (A script is a list of commands saved to run later.) It grows each time a new entry introduces something it uses. Right now it covers what the earlier entries make possible. More will be added at the end of the list.

### What `bash` Builds On

Each idea below was introduced earlier. This entry is where they are combined:

| Idea | Where it was introduced |
|---|---|
| Words on the command line are arguments | [Arguments](#arguments) under `printf` |
| Quotes keep words together | [Quoting](#quoting) under `echo` |
| Variables and `$(...)` | [Variables](#variables) and [Command Substitution](#command-substitution) under `echo` |
| Sending output to files, other commands and back | [Redirection and Pipelines](#redirection-and-pipelines) under `cat` |
| Turning piped data into arguments | [`xargs`](#xargs) |

### Running a Command String

`bash -c` runs a command line that you give it as a string, then stops. (A string is just a piece of text.) Put the string in **single quotes**. Then the shell you are typing in leaves it alone, and the new `bash` gets it exactly as you wrote it:

```text
bash -c 'echo hello; pwd'
```

The new `bash` is a separate process. (A process is a program that is running.) It starts with its own copy of your shell's settings and variables. So a `cd` inside it does not move your shell. This is also why `cd` has to be a built-in, which is a command that is part of the shell itself. See [Built-In, and Why It Must Be](#built-in-and-why-it-must-be). Here is the proof:

```text
bash -c 'cd /usr; pwd'    # prints /usr
pwd                       # still where you were
```

### Arguments After the String

Words after the string become the arguments of that one-line script. The **first** one is `$0`, the script's name. The rest are `$1`, `$2` and so on:

```text
bash -c 'echo "[$0] [$1] [$2]"' name one "two words"
```

That prints `[name] [one] [two words]`. The quotes around `two words` keep it as one argument, just as in [Arguments](#arguments). The first word is taken as `$0`, so `bash -c 'echo "$#"' a b c` prints `2`, not `3`. Many people put a throwaway word such as `_` first, so that `$1` is really the first argument.

### Running a File

`bash` followed by a file name runs the commands in that file. Arguments after the file name arrive as `$1`, `$2` and so on, the same as above:

```text
echo 'echo "$1 and $2"' > args.sh
bash args.sh a "b c"
```

The first line uses a redirect to create the file, as in [Redirection Operators](#redirection-operators). (A redirect sends output into a file instead of the screen.) The second line prints `a and b c`. Add `-n` to check a file for syntax errors without running it: `bash -n args.sh`. A syntax error is a mistake in how the command is written, like a spelling mistake in a sentence.

### Chaining on One Line

Several commands can share one line. You join them with an operator, a symbol that says when the next command runs:

- **`;`** runs the next command no matter what: `echo a; echo b`
- **`&&`** runs the next command only if the last one **succeeded**: `type cd && echo found`
- **`||`** runs the next command only if the last one **failed**: `type nosuchcmd 2> /dev/null || echo missing`

Success and failure come from the **exit status**. An exit status of `0` means success, and anything else means failure. The special variable `$?` holds the status of the last command (see [Variables the Shell Sets for You](#variables-the-shell-sets-for-you)):

```text
type nosuchcmd > /dev/null 2>&1
echo "$?"     # 1
bash -c 'exit 3'
echo "$?"     # 3
```

By default, `bash` keeps going after a failure. In `bash -c 'echo a; false; echo b'`, both `a` and `b` are printed. Use `&&` between commands when each step needs the one before it to work.

### Grouping Commands

You can treat commands joined with `;` as one unit by putting them in a **group**. A group matters most when you want to pipe or redirect the output of several commands together:

```text
(type -t cd; type -t ls) | cat -n
(type -t cd; type -t ls) > out.txt
{ type -t cd; type -t ls; } | cat -n
```

Without the group, the pipe only applies to the **last** command. A pipe grabs the nearest command before it, and that is stronger than the `;`:

```text
type -t cd; type -t ls | cat -n
```

That prints `builtin` with no number. Only the output of `type -t ls` goes through `cat -n`, and it comes out as line `1`. With the parentheses, both outputs go through it together and come out as lines `1` and `2`.

There are two kinds of group. They differ in where the commands run:

- **`( ... )` runs in a subshell.** A subshell is a separate copy of the shell (see [Command Substitution](#command-substitution)). Changes made inside it, such as `cd` or a variable assignment, disappear when the group ends. For example, `(cd /usr; pwd)` prints `/usr`, and your shell stays where it was.
- **`{ ...; }` runs in your current shell.** Changes inside it stay. It is picky about spacing: there must be a space after the `{`. The last command must end with a `;` or a newline before the `}`. Leaving out the `;` is a syntax error.

Use parentheses when you want the changes kept inside the group. Use braces when you want to keep what the group does. Either one works with pipes and redirection, as in [Redirection and Pipelines](#redirection-and-pipelines).

> **Note:** This entry is unfinished by design. Entries that come later will add to it as they use more of what `bash` can do, such as loops and reading input one line at a time.

## License

This field guide is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International license](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). The full text is in [LICENSE](LICENSE).

You are free to copy, share, remix and build on it, for any purpose, including commercial use, as long as you:

- **Give credit.** Name the work and its author, link to the license, and say if you made changes. For example: "Linux Command Line Field Guide by rwxrob, <https://github.com/rwxrob/linux-command-line-field-guide>, CC BY-SA 4.0."
- **Share alike.** If you remix or build on it, share your version under the same license.

The commands and examples in it are meant to be typed, copied and used, and the same terms apply to them.
