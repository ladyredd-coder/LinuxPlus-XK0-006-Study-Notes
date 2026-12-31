# Shell Environment, Paths, Variables, History, and Editors

## Shell and command execution

A shell reads commands, expands variables and wildcards, searches for programs, and starts processes. A command can be a shell built-in, function, alias, or executable. Use `type`, `command -v`, or `which` (where installed) to identify how a command resolves.

A command line commonly has this form:

```bash
command [options] [arguments]
```

Use quotes to keep spaces or special characters together: `"two words"` preserves the space while `'$HOME'` prevents variable expansion. Bash history expansion and quoting rules can affect special characters such as `!`.

## Paths and navigation

- An absolute path starts at `/`; a relative path starts at the current working directory.
- `.` means the current directory and `..` means its parent. `~` expands to the current user's home directory.
- `pwd` prints the current directory; `cd` changes it; `ls -la` includes hidden entries and details.
- A leading dot marks a hidden filename in common Unix tools. Hidden files are not inherently protected.
- Use `realpath PATH` to resolve a path where the utility is available.

## Environment and shell variables

Shell variables belong to the current shell. Environment variables are exported to child processes.

```bash
COURSE=linux              # shell variable
export COURSE             # put it in child-process environment
export EDITOR=vim
printf '%s\n' "$COURSE"
env                       # show exported environment
printenv PATH             # show one environment variable
unset COURSE              # remove a variable
```

Do not put spaces around `=` in an assignment. Use `"$NAME"` to preserve whitespace and avoid word splitting. `PATH` is a colon-separated list of directories searched for executable commands; earlier matches take precedence. Add a personal directory safely with `export PATH="$HOME/bin:$PATH"`.

## Startup files and persistence

Interactive login and non-login shells can read different startup files. Common Bash files include `/etc/profile`, `~/.bash_profile` or `~/.profile`, and `~/.bashrc`; exact behavior depends on the shell and distribution. Put settings in a file that is actually read for the intended shell type. Reload a file in the current shell with `. ~/.bashrc` or `source ~/.bashrc`.

System-wide configuration is usually under `/etc`; user-specific shell configuration is usually under the home directory. Keep credentials out of shell startup files when possible, since these files can be readable or copied.

## Command history

- `history` lists recent commands; `!!` repeats the previous command and `!N` refers to a numbered entry in Bash history.
- `Ctrl+R` searches interactively through history in Bash and many compatible shells.
- `HISTSIZE` controls in-memory history length; `HISTFILESIZE` controls the history file length. `HISTFILE` commonly points to `~/.bash_history`.
- History can contain sensitive command arguments. Avoid placing passwords directly on command lines.

## Editors

- `nano FILE` is a simple terminal editor; common controls are shown at the bottom, `Ctrl+O` writes and `Ctrl+X` exits.
- `vi`/`vim` have normal and insert modes. Press `i` to insert; `Esc` returns to normal mode; `:w` saves, `:q` exits, and `:wq` saves and exits.
- `EDITOR` and `VISUAL` tell programs which editor to launch. Check what is installed before choosing an editor for a minimal server.

## Quick practice

1. Print the current directory and inspect hidden files.
2. Set and export a temporary variable, then confirm it appears in `env`.
3. Add `$HOME/bin` to `PATH` for the current shell and inspect the result.
4. Find a previous command with `Ctrl+R` and exit without rerunning it.