---
---

# Concept Index

[Back to the field guide](README.md)

Looking for an idea but not sure which command it belongs to? Find it here. Each concept points to the entry where it is **first introduced**, and to the section inside that entry. Ideas that several commands share live inside the first entry that needs them, so this is where to look first when a name like "redirection" or "quoting" does not match any command.

## Concepts

| Concept | First introduced in |
|---|---|
| Absolute and relative paths | [`pwd`](README.md#pwd) |
| Aliases, keywords and functions | [`type`](README.md#type) |
| Arguments | [`type`](README.md#type), under [Arguments, Options and Flags](README.md#arguments-options-and-flags), and in depth under [`printf`](README.md#printf), in [Arguments](README.md#arguments) |
| Arithmetic, `$(( ))` | [`echo`](README.md#echo), under [Strings and Numbers](README.md#strings-and-numbers) |
| Backticks, the older form of command substitution | [`echo`](README.md#echo), under [Backticks, the Older Form](README.md#backticks-the-older-form) |
| Basic and extended regular expressions, `grep -E` | [`grep`](README.md#grep), under [Basic and Extended](README.md#basic-and-extended) |
| Brace expansion, `{1..10}` and `{a,b}` | [`touch`](README.md#touch), under [Brace Expansion](README.md#brace-expansion) |
| Built-ins versus programs | [`type`](README.md#type), under [Why This Explains `help` Versus `man`](README.md#why-this-explains-help-versus-man) |
| Chaining commands, with `;`, `&&` and the "or" operator | [`bash`](README.md#bash), under [Chaining on One Line](README.md#chaining-on-one-line) |
| Ending a pipeline with `cat`, <code>command &#124; cat</code> | [`cat`](README.md#cat), under [Ending a Pipeline with `cat`](README.md#ending-a-pipeline-with-cat) |
| Clobbering and `noclobber` | [`cat`](README.md#cat), under [Clobbering and Noclobber](README.md#clobbering-and-noclobber) |
| Command substitution, `$(command)` | [`echo`](README.md#echo), under [Command Substitution](README.md#command-substitution) |
| Current directory `.` and parent directory `..` | [`cd`](README.md#cd), under [Special Directory Names](README.md#special-directory-names) |
| Dotfiles and hidden files | [`ls`](README.md#ls), under [Hidden Files](README.md#hidden-files) |
| Escaping with a backslash | [`echo`](README.md#echo), under [Quoting](README.md#quoting) |
| Exit status, `$?` | [`echo`](README.md#echo), under [Variables the Shell Sets for You](README.md#variables-the-shell-sets-for-you), and [`grep`](README.md#grep), under [Exit Status](README.md#exit-status) |
| File descriptors | [`cat`](README.md#cat), under [File Descriptors](README.md#file-descriptors) |
| Following a growing file, `tail -f` | [`less`](README.md#less), with `F`, and [`tail`](README.md#tail) |
| Globbing and wildcards, `*` | [`echo`](README.md#echo), under [Quoting](README.md#quoting), and [`ls`](README.md#ls), under [The Shell and `ls`](README.md#the-shell-and-ls), and [`mv`](README.md#mv), under [Wildcards](README.md#wildcards) |
| Going somewhere to run one command, `cd dir && command` | [`cd`](README.md#cd), under [Go There, Then Run One Command](README.md#go-there-then-run-one-command) |
| Grouping commands, `( )` and `{ }` | [`bash`](README.md#bash), under [Grouping Commands](README.md#grouping-commands) |
| Help for a command | [`type`](README.md#type), then [`man`](README.md#man), [`help`](README.md#help) and [`info`](README.md#info) |
| Here documents, `<<` | [`cat`](README.md#cat), under [Here Documents](README.md#here-documents-) |
| Here strings, `<<<` | [`cat`](README.md#cat), under [Here Strings](README.md#here-strings-) |
| History expansion, `!` | [`echo`](README.md#echo), under [Errors That Quoting Causes](README.md#errors-that-quoting-causes) |
| Home directory, `~` | [`cd`](README.md#cd), under [Special Directory Names](README.md#special-directory-names) |
| Inodes and hard links | [`ls`](README.md#ls), under [Common Options](README.md#common-options) |
| Options, flags and `--` | [`type`](README.md#type), under [Arguments, Options and Flags](README.md#arguments-options-and-flags) |
| Pagers and paging | [`more`](README.md#more) and [`less`](README.md#less) |
| Parameters | [`printf`](README.md#printf), under [Parameters and Arguments](README.md#parameters-and-arguments) |
| Patterns, a first look at regular expressions | [`grep`](README.md#grep), under [Patterns](README.md#patterns) |
| Permissions | [`ls`](README.md#ls), under [The Long Listing](README.md#the-long-listing) |
| Pipes | [`cat`](README.md#cat), under [Pipes](README.md#pipes) |
| Positional parameters, `$1` and `$#` | [`printf`](README.md#printf), under [More About Arguments](README.md#more-about-arguments) |
| Previous directory, `cd -` and `OLDPWD` | [`cd`](README.md#cd), under [How `cd` Uses PWD and OLDPWD](README.md#how-cd-uses-pwd-and-oldpwd) |
| Process substitution, `<(command)` | [`cat`](README.md#cat), under [Process Substitution](README.md#process-substitution) |
| Quoting | [`echo`](README.md#echo), under [Quoting](README.md#quoting) |
| Redirection, `>`, `>>` and `<` | [`cat`](README.md#cat), under [Redirection and Pipelines](README.md#redirection-and-pipelines) |
| Running a command the way an agent does, `bash -c` | [`bash`](README.md#bash), under [Running a Command String](README.md#running-a-command-string) and [Why Your Agent Uses It](README.md#why-your-agent-uses-it) |
| Running a script file | [`bash`](README.md#bash), under [Running a File](README.md#running-a-file) |
| Saving a copy of output, `tee` | [`tee`](README.md#tee) |
| Scripts, a file of commands and the shebang line | [`rm`](README.md#rm), under [Make Your Own Trash](README.md#make-your-own-trash) |
| Standard input, output and error | [`cat`](README.md#cat), under [File Descriptors](README.md#file-descriptors) |
| Strings and numbers | [`echo`](README.md#echo), under [Strings and Numbers](README.md#strings-and-numbers) |
| Subshells | [`echo`](README.md#echo), under [Command Substitution](README.md#command-substitution) |
| Symbolic links | [`pwd`](README.md#pwd), under [Logical and Physical Paths](README.md#logical-and-physical-paths) |
| Tab completion | [`type`](README.md#type), under [Tab Completion](README.md#tab-completion) |
| Tabs, ShellCheck and `shfmt` | [`cat`](README.md#cat), under [Here Documents](README.md#here-documents-) |
| Variables and assigning them | [`echo`](README.md#echo), under [Variables](README.md#variables) |
| Wildcards, `?` and `[ ]` | [`mv`](README.md#mv), under [Wildcards](README.md#wildcards) |
| Word splitting | [`echo`](README.md#echo), under [Quoting](README.md#quoting), and [`printf`](README.md#printf), under [Arguments](README.md#arguments) |
| Writing a file as the administrator, `sudo tee` | [`tee`](README.md#tee), in its note about `sudo` |
| Null-separated input, `xargs -0` | [`xargs`](README.md#xargs) |
| Turning piped input into arguments | [`xargs`](README.md#xargs) |

## Not Covered Yet

These are on the way. When they are added, they will be listed above with the entry that introduces them:

- Environment variables and `export`
- Functions and scripts, including the shebang line
- Loops and reading input one line at a time with `read`
- Setting permissions with `chmod`
- Searching with `grep` and `find`
