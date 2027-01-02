# Video Coverage

What each video taught, mentioned or promised, so the next video's list can be built in order and without repeating. A planning notebook, not part of the guide, so the site does not publish it.

To get the next list, run `tools/next-list` from the repository root. It reads [learning-order.md](learning-order.md) and the ledger below, and prints the next steps that are not yet taught.

## Statuses

| Status | Meaning |
| --- | --- |
| **taught** | Explained as its own item, with examples. Do not teach it again. |
| **mentioned** | Named or used on screen, but not explained. Teach it properly, and link back to the mention. |
| **promised** | Said out loud that it comes later. It should be in a near video, or the promise is broken. |

An item that is not in the ledger has not come up at all. The ledger lists only what has, so it stays short.

## Videos

| Video | Date | Transcript | Title |
| --- | --- | --- | --- |
| 1 | 2026-12-26 | `YT8ga8vx_qxwg` | Linux Command Line Field Guide (Cheat Sheet): Make Your Own with an AI Agent |
| 2 | 2027-01-01 | `YTJhr_cF4ww08` | Move, Copy and Remove Files, Then Sort, Count and grep |

The transcripts are in the `videos` repository, under `data/`.

## The Ledger

Use one row for each item. The first cell holds the names in backticks, or plain words for an idea with no command. `tools/next-list` reads the first three columns.

| Item | Status | Video | Note |
| --- | --- | --- | --- |
| `type`, `man`, `help`, `info` | taught | 1 | |
| `more`, `less`, `cat` | taught | 1 | |
| `echo`, `printf`, `xargs` | taught | 1 | |
| `pwd`, `cd`, `ls`, `bash` | taught | 1 | `bash -c` is in the entry. |
| redirection and pipelines | taught | 1 | Under `cat`. Includes here documents, clobbering and file descriptors. |
| variables, quoting, command substitution, arguments | taught | 1 | Under `echo` and `printf`. |
| `tac`, `bat` | mentioned | 1 | A section in the `cat` entry, and a chapter of video 1. |
| `which` | mentioned | 1 | A note in the `type` entry. |
| `alias` | mentioned | 1 | Used as the example for `help alias`, and explained as a kind of command under `type`. The command itself is not taught. |
| `export` | promised | 1 | "We'll do that when we cover the export command." |
| `vim` | promised | 1 | "Similar to vim, which we're eventually going to" cover. |
| `git` | mentioned | 1 | The repository was made on screen. It is not taught. |
| `ln` | mentioned | 1 | Said in passing: "Was it ln?" |
| `tee` | taught | 2 | The first item of video 2, as a catch-up after `more` and `less`. |
| `tree` | taught | 2 | |
| `mkdir`, `touch`, `seq` | taught | 2 | `mkdir -p`. Brace ranges under `touch`. |
| `mv`, `cp`, `rm` | taught | 2 | `rm -rf`, and the tiny `trash` script. |
| `file` | taught | 2 | |
| `head`, `tail` | taught | 2 | |
| `sort`, `uniq`, `wc` | taught | 2 | In that order. |
| `grep` | taught | 2 | With a first look at basic and extended regular expressions. |
| brace expansion, wildcards | taught | 2 | Braces under `touch`. Wildcards under `mv`. |
| a script is a text file | taught | 2 | A first look, in the `trash` script: the shebang, `$1`, `chmod +x` and `./`. Taught early on purpose. Teach it properly in the scripts part. |
| `nano` | mentioned | 2 | "If you want to try this right away on your own, just do nano." |
| `vim` | mentioned | 2 | Used on screen. The promise from video 1 still stands. |
| `tmux` | mentioned | 2 | "You don't know tmux either." |
| `chmod` | mentioned | 2 | `chmod +x` was used and explained in one sentence, "kind of ahead of myself." |
| `export` | mentioned | 2 | Forgotten on screen, so the promise from video 1 is still open. |
| `test` | promised | 2 | "You don't know test yet." |
| `find` | promised | 2 | "When we get into the find." |
| `sed`, `awk` | promised | 2 | "We will learn sed," and awk as the way agents talk. |
| `ssh`, `scp` | promised | 2 | "When we cover this command with all the SSH stuff." |
| `ed` | mentioned | 2 | Said "we're not going to learn ed but we will learn sed." Decision since: teach `ed` together with `sed`, as its ancestor. |
| `git`, `gh` | promised | 2 | Said at the end that the next video is editing files, and the one after is saving work on GitHub. |
| `nano`, `vi`, `vim`, `nvim` | promised | 2 | Video 3 is editing files. |

## How to Update It

After each video, add its row to the Videos table and add or change rows in the ledger:

1. Set every item taught in the video to **taught**, and put the video number in the third column.
2. Add anything named but not explained as **mentioned**.
3. Add anything the speaker said would come later as **promised**, and quote the words.
4. Change an older **mentioned** or **promised** row to **taught** when the item is finally taught. Keep its old row's note, and add the new video number.

The transcript is the source. Search it for the item name, and read the line around it.
