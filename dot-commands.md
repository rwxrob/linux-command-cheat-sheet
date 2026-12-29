# Dot Files Commands

Every alias, shell function and script from the `dot` repository, listed here so we can decide which ones belong in the field guide, either as examples or as things to avoid copying. It is a planning notebook, not part of the guide, so the site does not publish it. Taken from the `dot` repository at the time of writing. Re-check it before relying on it.

## Aliases

An alias is a short name that stands for a longer command. They live in `config/bash/bashrc` and `config/bash/personal`. See [`alias`](command-ideas.md) in the ideas list.

| Alias | Stands for | File | Notes |
| --- | --- | --- | --- |
| `tree` | `tree -C -a -I .git` | `bashrc` | Always color, show hidden files, skip `.git`. |
| `ip` | `ip -c` | `bashrc` | Color output. |
| `?` | `ask` | `bashrc` | Runs the `ask` script. |
| `??` | `duck` | `bashrc` | Runs the `duck` script. |
| `ls` | `ls -h --color=auto` | `bashrc` | Hides nothing extra, adds readable sizes and color. |
| `free` | `free -h` | `bashrc` | Readable sizes. |
| `df` | `df -h` | `bashrc` | Readable sizes. |
| `chmox` | `chmod +x` | `bashrc` | A fast way to make a file runnable. |
| `diff` | `diff --color` | `bashrc` | |
| `temp` | `cd $(mktemp -d)` | `bashrc` | Jump into a fresh temporary folder. |
| `view` | `vi -R` | `bashrc` | Open read-only. |
| `clear` | `printf "\e[H\e[2J"` | `bashrc` | Clears without wiping the scroll-back. |
| `c` | `printf "\e[H\e[2J"` | `bashrc` | Short form of the `clear` alias. |
| `env` | `env -u LESS_TERMCAP_...` | `bashrc` | Hides the color settings for `less` from the output. |
| `more` | `less -R` | `bashrc` | Replaces `more` with `less`. |
| `gitl` | `git log -n 5 --graph --decorate --oneline` | `bashrc` | |
| `reload` | `exec $SHELL -l` | `bashrc` | Restart the shell to pick up changes. |
| `tunap` | `netstat -tunap` | `bashrc` | `netstat` is old, so see `tulnp`. |
| `tulnp` | `ss -tulnp` | `bashrc` | Open network ports. |
| `vi` | `$EDITOR` | `bashrc` | Set by `set-editor`, so `vi` opens `vim` or `nvim`. |
| `todo` | `vi ~/.todo` | `personal` | |
| `sshh` | `sshpass -f $HOME/.sshpass ssh` | `personal` | Logs in with a stored password. Not a good habit to teach. |
| `km` | `kimono` | `personal` | |
| `gp` | `git push` | `personal` | |
| `gptags` | `git push origin --tags` | `personal` | |
| `oc` | `opencode -c` | `personal` | Continue the last OpenCode session. |
| `cusage` | `claude -p "/usage"` | `personal` | |
| `neo` | `neo -D -c gold` | `personal` | Only set when `neo` is installed. |

## Functions

A function is a small stored program inside the shell. Names that start with `_` are helpers for other functions, not meant to be typed.

### Meant to Be Typed

| Function | What it does | File |
| --- | --- | --- |
| `cdd` | A smarter `cd` that searches the folders in `CDD` for a name, with tab completion. Plain `cd` is never changed. | `bashrc` |
| `wd` | Prints the short name of the current folder, used for the prompt and tmux window name. | `bashrc` |
| `clone` | Clones a GitHub repository into `~/repos/github.com/USER/NAME` and goes into it. | `bashrc` |
| `new-from` | Makes a new repository from a template and clones it. | `bashrc` |
| `ghnew` | Runs `gh new NAME`, then goes into the new clone. | `personal` |
| `envx` | Loads the variables from `~/.env` into the shell. | `bashrc` |
| `set-editor` | Sets `EDITOR`, `VISUAL` and the git and GitHub editors, and the `vi` alias. | `bashrc` |
| `pathappend`, `pathprepend` | Add a folder to the end or start of `PATH`. | `bashrc` |
| `python`, `pip` | Use `python3` and `pip3` unless a virtual environment is on. | `bashrc` |
| `found-venv`, `venv-is-on`, `llvenv` | Detect a `.venv` and offer to turn it on. | `bashrc` |

### Helpers

