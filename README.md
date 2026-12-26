# Linux Command Cheat Sheet

A friendly, step-by-step guide to the Linux command line, for anyone. You might be brand new to the terminal, coming over from Windows or macOS, or a longtime user with gaps you would like to fill. You do not need a project, a job or any special equipment. Work through it in order and you will come out the other end a confident command line power user.

> **Join In:** This cheat sheet is free to read, use and share under a [Creative Commons Attribution-ShareAlike license](#license). It is built live, a few commands at a time, during streams on [rwxrob's YouTube channel](https://youtube.com/rwxrob). Come watch, ask questions and follow along as it grows.

## Why Learn the Command Line

The command line is one of the most useful and portable skills in computing. The same few commands work on a laptop, a server in the cloud, a tiny single-board computer, a virtual machine, and in rescue situations. Once you can read what a machine is doing and tell it what to do in plain text, you can automate boring work, fix problems others cannot, and work on almost any system you sit down at. It is also much less scary than it looks, because each command is small and the pieces fit together.

## Two Ways to Use This Cheat Sheet

1. **Learn it.** Start at the top and read to the end. The entries run in the order they build on each other, so an entry only uses commands and ideas that are explained earlier, and when it points ahead it says so with a link. Type the examples instead of pasting them, then change them and see what happens. Breaking things safely is how the skill sticks.
2. **Look it up.** Forgot a command? Use the [Contents](#contents) to jump straight to it. Each command entry begins with the examples most people need, then explains them, so you can stop reading as soon as you have your answer.

> **Tip:** If you only have time for one habit, make it this one: when something surprises you, run `type NAME` and then `help NAME` or `man NAME`. The first entries teach exactly that.
>
> **Tip:** The other habit worth building from day one is pressing **Tab**. It completes names for you, and pressing it twice prints the possibilities. Try it for everything. See [Tab Completion](#tab-completion) in the `type` entry.

### How Each Entry Works

- Each command entry opens with a block of commands to try, then explains them, then adds notes about the traps people fall into.
- In an example that shows a `$` prompt, do not type the `$`. The lines after the command without a `$` are what it prints. A block with no prompt is just commands for you to type.
- A line starting with 🐚 under a command's heading means the command is a **built-in**: part of Bash itself. Get help for those with `help NAME`. A command with no such line is a **program**, a separate file on disk. Get help for those with `man NAME`. Aliases, keywords and functions are other kinds you may meet, and the `type` entry explains them.
- It is not a replacement for the manual. Only the main things are here, the ones that are used all the time, because half of every man page is stuff most people never touch. For opinions and answers to common questions, see the [FAQ](faq.md).

> **Note:** Even though this says Linux, the commands are almost identical on Unix and macOS, with very few exceptions. Where they differ, the entry says so.

## Contents

[`type`](#type) [`man`](#man) [`help`](#help) [`info`](#info) [`more`](#more) [`less`](#less) [`cat`](#cat) [`echo`](#echo) [`printf`](#printf) [`xargs`](#xargs) [`pwd`](#pwd) [`cd`](#cd) [`ls`](#ls) [`bash`](#bash)

The ideas that several commands share live inside the first entry that needs them: [redirection and pipelines](#redirection-and-pipelines) under `cat`, [variables](#variables), [quoting](#quoting) and [command substitution](#command-substitution) under `echo`, and [arguments](#arguments) under `printf`. Looking for a concept and not sure which command it goes with? Try the [concept index](concepts.md). Answers to common questions and a few opinions are in the [FAQ](faq.md), starting with whether `man`, `help` and `info` still matter.

## `type`

🐚 **Bash built-in.** Help: `help type`.

```text
type cd
type ls
type -t cd
type -a echo
type -p ls
```

The `type` command tells you what kind of thing a command name is, which decides where to look for its help. It is a Bash built-in, so `help type` documents it.

A name can be one of five kinds, and `type -t NAME` prints the kind in one word:

| Kind | `type -t` | Example | Where its help is |
|---|---|---|---|
| Alias | `alias` | `ll` (if you defined it) | `type NAME` shows what it stands for |
| Keyword | `keyword` | `if`, `while`, `[[` | `help if` |
| Function | `function` | one you wrote | `type NAME` prints its code |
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
- **`-p`** prints just the file path, and prints nothing for built-ins.
- **Exit status.** `type` returns 0 when it finds the name and 1 when it does not, so a script can use it to check that a tool is installed. Exit status is covered under [Variables](#variables).

### Why This Explains `help` Versus `man`

Built-ins and keywords are part of Bash itself, not separate programs, so they have no man page of their own. Programs on disk are the opposite. `help` is Bash's own documentation for its built-ins, and `man` covers the files on your system:

```text
help cd      # works: cd is a built-in
man cd       # No manual entry for cd
man ls       # works: ls is a program
help ls      # bash: help: no help topics match `ls'
```

When you are not sure which to use, run `type NAME` first and let the answer pick the command. A built-in with the same name as a program (like `echo` or `pwd`) can behave a little differently from the program, and `type -a` shows you both.

> **Note:** `type` is the portable way to ask this question. The older `which` is an external program that only looks for files, so it cannot see aliases, built-ins or keywords. `command -v NAME` is the other POSIX-standard way to ask.

### Arguments, Options and Flags

Every command line is a command name followed by words. You have already seen several in this entry:

```text
type cd         # command: type, one argument: cd
type -t cd      # command: type, two arguments: -t and cd
cat --help      # command: cat, one argument: --help
```

These words have several names, and people use them loosely, so here is how this cheat sheet uses them:

| Word | What it means | Example |
|---|---|---|
| **Argument** | Anything you type after the command name. The shell splits the line into words and hands the command the list. | `cd` and `-t` in `type -t cd` |
| **Option** | An argument that starts with `-` (short) or `--` (long) and that the command treats as a setting, not as data. | `-t` and `--help` |
| **Flag** | An option that only switches something on, with no value of its own. Many people use "flag" for any option. | `-a` in `type -a echo` |
| **Option with a value** | An option that takes the next word as its own argument. | `-n 1` in `xargs -n 1`, covered later |
| **Plain argument** | What is left after the options: a file name, a name to look up, a pattern. Some call these operands. | `cd` in `type cd` |

**Options and flags are arguments.** The shell does not treat a word that starts with a dash any differently from any other word. It only splits the line into words. The command receives all of them as one list and decides what each one means, so `-t` is an option only because `type` says so. That is also why the same letter can mean different things in different commands.

A few more things to know:

- **Short options can be combined.** `-lah` usually means `-l -a -h`, and many commands also accept the value glued on (`-n1`) or as the next word (`-n 1`).
- **Long options start with two dashes** and are whole words, such as `--help` or `--version`. Many commands accept `--help` and print a short summary of their own options.
- **`--` ends the options.** Many commands treat everything after a lone `--` as plain arguments, so `cat -- -x` reads a file named `-x` instead of seeing an option.
- **Not every command has options.** Some take only plain arguments, and the kind of command decides how its words are read.

The idea of an argument is covered in depth under [Arguments](#arguments) in the `printf` entry, including how the number of arguments can change what a command does, and the difference between a **parameter** and an **argument**.

> **Note:** All this dash-and-letter business is easy to confuse, and every command invents its own rules. The [Bonzai framework](https://github.com/rwxrob/bonzai) was created, in part, to avoid that confusion. Commands built with it are organized as trees of subcommands, so a command takes plain arguments instead of piles of flags and options. Some other programs also stick to arguments only. You will meet both kinds, so learn to read a command's own help to see which it is.

### Tab Completion

Before going any further, learn this one habit: **press the Tab key**. Tab asks Bash to finish the word you are typing, and it works almost everywhere on the command line:

```text
ty<Tab>                   # completes to type
type -<Tab><Tab>          # lists the options type accepts, if completion for it is installed
cat /etc/os-<Tab>         # completes the file name
echo $HO<Tab>             # completes the variable name to $HOME
```

Here is how it behaves:

- **If there is only one match,** Tab completes it for you, and adds a space or a slash when that makes sense.
- **If there are several matches,** Tab fills in as much as they have in common and then stops. Press **Tab a second time** and Bash **prints all the possibilities** so you can see what you can type next.
- **If there is no match,** nothing happens. That is a useful signal too: you misspelled it, or it does not exist.
- **On an empty line,** pressing Tab twice offers to list every command available to you.
- **What it completes:** command names (programs, built-ins and aliases), file and directory names, variable names after a `$`, and user names after a `~`. For many commands it also completes their options and arguments, but that part comes from an add-on package called `bash-completion`, which minimal systems often leave out. Try it anyway.

> **Tip:** Try Tab for **everything**. Make it a reflex before you type a whole name: it saves typing, catches typos before you press Enter, and shows you what exists. When you are not sure what comes next, press Tab twice and read the list. It is one of the fastest ways to learn a system, because the possibilities are printed right there on the screen.

## `man`

```text
man man
man ls
man pwd
man info
```

The `man` command provides the primary help system that dates back to the origins of Unix and used to actually be printed out and put on the bookshelf.

> **Note:** RTFM ("Read The Fine Manual") is a common saying in the Linux and Unix world, aimed at someone who has not done the work to understand how something works. It is a lot like saying "let me Google that for you."
>
> Most of the time you won't need this command, because you can just ask your AI agent. Sometimes you won't have one, though. Unfortunately, `man` is often left out of modern Linux distributions because all those man pages take up too much space. Ubuntu Minimal, for example, does not include it, and many virtual machine images leave it out for the same reason. It is still good to know in case you can't reach your agent, even though it is probably largely deprecated. See the [FAQ](faq.md#do-man-help-and-info-still-matter) at the end.

## `help`

🐚 **Bash built-in.** Help: `help help`.

```text
help
help echo
help cd
help -d cd
```

The `help` command is a Bash built-in that shows help for other built-ins (like `cd`, `echo` and `type`). Use it when `man` has nothing to say, which happens because built-ins are not separate programs and often have no man page of their own.

> **Note:** Running `help` alone lists every built-in. Use `help -d NAME` for a one-line description. For external programs (like `ls`), use `man` or try `ls --help` instead.

## `info`

```text
info
info ls
info coreutils
info --usage ls
```

The `info` command reads GNU Info manuals, which are longer and more structured than man pages. They are split into linked nodes you can navigate, much like web pages. It is mostly useful for GNU tools such as `coreutils`, `bash` and `sed`.

> **Note:** Basic keys: `n` next node, `p` previous node, `u` up a level, `Enter` follow a link, `/` search, `q` quit. If a tool has no info page, `info` usually falls back to showing its man page. For an opinion on whether `info`, `man` and `help` are still worth learning, see the [FAQ](faq.md#do-man-help-and-info-still-matter).

## `more`

```text
more file.txt
more /etc/passwd
```

The `more` command shows a file one screen at a time. It is the original pager and is on nearly every Unix and Linux system, including stripped-down ones where `less` is missing. Learn it because sometimes it is the only pager you have.

> **Note:** Keys: `Space` next page, `Enter` next line, `/pattern` search forward, `q` quit. Going backward is limited or missing depending on the version, and many versions quit by themselves at the end of the file.

## `less`

```text
less file.txt
less /etc/passwd
less +F /var/log/syslog
```

The `less` command does the same job as `more` but better, and the name is a joke: "less is more." Use it whenever it is available.

> **Note:** Keys: `Space` or `f` forward, `b` back, arrow keys and `PageUp`/`PageDown` also work, `/pattern` search forward, `?pattern` search backward, `n`/`N` next and previous match, `g`/`G` top and bottom, `F` follow a growing file (`Ctrl-C` to stop), `q` quit.

### `more` Versus `less`

| | `more` | `less` |
|---|---|---|
| Scroll back | Limited or missing | Yes |
| Search | Forward only | Forward and backward, with `n`/`N` |
| Large files | May read the whole file first | Starts at once |
| At end of file | Often quits | Stays open until `q` |
| Availability | Nearly everywhere | Almost everywhere, sometimes missing on minimal systems |

Try `less` first, and fall back to `more` if it says `command not found`. Both quit with `q` and advance a page with `Space`.

## `cat`

```text
cat file.txt
cat file1.txt file2.txt
cat -n file.txt
cat /etc/os-release
```

The `cat` command prints files to the screen. The name comes from "concatenate" because it joins files one after another and writes the result to standard output. With no file, it copies standard input to standard output.

> **Note:** Use `cat` for short files. For long ones use `less`, so the text doesn't scroll past you. `cat -n` numbers the lines. With no file name, `cat` copies what you type to the screen until you press `Ctrl-D`. That becomes useful once you can redirect, which is covered right below under [Redirection and Pipelines](#redirection-and-pipelines) in the `cat` entry.

### Related: `tac` and `bat`

```text
tac file.txt
bat file.txt
```

- **`tac`** is `cat` spelled backwards, and it does the same thing backwards: it prints the lines of a file in reverse order, last line first. It is handy for reading logs newest-first, as in `tac /var/log/syslog`. It is part of GNU coreutils, so it is on most Linux systems, but often missing on macOS.
- **`bat`** is a nicer `cat` with syntax highlighting, line numbers and automatic paging. It is not installed by default, so learn `cat` first. On Debian and Ubuntu the package is `bat` but the command is `batcat`. When its output goes to a pipe or file it acts like plain `cat`.

### Redirection and Pipelines

Every command reads input from somewhere and writes output to somewhere. By default it reads from the keyboard and writes to the terminal. **Redirection** changes that, so a command can read from a file, write to a file, or hand its output to another command.

#### File Descriptors

A file descriptor is a small number a process uses to refer to something it has open. Three are set up for every program:

| FD | Name | Default | Redirect |
|---|---|---|---|
| 0 | stdin | Keyboard | `<` |
| 1 | stdout | Terminal | `>` or `>>` |
| 2 | stderr | Terminal | `2>` or `2>>` |

`cat` reads from stdin (0) and writes to stdout (1), and it reports errors on stderr (2). It does not care whether those are a terminal, a file or a pipe, and that is why redirection works. Numbers 3 and up are free for your own use.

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

To make a file to try these on, run `cat > a.txt`, type a line or two, and press `Ctrl-D`. With no file name, `cat` reads what you type, and the `>` sends it into `a.txt`.

> **Note:** `>` replaces the file without asking. `cat a.txt > a.txt` empties it before `cat` reads anything. Order matters with `2>&1`: put it after `> file`.

#### Pipes

A **pipe**, `|`, connects the standard output of one command to the standard input of the next, with no file in between:

```text
cat /etc/passwd | less
cat /etc/passwd | more
```

Here `cat` writes the file to stdout, and `less` reads it from stdin. Each side of a pipe runs in its own subshell (a separate copy of the shell, explained under [Command Substitution](#command-substitution) in the `echo` entry), so a pipe cannot change variables in your shell. Many commands read only their arguments and never read stdin, so a pipe does nothing for them. `xargs`, covered after `printf`, bridges that gap. To pipe the output of several commands together, such as `(a; b) | c`, see [Grouping Commands](#grouping-commands) under `bash`.

#### Here Strings (`<<<`)

A **here string** feeds a string straight into a command's standard input, with no file and no pipe. Think of it as `<` for text you have in your hand instead of in a file.

```text
cat <<< "hi there"
cat <<< "$name"
cat <<< "hello $name"
cat <<< 'no $expansion here'
```

- **The word after `<<<` is expanded** like an ordinary argument. Variables and `$(command)` work inside double quotes, as in `cat <<< "hello $name"`, and single quotes keep the text literal. Variables are explained under [Variables](#variables) in the `echo` entry, which comes next.
- **A newline is added at the end.** `cat <<< "abc"` prints `abc` and then a newline, just as if you had written `echo abc | cat`.
- **It replaces `echo ... |`.** `echo "$text" | cat` and `cat <<< "$text"` give the same answer, but the here string avoids the pipe and the extra subshell, and it keeps `echo`'s option problems (`-n`, `-e`) away from your data.
- **Not a file name.** Unlike `<(command)`, it goes into stdin and never appears as a path, so it only works for commands that read stdin.

When we reach reading input and loops, here strings matter more. A pipe puts the loop in a subshell, so it loses the variables it sets, and a here string does not.

> **Warning:** A here string (`<<<`, three) is **not** a here document (`<<`, two). They look alike and both end up on stdin, but they are different features with different rules. The next section covers the here document and puts the two side by side.

#### Here Documents (`<<`)

A **here document** sends a whole **block of text** into a command's standard input. You pick a made-up word as the delimiter. The shell reads the lines that follow, up to a line that contains only that word, and hands them to the command on stdin.

```text
cat <<EOF
Hello, $USER.
You are in $PWD.
EOF
```

The delimiter (`EOF` is just the usual choice) can be any word, and it must appear **alone on its own line**, with nothing before or after it. The lines in between are the text.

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

In short: `<<<` takes the string right in front of it, and `<<` takes the lines that come after. Mixing them up is a common mistake. `cat <<< EOF` prints the word `EOF`, and `cat << "hi"` waits forever for a line that says `hi`.

##### Stripping Leading Tabs with `<<-`

Indented code makes the closing delimiter hard to place, since it must be alone on its line. Add a dash, `<<-`, and the shell removes **leading tab characters** from every line of the text and from the delimiter line, so you can indent a here document inside a function or loop:

```bash
if true; then
	cat <<-EOF
		Indented with tabs.
		Still prints flush left.
	EOF
fi
```

- **Only tabs are removed, never spaces.** If your editor turns the Tab key into spaces, `<<-` will not help, and the closing `EOF` will not be recognized. The text then keeps its spaces, and the shell keeps waiting for the delimiter.
- **It removes tabs from all lines,** including extra levels of indentation. `\t\tdeeper` prints as `deeper`.
- **A plain `<<` keeps everything,** and its delimiter has to start in the very first column.

> **Warning:** Indent with **tabs**, not spaces, in your shell scripts. `<<-` only strips tabs, so a space-indented here document breaks. ShellCheck reports `SC1040: When using <<-, you can only indent with tabs`, and `shfmt` fails with `unclosed here-document`. The formatter `shfmt` also indents with tabs by default, so tabs keep your scripts consistent with the usual tools.
>
> Writing whole scripts is outside this cheat sheet, but it is worth knowing now, because it is the first place the difference bites. Set your editor to insert a real tab character for shell files.

##### Quoting the Delimiter Turns off Expansion

```text
cat <<EOF       # variables and $(commands) are expanded
cat <<'EOF'     # nothing is expanded: text is literal
cat <<"EOF"     # same as single quotes
```

With `<<EOF`, `$USER` and `$PWD` in the text are replaced, just as in double quotes. (They are variables, covered under [Variables](#variables) in the `echo` entry.) With `<<'EOF'`, they stay exactly as typed, which is what you want when writing a script or config that has its own `$` signs. A here string works differently, since its quoting is on the text itself.

> **Note:** Use a here string for one value you already have, and a here document for a block of text you are typing. A here document is the usual way to write a multi-line file: `cat > notes.txt <<EOF`, then the lines, then `EOF`.

#### Clobbering and Noclobber

To clobber a file is to overwrite it. By default `>` clobbers silently, which is how `cat a.txt > a.txt` empties a file.

```text
set -o noclobber      # same as set -C: > refuses to overwrite an existing file
cmd > out.txt         # error if out.txt exists: cannot overwrite existing file
cmd >| out.txt        # >| overrides noclobber for this one command
cmd >> out.txt        # appending still works
set +o noclobber      # turn it back off
```

> **Note:** `noclobber` is **off by default**, so `>` overwrites unless you turn it on. It only protects against `>`. It does not stop other commands that copy, move or delete files from overwriting them, and it does not stop you from appending the wrong thing with `>>`.

To make it permanent you would put `set -o noclobber` in your `~/.bashrc`, the file Bash reads each time you start an interactive shell. We are not ready to do that in this cheat sheet, because `~/.bashrc` hasn't been covered yet. It is mentioned here only because you might land on this section out of order. Turning it on by default can also break scripts that rely on overwriting, so it is a choice and not a rule.

#### Process Substitution

Process substitution, written `<(command)`, runs a command and gives you a **file name** to read its output from. It is listed with the look-alikes under [Command Substitution](#command-substitution) in the `echo` entry.

```text
cat <(type -t cd)
cat <(type -t cd) <(type -t ls)
cat < <(type -t cd)
```

> **Warning:** `<(command)` is **not** a redirection by itself. It is replaced by a **file name** that leads to the command's output, usually something like `/dev/fd/63`, which is a file descriptor you can open as a file. Once you have met `echo`, you can see the name for yourself: `echo <(true)` just prints `/dev/fd/63`. Nothing is connected to any command's standard input.
>
> That means it works with commands that take a **file name** as an argument, such as `cat <(type -t cd)`. To feed it to a command's **standard input**, you still need your own `<` in front of it:
>
> ```text
> cat < <(type -t cd)     # works: the first < redirects the file name's contents into stdin
> cat <(type -t cd)       # also works, but only because cat accepts a file name
> ```
>
> The two `<` characters are different things: `< <(command)` is a redirection followed by a process substitution. Commands that read only stdin, such as `read` (covered in a later entry), need the `< <(command)` form.

## `echo`

🐚 **Bash built-in.** Help: `help echo`.

```text
echo hello
echo "hello   world"
echo -n "no newline"
echo "$HOME"
echo "$PWD"
```

The `echo` command prints its arguments to standard output, separated by single spaces, followed by a newline. It is how you show a message or look at what a variable holds.

> **Note:** `echo` is a Bash built-in (see `help echo`), and there is also a separate `/bin/echo` program. Their options differ between shells and systems, and a value that looks like an option (such as `-n` or `-e`) is eaten. For anything exact or unpredictable, use `printf`, which comes next.

### Variables

A variable is a named place to keep a value. Set one with `NAME=value`, and read it by putting a `$` in front of the name.

```text
name=rob              # set (no spaces around the =)
echo $name            # rob
echo "Hello, $name"   # Hello, rob
echo 'Hello, $name'   # Hello, $name (single quotes do not expand)
echo "${name}ish"     # robish (braces mark where the name ends)
name=                 # set to empty
unset name            # remove it
```

- **No spaces around `=`.** `name = rob` tries to run a command called `name`.
- **Quote your expansions.** Write `"$name"`, because an unquoted value with spaces or `*` gets split and expanded. Double quotes expand variables, and single quotes do not. See [Quoting](#quoting) below.
- **Names are case sensitive.** By convention, the variables the shell sets for you are `UPPERCASE` and your own are `lowercase`.
- **Command substitution.** `$(cmd)` replaces itself with the output of `cmd`, as in `kind=$(type -t cd)` or `echo "ls is a $(type -t ls)"`. See [Command Substitution](#command-substitution) for more.

#### Assigning a Variable

**Assigning** means giving a variable a value. The form is always `NAME=value`, with the name on the left, an equals sign, and the value on the right, all without spaces:

```text
name=rob                       # a word
greeting="Hello, Rob Smith"    # quotes keep the spaces in the value
count=5                        # a number (stored as text; see Strings and numbers)
kind=$(type -t cd)             # the output of a command
full="$first $last"            # built from other variables
count=$((count + 1))           # the result of arithmetic
```

- **No spaces around the `=`.** In `name = rob`, Bash sees a command called `name` with two arguments and reports `name: command not found`. In `name= rob`, it runs the command `rob`.
- **Quote values with spaces.** `bad=Rob Smith` does not set `bad` to `Rob Smith`. The shell reads it as the command `Smith` run with `bad=Rob`, and reports `Smith: command not found`. Write `bad="Rob Smith"`.
- **Assigning again replaces the old value.** `name=rob` then `name=$name-smith` leaves `rob-smith`.
- **Several at once.** `a=1 b=2 c=3` sets all three on one line.
- **Append with `+=`.** `msg=a` then `msg+=b` and `msg+=c` gives `abc`. For a number, `+=` still joins text, so use `$(( ))` to add.
- **An empty value is not the same as unset.** `x=` sets `x` to empty, and `unset x` removes it. Reading either with `"$x"` gives an empty string, but the variable only exists in the first case.
- **Reading a variable that was never set** gives an empty string, with no error. A typo in a name quietly becomes nothing.
- **No `$` when assigning.** The `$` is only for reading. Write `name=rob`, not `$name=rob`.

##### Valid Names

A name may use letters, digits and underscores, and it **cannot start with a digit**. Dashes and dots are not allowed:

```text
user_name=rob      # fine
_tmp=1             # fine
count2=5           # fine
2count=5           # command not found: starts with a digit
my-var=5           # command not found: a dash is not allowed
```

##### Where an Assigned Variable Lives

A variable you assign exists in the **current shell** and in nothing else. Programs you start do not see it. How to pass variables on to them is a separate topic, which we'll cover with the `export` command.

#### Strings and Numbers

A string is just text: a sequence of characters such as `hello`, `rob`, or `/home/rob`. Bash really has only one basic type, and it is the string. Every value you put in a variable is stored as text, even when it looks like a number.

```text
name="Rob Smith"      # a string (quotes keep the space in it)
count=5               # still stored as the text "5"
echo "$count"         # 5
```

A number is a whole number (an integer) that you can do math with. Bash treats text as a number only when you ask it to do arithmetic, and it can only do whole-number math:

```text
echo $((2 + 3))       # 5
echo $((count * 2))   # 10
count=$((count + 1))  # add one to count; now 6
echo $((7 / 2))       # 3 (the remainder is dropped, there are no decimals)
echo $((7 % 2))       # 1 (the remainder)
```

- **`$(( ))` is arithmetic.** Inside it you can leave out the `$` on variable names.
- **No decimals.** `$((7 / 2))` is `3`, not `3.5`. For decimals you will need another tool, which a later entry will cover.
- **Text is not a number.** `$((hello + 1))` treats `hello` as an unset variable, which counts as `0`, so you get `1` and no error.
- **Concatenating is just writing side by side.** `greeting="Hello, $name"` builds a longer string, and `"$count$count"` gives `55`, not `10`.

> **Note:** Bash has other types, including arrays and associative arrays (lists and key-value pairs). We are not covering them yet. For now, think of everything as a string, and use `$(( ))` when you need to do math.

#### Variables the Shell Sets for You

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

`PWD` and `OLDPWD` come up again under `pwd` and `cd`, which come later: the shell updates `PWD` every time you `cd`, so `echo "$PWD"` shows the same answer as `pwd`, and `cd -` uses `OLDPWD` to take you back.

### Quoting

`echo` is where most people first get burned by quoting, because the shell rewrites your command line **before** `echo` ever sees it. Spaces split words, `*` turns into filenames, `$` turns into values, and `;` ends the command. Quoting tells the shell to leave something alone. (What the shell hands over is called **arguments**, which is explained under [Arguments](#arguments) in the `printf` entry.)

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
| None | `echo $HOME *` | Variables expand, spaces split words, `*` expands to filenames, special characters act |
| Single quotes | `echo '$HOME *'` | **Nothing** expands. Every character is literal. |
| Double quotes | `echo "$HOME *"` | `$`, `` ` `` and `\` still work, but spaces and `*` stay literal |
| Backslash | `echo \$HOME` | Makes the **next one character** literal |
| ANSI-C | `echo $'a\tb'` | `$'...'` turns `\n` and `\t` into a newline and a tab |

Rules of thumb:

- **Default to double quotes** around anything with a variable: `"$name"`, `"$PWD"`, `"$(type -t cd)"`.
- **Use single quotes** when you want text exactly as typed, such as `'$HOME'`, patterns, and anything with `$` or `!` in it.
- **Quote anything with a space** in a filename or argument, or it becomes two arguments.
- **`echo "a\nb"` does not make a newline.** The backslash stays. Use `echo $'a\nb'`, or better, `printf 'a\nb\n'`.

Characters the shell treats as special when unquoted:

```text
space  tab  *  ?  [ ]  $  `  \  "  '  ;  &  |  <  >  (  )  #  !  ~
```

#### Getting a Quote Mark into the Text

A single quote cannot go inside single quotes, because there is no escape inside them. Pick one of these:

```text
echo "it's"              # double quotes around it
echo 'it'\''s'           # close, escaped quote, reopen
echo $'it\'s'            # ANSI-C allows \'
echo "say \"hi\""        # backslash inside double quotes
echo 'say "hi"'          # or single quotes around double
echo "cost: \$5"         # \$ keeps a dollar sign literal in double quotes
```

#### Errors That Quoting Causes

- **A `>` prompt that will not go away.** `echo don't` opens a single quote that never closes, so Bash waits for more input and shows `>`. Press `Ctrl-C` to cancel, then fix the quote.
- **`event not found`.** In an interactive shell, `!` starts history expansion even inside double quotes: `echo "wow!ok"` fails with `bash: !ok: event not found`. Use single quotes (`'wow!ok'`) or a backslash outside the quotes. This only happens at the prompt, not in scripts.
- **Files with spaces.** `cat my notes.txt` looks for two files. Write `cat "my notes.txt"`.
- **A `*` that turns into filenames.** `echo *` prints the files in the folder. Quote it, as in `echo "*"`, to print the star.
- **Missing closing quote at the end of a script.** Bash reports `unexpected EOF while looking for matching`.

> **Note:** When you are unsure what the shell is going to hand a command, run it through `printf '[%s]\n' ARGS...`, which prints each argument on its own line inside brackets. That shows exactly where the word splits happened.

### Command Substitution

```text
kind=$(type -t cd)
echo "cd is a $kind"
echo "ls is a $(type -t ls)"
```

Command substitution, written `$(command)`, runs a command and **replaces itself with whatever that command prints**. It is how you capture output into a variable or put it in the middle of another command. Note the dollar sign: it is `$(command)`, not `(command)`.

```text
$ echo "ls is a $(type -t ls)"
ls is a file
```

The shell runs `type -t ls` first, swaps the output into the line, and only then runs `echo` with the finished text. This ties directly to arguments: `echo` never sees `$(type -t ls)`. It sees the result as an argument.

- **Quote it.** Write `"$(command)"`. Unquoted, the output is split on spaces and expanded like any other words: `printf '[%s]\n' $(echo "a  b")` gives `[a]` and `[b]`, while `"$(echo "a  b")"` gives `[a  b]`.
- **Trailing newlines are removed.** `x=$(printf 'a\n\n\n')` leaves just `a`. Newlines in the middle stay.
- **It can nest.** Inside `$( )` you can use quotes and more `$( )` without any special escaping: `echo "$(echo "$(echo deep)")"`.
- **Old style: backticks.** `` `command` `` does the same thing, but only use it as a convenience. See [Backticks, the Older Form](#backticks-the-older-form) below.
- **It runs in a subshell.** A **subshell** is a separate copy of the shell that runs the command and then goes away. Changes it makes to variables disappear with it: `n=$(count=5; echo $count)` sets `n` to `5`, but `count` in your shell is unchanged.
- **The exit status** of an assignment like `kind=$(type -t nosuchcmd)` is the exit status of the command inside, so `$?` is `1`.

Do not mix it up with similar-looking syntax:

| Syntax | What it is |
|---|---|
| `$(command)` | Command substitution: the command's output |
| `$((2 + 3))` | Arithmetic: the number `5` (see [Strings and Numbers](#strings-and-numbers) under Variables) |
| `$var` or `${var}` | A variable's value |
| `<(command)` | Process substitution: the output appears as a temporary file name, as in `cat <(type -t cd)`. See [Process Substitution](#process-substitution) under [Redirection and Pipelines](#redirection-and-pipelines) in the `cat` entry |
| `(command)` | Runs the command in a subshell, but substitutes nothing. See [Grouping Commands](#grouping-commands) under `bash` |

> **Note:** Use command substitution when you need the output as a **value**. When you need the output as a **list of arguments** for another command, `xargs` is the other tool, and it is covered right after `printf`.

#### Backticks, the Older Form

Command substitution has an older spelling that puts the command between backtick characters instead of `$( )`:

```text
kind=`type -t cd`
echo "cd is a `type -t cd`"
```

It does the same thing as `$(command)`: it runs the command and replaces itself with the output. You will see it all over older scripts, forum answers and books, so you need to recognize it. For your own writing, treat it as a **convenience** and nothing more. It is a little quicker to type, so it is fine for a short, one-off command at the prompt that has a single level. Use `$(command)` for anything else, mostly because **backticks do not nest**.

- **They do not nest.** The opening mark and the closing mark are the same character, so the shell cannot tell an inner backtick from an outer one. To nest them you have to put a backslash in front of each inner backtick, and more backslashes for each level deeper: `` echo `echo \`echo deep\`` ``. With `$( )` the start and end differ, so nesting just works: `echo "$(echo "$(echo deep)")"`.
- **Backslashes behave differently.** Inside backticks the shell processes backslashes before running the command. `` echo `echo \\n` `` prints `n`, while `echo $(echo \\n)` prints `\n`. This is a classic source of confusing bugs.
- **They are hard to see.** A backtick looks a lot like a single quote in many fonts, so `` `date` `` and `'date'` are easy to mix up, and they mean very different things.
- **They are awkward to write about.** In Markdown, a code span that contains a backtick needs extra backticks around it, which is why examples like the ones above look the way they do.

## `printf`

🐚 **Bash built-in.** Help: `help printf`.

```text
printf 'hello\n'
printf '%s\n' "hello world"
printf '%s is %d years old\n' Rob 30
printf '%5d|%-5d|%05d\n' 42 42 42
printf '%.2f\n' 3.14159
printf -v out '%03d' 7
```

The `printf` command prints text exactly as you describe it. The first argument is a **format**, and the rest are values that fill in the format's placeholders. It is the precise, predictable version of `echo`. Like `echo`, it is a Bash built-in, and a program with the same name exists too.

Unlike `echo`, `printf` adds **no newline** by itself. You have to put `\n` in the format.

| Placeholder | Meaning | Example |
|---|---|---|
| `%s` | a string | `printf '%s\n' hello` |
| `%d` | a whole number | `printf '%d\n' 42` |
| `%f` | a decimal number | `printf '%.2f\n' 3.14159` prints `3.14` |
| `%x` / `%o` | hexadecimal / octal | `printf '%x\n' 255` prints `ff` |
| `%q` | quoted so the shell can reuse it | `printf '%q\n' 'a b'` prints `a\ b` |
| `%%` | a literal percent sign | `printf '100%%\n'` |

- **Widths and padding.** `%5d` pads to 5 wide, `%-5d` pads on the right, and `%05d` pads with zeros.
- **Reuses the format.** If there are more values than placeholders, the format repeats: `printf '%s\n' a b c` prints three lines. This is a handy way to print one item per line.
- **Escapes.** `\n` is a newline, `\t` is a tab, and `\\` is a backslash.
- **`-v NAME`** stores the result in a variable instead of printing it, which is a Bash feature: `printf -v out '%03d' 7` sets `out` to `007`.
- **Decimals work here.** Bash's own `$(( ))` math has no decimals, but `printf` can format them. It cannot calculate with them.
- **Bad numbers.** `printf '%d\n' abc` prints an error, returns a non-zero exit status, and uses `0`.

### Arguments

Everything you type after a command's name is an **argument**. When you press `Enter`, the shell splits the line into **words**, using spaces and tabs as the dividers. The first word is the command, and every word after it is an argument handed to that command.

```text
help -d cd           # 2 arguments: -d and cd
cat a.txt b.txt      # 2 arguments: two files
echo                 # 0 arguments: prints an empty line
echo "a b"           # 1 argument: a b
echo a b             # 2 arguments: a and b
```

`printf` is the best place to see why this matters, because **what it does depends on how many arguments it gets**. `echo` does not care: it prints however many arguments arrive, joined by single spaces. `printf` treats the first argument as the format and the rest as values for the format's placeholders:

```text
printf '%s %s\n' a          # "a " (a missing value becomes empty)
printf '%d\n'               # 0 (a missing number becomes 0)
printf '%s-%s\n' a b c d    # a-b, then c-d (the format repeats)
```

- **Too few values:** the placeholders with nothing to fill them print as empty text, or `0` for numbers.
- **Too many values:** the format is used again from the start until the values run out.
- **A different count means different output**, so the number of arguments is part of the command's behavior, not just its input.

#### Parameters and Arguments

People often mix up these two words, but they are different sides of the same thing:

- A **parameter** is a named slot that says "a value is expected here." It belongs to the command (or function) and is part of how it was written. It describes what the command can receive.
- An **argument** is the actual value you put into that slot when you run the command.

Think of a parameter as a blank on a form, and the argument as what you write in the blank. For example, `cat` has a parameter for "the file to read". `cat notes.txt` supplies `notes.txt` as the argument that fills it. In `printf`, each placeholder like `%s` is a parameter, and the values you give are the arguments that fill them.

In your own scripts and functions, which come in later entries, the parameters are the positional names `$1`, `$2` and so on, and the arguments are whatever the caller types.

`man` pages and `--help` list a command's parameters (often shown as `FILE` or `NAME` in capitals). You supply the arguments.

#### More About Arguments

- **Options and flags are arguments too.** The command decides what a dash word means, not the shell, as explained under [Arguments, Options and Flags](#arguments-options-and-flags) in the `type` entry. That is how `echo -n` is "an option", and why `echo "-n"` swallows your text: the argument looks like an option.
- **The shell does the splitting, not the command.** By the time a command runs, it has only the list of arguments. It cannot tell how many spaces you typed, or whether you used quotes.
- **Scripts and functions get arguments the same way.** Inside them, `$1` is the first argument, `$2` the second, `$#` is how many there are, and `"$@"` is all of them. We will use these when we reach scripts.

To see the arguments a command really receives, print them one per line in brackets:

```text
printf '[%s]\n' a   b "c d"
[a]
[b]
[c d]
```

Three words went in, but the quotes made `c d` a single argument. Controlling where one argument ends and the next begins is exactly what quoting is for. See [Quoting](#quoting) below.

### Why Prefer `printf` to `echo`

`echo` guesses. A value like `-n` or `-e` is taken as an option, and whether `\n` is expanded depends on the shell and the system. `printf` does what the format says every time:

```text
echo "-n"             # prints nothing: -n is taken as an option
printf '%s\n' "-n"    # prints -n
```

Put the data in a `%s` placeholder and never in the format itself. A format with `%` or `\` in your data breaks. `printf "$line"` is a bug, and `printf '%s\n' "$line"` is correct. Variables such as `$line` are explained under [Variables](#variables) in the `echo` entry.

> **Note:** Use `echo` for quick messages you type yourself. Use `printf` whenever the text comes from a variable or a file, or when you need padding, numbers or exact control of the newline.

## `xargs`

```text
printf '%s\n' a b c | xargs echo
printf '%s\n' a b c | xargs -n 1 echo
printf '%s\n' a b c | xargs -I {} echo "item: {}"
printf '%s\0' a "b c" | xargs -0 printf '[%s]\n'
```

The `xargs` command turns **input** into **arguments**. It reads words from standard input, then runs another command with those words as its arguments. This is the missing link when a command only takes arguments, but your data is coming down a pipe.

A pipe sends text to a command's stdin, and many commands (`echo`, `ls`, `printf`) never read stdin at all. They only look at their arguments. `xargs` bridges the gap:

```text
printf '%s\n' a b c | echo        # prints an empty line: echo ignores stdin
printf '%s\n' a b c | xargs echo  # a b c: the words became arguments
```

With no command, `xargs` defaults to `echo`.

> **Note:** The pipe (`|`) that feeds `xargs` is a kind of redirection: it connects one command's standard output to the next command's standard input. For the details, see [File descriptors](#file-descriptors) and [Pipes](#pipes) under [Redirection and Pipelines](#redirection-and-pipelines). A pipe sends text to **stdin**, and `xargs` is what turns that stdin into **arguments**.

| Option | What it does |
|---|---|
| `-n 1` | Give the command at most 1 argument per run, so it runs once per word |
| `-I {}` | Run once per input line, putting the line wherever `{}` appears |
| `-0` | Input is separated by null bytes instead of whitespace, which is safe for any filename |
| `-r` | Do nothing if the input is empty (GNU; see below) |
| `-P 4` | Run up to 4 commands at the same time |
| `-p` | Ask before each run |

- **Splitting is by whitespace and quotes.** `printf '%s\n' a "b c" | xargs printf '[%s]\n'` gives `[a]`, `[b]`, `[c]`, because `b c` was split in two. This is the same word splitting the shell does, so filenames with spaces break it.
- **Use `-0` when names can hold spaces.** `printf '%s\0' a "b c" | xargs -0 printf '[%s]\n'` keeps `b c` as one argument, because `printf '%s\0'` ends each item with a null byte and `-0` splits on those. Programs that list files can produce null-separated output too, and later entries cover them.
- **Empty input still runs the command once.** `xargs echo none < /dev/null` prints `none`. With GNU `xargs`, `-r` stops that, which matters for destructive commands.
- **It batches.** Given thousands of words, `xargs` splits them into several runs to stay under the system limit on argument length. That is a reason to use it instead of `$(...)` for very long lists.
- **Parallel work.** `-P` is an easy way to run jobs side by side, but the output order is not guaranteed.

> **Note:** `xargs` is a program, not a built-in, so `man xargs` has the details. Options such as `-r` and `-0` differ slightly between GNU and BSD or macOS versions.

## `pwd`

🐚 **Bash built-in.** Help: `help pwd`.

```text
pwd
pwd -L
pwd -P
echo "$PWD"
dir=$(pwd)
```

The `pwd` command prints the full path of the directory you are in, its **p**rint **w**orking **d**irectory. Every relative path you type, like `notes.txt` or `../src`, is worked out from this location. It is the first command to run when you are lost in a shell, especially on a machine where the prompt does not show where you are.

```text
$ pwd
/home/rob/repos
```

It prints the **absolute** path, starting from `/`, with nothing abbreviated. Your prompt may show only a short form like `~/repos`, but `pwd` always shows the whole thing.

### The PWD Variable

Bash keeps the same value in the `PWD` variable (see [Variables the Shell Sets for You](#variables-the-shell-sets-for-you) under Variables). The shell updates it every time you `cd`, so these give the same answer:

```text
pwd
echo "$PWD"
```

- **`$PWD` is faster** because it just reads a variable instead of running a command, and it works inside a quoted string: `echo "You are in $PWD"`.
- **`$OLDPWD`** holds the directory you were in before the last `cd`. That is what `cd -` uses to take you back.
- **Command substitution** captures the output into a variable: `dir=$(pwd)`. See [Command Substitution](#command-substitution).
- **Always quote it:** `"$PWD"`, because a path with a space in it would otherwise split into two arguments.

### Logical and Physical Paths

If you reached a directory through a symbolic link (a shortcut), there are two correct answers:

```text
$ cd link              # link is a symlink to real
$ pwd -L
/tmp/work/link
$ pwd -P
/tmp/work/real
```

- **`-L` (logical)** shows the path the way you typed it to get there, including the link. This is the default in Bash.
- **`-P` (physical)** shows the real path with every symlink resolved.

They differ only when a symlink is involved. Use `-P` when you need to know where you really are on disk.

### Built-in and Program

> **Note:** In Bash, `pwd` is a built-in, so use `help pwd` for its documentation. There is also a separate program, `/bin/pwd`, which is what `man pwd` shows. `type -a pwd` lists both. The GNU program defaults to the physical path (like `pwd -P`) while the built-in defaults to the logical one, so through a symlink the two can print different answers.

## `cd`

🐚 **Bash built-in.** Help: `help cd`.

```text
cd /etc
cd ..
cd -
cd ~
cd
```

The `cd` command (**c**hange **d**irectory) moves you to another directory. It is the partner of `pwd`: `pwd` tells you where you are, and `cd` changes it. After a `cd`, every relative path you type is worked out from the new place.

```text
$ pwd
/home/rob
$ cd repos
$ pwd
/home/rob/repos
```

`cd` prints nothing when it works, and prints an error when it cannot move, such as `cd: /nonexistent: No such file or directory` with a non-zero exit status.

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

Every successful `cd` shifts the old `PWD` into `OLDPWD` and puts the new place in `PWD`. That is all `cd` really does, besides asking the system to change the process's directory. It is also why `$PWD` and `pwd` agree.

### Special Directory Names

Some names always mean something, no matter where you are:

| Name | Meaning | Example |
|---|---|---|
| `.` | The current directory | `cd .` stays where you are |
| `..` | The **parent** directory, one level up | `cd ..` |
| `../..` | Two levels up (chain them) | `cd ../..` |
| `/` | The root, the top of everything | `cd /` |
| `~` | Your **home** directory | `cd ~` |
| `~/dir` | A directory inside your home | `cd ~/repos` |
| `-` | The **previous** directory (`OLDPWD`) | `cd -` |

#### `..` Is the Parent

Every directory contains a hidden entry named `..` that points to the directory above it, so `cd ..` goes up one level. You can chain them, and mix them with names:

```text
cd ..               # up one level
cd ../..            # up two levels
cd ../sibling       # up one, then down into a sibling directory
```

At the top, `/..` is just `/`, so you cannot go higher than the root.

#### `.` Is Here

`.` means the current directory. `cd .` does nothing useful, but `.` is handy in other commands, such as `ls .`, and it makes a relative path explicit, as in `./script.sh`.

#### `-` Is Back

`cd -` takes you back to the directory you were in before, which is whatever `OLDPWD` holds. It also **prints** the directory it moved to, so you can see where you landed:

```text
$ cd /usr
$ cd /tmp
$ cd -
/usr
$ cd -
/tmp
```

Running `cd -` twice puts you back where you started, so it flips between two places. That makes it a quick way to bounce between two directories. It remembers only **one** previous directory, not a history of them.

#### `~` Is Home

The shell expands a `~` at the start of a word to your home directory, the path stored in the `HOME` variable. So `cd ~` and `cd "$HOME"` go to the same place. `~/repos` means a directory called `repos` inside your home. The tilde is expanded by the shell, before `cd` runs, so it does nothing inside quotes: `cd "~"` looks for a directory literally named `~`.

> **Note:** `cd` with **no arguments** is the same as `cd ~`: it takes you home. That is the quickest way to get back to a known place when you are lost. If `HOME` is not set, `cd` fails with `cd: HOME not set`.

### Built-In, and Why It Must Be

> **Note:** `cd` is a built-in (see `help cd`), and `man cd` finds nothing, as we saw under `type`. It has to be a built-in. A program runs in a separate process, and a process can only change **its own** directory, so a separate `cd` program would change its own location and exit, leaving your shell where it was. For the same reason, `$(cd /usr; pwd)` changes nothing in your shell. The `cd` happens inside a subshell (a separate copy of the shell, explained under [Command Substitution](#command-substitution)), and your `PWD` stays the same.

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

The `ls` command **l**i**s**ts what is in a directory. With no arguments it lists the current directory (the one `pwd` shows). With arguments, it lists those directories, or shows just the names of the files you give it.

```text
$ ls
a.txt  b.txt  dir  link
$ ls /etc
$ ls dir
sub
```

It is a program (see `man ls`), and `type ls` shows where it lives. Your interactive shell may also wrap it in an alias that adds colors. `type ls` tells you.

### Hidden Files

Names that start with a dot, like `.bashrc` or `.git`, are **hidden**, and `ls` skips them by default.

```text
ls -a       # all: includes hidden files, plus . and ..
ls -A       # almost all: hidden files, but not . and ..
```

The dot only affects how `ls` and the shell's `*` treat the name. It is a normal file in every other way.

- **It is a naming convention, not protection.** Anyone can read a hidden file, and you can open it, edit it or delete it like any other. Hiding only keeps your listings tidy.
- **They are called dotfiles.** Programs keep per-user settings in them, usually in your home directory: `.bashrc` for Bash, `.ssh` for SSH keys, `.gitconfig` for Git. Your home directory has many that `ls` alone never shows, so run `ls -a ~` to see them.
- **`.` and `..` are real entries in every directory.** They are the current directory and its parent, which is why `ls -a` lists them and why `cd ..` works (see `cd`).
- **`*` does not match dotfiles.** Pattern `*` skips names that start with a dot, so `echo *` leaves out `.hidden`. To match them, write the dot yourself: `.*`.
- **`.*` may also match `.` and `..`.** Recent Bash (5.2 and later) leaves those two out, but older versions and some other shells include them, so a command that deletes everything matching `.*` can reach up into the parent directory. Be careful with `.*`, and prefer naming the files you mean.

### The Long Listing

`ls -l` shows one file per line with its details:

```text
$ ls -l
-rw-r--r-- 1 rob rob  3 Dec 26 13:16 a.txt
drwxr-xr-x 3 rob rob 60 Dec 26 13:16 dir
lrwxrwxrwx 1 rob rob  5 Dec 26 13:16 link -> a.txt
```

From left to right: the **type and permissions**, the link count, the **owner**, the **group**, the **size** in bytes, the **modified time**, and the **name**.

- **The first character is the type.** `-` is a regular file, `d` is a directory, and `l` is a symbolic link, which also shows `-> target`.
- **The next nine are permissions,** in three groups of `rwx` for the owner, the group and everyone else. Permissions get their own entry later.
- **`-h`** makes sizes human-readable (`4K`, `2M`) instead of raw bytes. Use `-lh` together.

### Common Options

| Option | What it does |
|---|---|
| `-l` | Long listing, one per line with details |
| `-a` / `-A` | Include hidden files (`-a` also shows `.` and `..`) |
| `-h` | Human-readable sizes, with `-l` |
| `-t` | Sort by modified time, newest first |
| `-S` | Sort by size, largest first |
| `-r` | Reverse the sort order |
| `-1` | One name per line |
| `-d` | Show the directory itself, not its contents |
| `-R` | Recurse into every sub-directory |
| `-F` | Add a marker: `/` for directories, `@` for links, `*` for programs |
| `-i` | Show the inode number of each file |

Options combine into one word, so `ls -lAh` means `-l -A -h`. A common pair is `ls -lt`, which puts the most recently changed file first, and `ls -ltr`, which reverses it so the newest is at the bottom, just above your prompt.

- **`ls -ld dir`** is how you see the details of a directory itself. `ls -l dir` would list what is inside it, and `-d` stops that.
- **`ls -i`** shows each file's **inode number**. An inode is the filesystem's record for a file: its type, owner, permissions, size and where its data lives. It does not hold the name. A directory is a list that maps names to inode numbers, so one file can have several names. Two names with the same inode number are hard links to the same file.

### The Shell and `ls`

The shell, not `ls`, expands patterns like `*`. By the time `ls` runs, `ls *.txt` has become `ls a.txt b.txt "c d.txt"`, a list of arguments. See [Arguments](#arguments) under `printf`.

```text
ls *.txt          # every file ending in .txt
ls ~              # your home directory
ls -l /etc/h*     # long listing of everything in /etc starting with h
```

If nothing matches a pattern, the shell passes it through as written and `ls` complains: `ls: cannot access 'nofile': No such file or directory`, and exits with a non-zero status (`2` here).

When its output goes into a pipe or a file, `ls` prints **one name per line** with no columns, so it is easy to hand to other commands. Pipes are covered under [Redirection and Pipelines](#redirection-and-pipelines) in the `cat` entry.

> **Warning:** Do not use the output of `ls` as input to a script or to `xargs`. A name with a space, as in `c d.txt`, gets split into two words, and names can even contain a newline. To work with a list of files, let the shell expand a pattern such as `*.txt` and hand the names over as arguments. Later entries cover safe ways to loop over files.

## `bash`

```text
bash --version
bash -c 'echo hello; pwd'
bash hello.sh
bash hello.sh a "b c"
```

The `bash` command is the shell itself, the program that reads the commands you type, runs them, and gives you a prompt. Everything in this cheat sheet so far has been typed into a `bash` that was already running. Running `bash` yourself lets you start a new shell, run a single command line from a string, or run a file full of commands.

This is the last entry on purpose. It is where **one-line scripting** comes together, and it grows each time a new entry introduces something it uses. Right now it covers what the earlier entries make possible. More will be added at the end of the list.

### What `bash` Builds On

Each idea below was introduced earlier, and this entry is where they are combined:

| Idea | Where it was introduced |
|---|---|
| Words on the command line are arguments | [Arguments](#arguments) under `printf` |
| Quotes keep words together | [Quoting](#quoting) under `echo` |
| Variables and `$(...)` | [Variables](#variables) and [Command Substitution](#command-substitution) under `echo` |
| Sending output to files, other commands and back | [Redirection and Pipelines](#redirection-and-pipelines) under `cat` |
| Turning piped data into arguments | [`xargs`](#xargs) |

### Running a Command String

`bash -c` runs a command line given as a string, then exits. The string should be in **single quotes**, so the calling shell does not expand it first:

```text
bash -c 'echo hello; pwd'
```

The new `bash` is a separate process, so it starts with its own copy of the shell's state. A `cd` inside it does not move your shell, which is the same reason `cd` has to be a built-in (see [Built-In, and Why It Must Be](#built-in-and-why-it-must-be)):

```text
bash -c 'cd /usr; pwd'    # prints /usr
pwd                       # still where you were
```

### Arguments After the String

Words after the string become the arguments of that one-line script. The **first** one is `$0`, the script's name, and the rest are `$1`, `$2` and so on:

```text
bash -c 'echo "[$0] [$1] [$2]"' name one "two words"
```

That prints `[name] [one] [two words]`. The quotes around `two words` keep it as one argument, exactly as in [Arguments](#arguments). Because the first word is taken as `$0`, `bash -c 'echo "$#"' a b c` prints `2`, not `3`. Many people put a throwaway word such as `_` first so that `$1` is really the first argument.

### Running a File

`bash` followed by a file name runs the commands in that file. Arguments after the file name arrive as `$1`, `$2` and so on, the same as above:

```text
echo 'echo "$1 and $2"' > args.sh
bash args.sh a "b c"
```

The first line uses a redirect to create the file, as in [Redirection Operators](#redirection-operators), and the second prints `a and b c`. Add `-n` to check a file for syntax errors without running it: `bash -n args.sh`.

### Chaining on One Line

Several commands can share a line, joined by an operator that says when the next one runs:

- **`;`** runs the next command no matter what: `echo a; echo b`
- **`&&`** runs the next command only if the last one **succeeded**: `type cd && echo found`
- **`||`** runs the next command only if the last one **failed**: `type nosuchcmd 2> /dev/null || echo missing`

Success and failure come from the **exit status**: `0` means success and anything else means failure. The special variable `$?` holds the status of the last command (see [Variables the Shell Sets for You](#variables-the-shell-sets-for-you)):

```text
type nosuchcmd > /dev/null 2>&1
echo "$?"     # 1
bash -c 'exit 3'
echo "$?"     # 3
```

By default `bash` keeps going after a failure. In `bash -c 'echo a; false; echo b'` both `a` and `b` are printed. Use `&&` between commands when each step depends on the one before.

### Grouping Commands

Commands joined with `;` can be treated as one unit by putting them in a **group**. A group matters most when you want to pipe or redirect the output of several commands together:

```text
(type -t cd; type -t ls) | cat -n
(type -t cd; type -t ls) > out.txt
{ type -t cd; type -t ls; } | cat -n
```

Without the group, the pipe only applies to the **last** command, because a pipe binds more tightly than `;`:

```text
type -t cd; type -t ls | cat -n
```

That prints `builtin` with no number, because only the output of `type -t ls` goes through `cat -n`, and it comes out as line `1`. With the parentheses, both outputs go through it together and come out as lines `1` and `2`.

There are two kinds of group, and they differ in where the commands run:

- **`( ... )` runs in a subshell.** A subshell is a separate copy of the shell (see [Command Substitution](#command-substitution)), so changes made inside, such as `cd` or a variable assignment, disappear when the group ends: `(cd /usr; pwd)` prints `/usr`, and your shell stays where it was.
- **`{ ...; }` runs in your current shell.** Changes inside it stick. It is picky about spacing: there must be a space after the `{`, and the last command must end with a `;` or a newline before the `}`. Leaving out the `;` is a syntax error.

Use parentheses when you want the isolation, and braces when you want to keep what the group does. Either one works with pipes and redirection, as in [Redirection and Pipelines](#redirection-and-pipelines).

> **Note:** This entry is unfinished by design. Entries that come later will add to it as they use more of what `bash` can do, such as loops and reading input one line at a time.

## License

This cheat sheet is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International license](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). The full text is in [LICENSE](LICENSE).

You are free to copy, share, remix and build on it, for any purpose, including commercial use, as long as you:

- **Give credit.** Name the work and its author, link to the license, and say if you made changes. For example: "Linux Command Cheat Sheet by rwxrob, <https://github.com/rwxrob/linux-command-cheat-sheet>, CC BY-SA 4.0."
- **Share alike.** If you remix or build on it, share your version under the same license.

The commands and examples in it are meant to be typed, copied and used, and the same terms apply to them.
