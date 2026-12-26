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

## info

```
info
info ls
info coreutils
info --usage ls
```

The `info` command reads GNU Info manuals, which are longer and more structured than man pages. They are split into linked nodes you can navigate, much like web pages. It is mostly useful for GNU tools such as `coreutils`, `bash` and `sed`.

>[!NOTE]
> Basic keys: `n` next node, `p` previous node, `u` up a level, `Enter` follow a link, `/` search, `q` quit. If a tool has no info page, `info` usually falls back to showing its man page.

## more

```
more file.txt
ls -l /etc | more
```

The `more` command shows a file one screen at a time. It is the original pager and is on nearly every Unix and Linux system, including stripped-down ones where `less` is missing. Learn it because sometimes it is the only pager you have.

>[!NOTE]
> Keys: `Space` next page, `Enter` next line, `/pattern` search forward, `q` quit. Going backward is limited or missing depending on the version, and many versions quit by themselves at the end of the file.

## less

```
less file.txt
ls -l /etc | less
less +F /var/log/syslog
```

The `less` command does the same job as `more` but better, and the name is a joke: "less is more." Use it whenever it is available.

>[!NOTE]
> Keys: `Space` or `f` forward, `b` back, arrow keys and `PageUp`/`PageDown` also work, `/pattern` search forward, `?pattern` search backward, `n`/`N` next and previous match, `g`/`G` top and bottom, `F` follow a growing file (`Ctrl-C` to stop), `q` quit.

### more vs. less

| | `more` | `less` |
|---|---|---|
| Scroll back | Limited or missing | Yes |
| Search | Forward only | Forward and backward, with `n`/`N` |
| Large files | May read the whole file first | Starts at once |
| At end of file | Often quits | Stays open until `q` |
| Availability | Nearly everywhere | Almost everywhere, sometimes missing on minimal systems |

Try `less` first, and fall back to `more` if it says `command not found`. Both quit with `q` and advance a page with `Space`.

## Do man, help and info still matter?

>[!NOTE]
> This is opinion, not reference.

RTFM (Read The Fine Manual) is mostly outdated advice now. It made sense when the manual was the fastest way to learn a command. Today, reading a long man page to find one flag is slow and backward when an agent can read it for you, explain it and show an example that fits your task.

I still think these commands matter, but for different reasons:

- **They are the source of truth.** An agent can be wrong, out of date or make up a flag. `man`, `help` and `info` describe the exact version installed on this machine. Use them to check what an agent tells you, especially before running anything destructive.
- **They work offline and without an agent.** On a locked-down CTF box, a rescue shell or a minimal server you may have no network, no agent and no permission to install one.
- **Agents read them too.** Good agents run `man` and `--help` to ground their answers. The documentation is now as much for the machine as for you.
- **They teach you what to ask.** Skimming a man page shows you what a tool can do, which makes your questions to an agent much better.

What has changed is how you use them. Don't read a man page cover to cover. Ask the agent first, then spot-check the answer with `man`, `help` or `info`. Of the three, `info` is the least relevant: few people write for it, and most of its content is in `man` or on the web. `man` and `help` are worth knowing, mainly as a fallback and a fact-checker.