| Function | What it does | File |
| --- | --- | --- |
| `_have` | Tests whether a command exists. | `bashrc` |
| `_source_if` | Loads a file only if it can be read. | `bashrc` |
| `_drop_windows_path` | Removes the slow Windows folders from `PATH` under WSL2. | `bashrc` |
| `__ps1` | Builds the prompt. | `bashrc` |
| `_cdd_expand`, `_cdd_quote`, `_cdd_fit`, `_cdd_complete` | Parts of `cdd` and its tab completion. | `bashrc` |
| `_twitch` | Tab completion for the `twitch` command. | `completions/twitch` |
| `gen` | Generates completion files. | `gen-completions` |

## Scripts in `bin`

Small commands on `PATH`. The descriptions come from the `bin` README of the `dot` repo.

| Script | What it does |
| --- | --- |
| `ask` | Runs `opencode` from `~/.local/share/ask`, continuing the last session. |
| `banner` | Colorful text banner in `figlet`. |
| `bannerfishies` | Banner with fishies in a tmux pane (a link to `bannerneo`). |
| `bannerlights` | `lights` in a tmux pane with a banner under it (a link to `bannerneo`). |
| `bannerneo` | Banner with `neo` in a tmux pane. |
| `ddd` | Saves standard input to `/tmp/buf`. |
| `duck` | Searches DuckDuckGo in `lynx`. |
| `figl` | `figlet` with a default font, through `lolcat`. |
| `files` | Lists files the way the agent's glob tool does. |
| `fishies` | Aquarium animation in ASCII art. |
| `later` | Runs a command once after a delay or at a time of day, with a systemd timer. |
| `lights` | Blinking holiday lights in the terminal. |
| `lynx` | Runs `lynx` with a custom user agent and your config. |
| `open` | Drop-in for the system `open`, adds `https://` to bare URLs. |
| `pbcopy` | Copies standard input to the clipboard on macOS, WSL2 and desktop Linux. |
| `pbpaste` | Prints the clipboard. |
| `ppp` | Prints `/tmp/buf`. |
| `pubkey` | Prints your Ed25519 SSH public key. |
| `rg` | `rg` with the OpenCode agent's grep defaults. |
| `urlencode` | URL-encodes arguments or input lines. |
| `userdir` | Prints the real downloads or pictures folder. |
| `vic` | Edits a command found in `PATH`. |
| `watchcow` | Shows a new fortune from a cow every 10 seconds. |
| `xmas` | Random ASCII Christmas animations. |
| `yt-transcribe` | Downloads English auto-subtitles for a video. |
| `yyy` | Copies input to `/tmp/buf` and the clipboard while printing it. |

## Retired Scripts

These sit in `bin/deprecated`. Most were retired because a coding agent answers the same one-off questions on demand. The folder is not on `PATH`. The `dot` repo's own README for that folder explains why, so no description is repeated here.

