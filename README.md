# Linux Command Cheat Sheet

This is my live command cheat sheet that I'll use for doing capture the flags and other competitions when I can't remember a command, and I want to use it in the way that I like to use it best. I'm not going to put all the detailed description of the whole options like you would find in the man page because half that stuff I don't use. I just want to use the main thing.

>[!NOTE]
> This is a demo prepared during a live stream on [rwxrob's YouTube channel](https://youtube.com/rwxrob).

>[!NOTE]
> Even though this says Linux, the truth is that these commands are almost identical on Unix with very few exceptions.

## man

```
man man
man ls
man pwd
man info
```

The `man` command provides the primary help system that dates back to the origins of Unix and used to actually be printed out and put on the bookshelf.

>[!NOTE]
>RTFM Read the fancy manual, or alternative is a common term used in the Linux and Unix world when someone has not done the work to understand how something works. Sort of like saying, let me Google that for you.
>
> Most of the time, you won't need to use this command because you can just use your AI agent, but sometimes you might not have it. Unfortunately, the man command is frequently omitted from modern Linux distributions because it takes up too much space for all those man pages unnecessarily. Ubuntu Minimal, for example, does not include it, which many capture the flag and other virtual machine systems will not have on it because it just takes too much space and it's unnecessary. But it's still good to know just in case you don't have access to your agent, even though it's probably largely deprecated.

## help

```
help
help alias
help cd
help -d cd
```

The `help` command is a Bash built-in that shows help for other built-ins (like `cd`, `alias`, and `export`). Use it when `man` has nothing to say, which happens because built-ins are not separate programs and often have no man page of their own.

>[!NOTE]
> Running `help` alone lists every built-in. Use `help -d NAME` for a one-line description. For external programs (like `ls`), use `man` or try `ls --help` instead.