`255color`, `afk`, `ageof`, `allcow`, `allfigl`, `batc`, `battery`, `blog`, `bug`, `buildadoc`, `bullets`, `cal`, `categories`, `changed`, `checkurls`, `close`, `cmdhtitles`, `coffee`, `colortest`, `comment`, `commentthis`, `countincol`, `countmin`, `countmin.tdy`, `countweeks`, `covid`, `coworking`, `cozycoding`, `crnd`, `cronoji`, `curllast`, `currently`, `d`, `dancing`, `dangerln`, `datepath`, `defmain`, `distro`, `dockerclean`, `document`, `doh`, `doris`, `dprune`, `dquote`, `dstopall`, `echon`, `eject`, `emoji-map`, `emoji2unicode`, `ending`, `enhancement`, `ex`, `extract`, `faq`, `faqoff`, `fields`, `fiocheck`, `fixapost`, `fmttable`, `frombase2`, `funcsin`, `ghc`, `ghtable`, `gidof`, `giveabout`, `givediscord`, `giveperl`, `giver`, `giveraw`, `gl`, `gmi`, `gobadges`, `goc`, `goclean`, `gocopyright`, `godistbuild`, `godocs`, `goduckyourself`, `goentrtest`, `goerrgen`, `goi`, `goimethods`, `gologtestoutput`, `gomethods`, `goodfirst`, `google`, `goprintasjson`, `gor`, `gosetget`, `got`, `gotestoutput`, `gotests`, `gott`, `gpgcreate`, `gpt`, `grep-repo-names`, `grepall`, `gstreamd`, `haschanged`, `hasissue`, `hboostdates`, `headerlist`, `heightwidth`, `helm-app-version-for-chart-version`, `helm-chart-version-for-app-version`, `hex2rgb`, `hlog`, `hnow`, `host`, `hrule`, `hsep`, `htbtasks`, `htitle`, `humm`, `indent`, `inow`, `install-gh`, `install-go`, `install-jq`, `install-keg`, `install-keg-mac`, `install-mods`, `install-obs-captions-plugin`, `install-podman`, `ips`, `isosec`, `isosec2plain`, `issue`, `issuedev`, `issues`, `istext`, `ix`, `jsonesc`, `justhelm`, `k`, `k8sapp`, `k8sroot`, `keyoff`, `keyon`, `kgetall`, `kgp`, `kn`, `kn-keg`, `krap`, `kubectl-betalogin`, `kubectl-login`, `kubfree`, `kurl`, `kwait`, `label`, `labstream`, `landscape`, `lastbookmark`, `lastdown`, `lastpic`, `lasturl`, `latest`, `latest-gh-release`, `lh`, `listening`, `livecal`, `liveicon`, `lorem`, `lslinks`, `lynxa`, `lynxar`, `lynxlast`, `m`, `mark`, `marquee`, `md`, `mdold`, `mentor`, `mimetype`, `mk`, `mkv2isosec`, `mkv2mp4`, `mkvlast`, `mode2yaml`, `monthstable`, `mute`, `muted`, `mvlast`, `mvlastpic`, `mvmkv2isosec`, `myip`, `mytrace`, `namespace`, `netshoot`, `newest`, `newx`, `nopath`, `now`, `nowshort`, `ns`, `numweek`, `oci-chart-version-tags`, `off`, `onchange`, `opacity`, `openlast`, `openlastvid`, `origins`, `outline1`, `pae`, `path`, `pb`, `pdf`, `pdgit`, `pdhas`, `phone`, `pkghas`, `post`, `powerzones`, `ppae`, `ppie`, `ppplast`, `pr`, `pre`, `prepend`, `preview`, `printfargs`, `protonum`, `push`, `pwdname`, `qreview`, `question`, `quotes`, `raid`, `randcol`, `recording`, `regrepos`, `remotetags`, `resolvtog`, `rndcolor`, `roll20`, `rot13`, `run`, `rund`, `rwxrob`, `save`, `savedot`, `scan`, `scentr`, `sched`, `screenkey`, `searx`, `sec2dur`, `semispace2nl`, `semver-sort`, `sentencecase`, `sgoget`, `shit`, `showcursor`, `sing`, `skeys`, `slugify`, `snip`, `snodes`, `song`, `songnext`, `ssection`, `sshkey`, `sshspeedtest`, `starting`, `startminikube`, `startvms`, `stripesc`, `sunset`, `swag`, `symlink`, `sysderrors`, `syserrors`, `tags`, `tbanner`, `tclip`, `telln`, `termstuff`, `tf`, `title`, `tmatrix`, `tmux-live.conf`, `tmuxin`, `tmuxinplain`, `tmuxlive`, `tobase2`, `toduck`, `toemoji`, `tohd`, `tolower`, `topdu`, `topegntokfilter`, `topics`, `topicx`, `tot`, `trapterm`, `trimfirst`, `trimlast`, `twitch-channel`, `twitch-formats`, `twitch-id`, `twitch-last`, `twitch-mark`, `twitch-marks`, `twitch-mock-app-token`, `twitch-mock-clientid`, `twitch-mock-clientsecret`, `twitch-mock-users-logins`, `twitch-status`, `twitch-streams`, `twitch-title`, `twitch-user`, `twitch-videos`, `twitch-view`, `txt`, `uidof`, `unbase`, `untag`, `upre`, `urls`, `usageln`, `v`, `vidoffset`, `vidoffsetsec`, `vids`, `vilast`, `vimcheat`, `vimpluginstall`, `w`, `watching`, `wd`, `weather`, `wee`, `weechat-setup`, `wiki`, `win2nixpath`, `wipe`, `ws`, `x`, `x_cmds`, `youtube-dl-audio`, `yqdiff`, `ytama.txt`, `ytfoot`, `ytfoot.txt`, `ytlive.txt`, `zet4mkv`

There is also a `snippets` folder inside it.
