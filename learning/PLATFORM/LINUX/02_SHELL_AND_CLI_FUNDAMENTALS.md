# 02 — Shell and CLI Fundamentals

## Theory

### What is a Shell?
A shell is a **command interpreter** — it reads your input, expands it, and passes it to the kernel. Bash (Bourne Again Shell) is the default on most Linux distros.

### Shell Types
| Shell | Notes |
|-------|-------|
| `bash` | Default on most distros, POSIX-compliant + extras |
| `sh` | POSIX shell, minimal; often symlinks to dash |
| `zsh` | Bash superset, better completion, used on macOS |
| `fish` | Friendly, syntax highlighting, NOT POSIX |
| `dash` | Fast, used for `/bin/sh` on Debian/Ubuntu |

### Interactive vs Non-Interactive vs Login
- **Login shell**: reads `/etc/profile`, `~/.bash_profile` (first shell after login)
- **Interactive non-login**: reads `~/.bashrc` (new terminal tab)
- **Non-interactive**: script execution — reads `$BASH_ENV` if set

### Shell Config Files (Load Order)
```
Login shell:       /etc/profile → ~/.bash_profile → ~/.bash_login → ~/.profile
Interactive:       /etc/bash.bashrc → ~/.bashrc
All scripts:       $BASH_ENV (if set)
Logout:            ~/.bash_logout
```

---

## Navigation

```bash
pwd                  # print working directory
cd /etc              # absolute path
cd ..                # parent directory
cd -                 # previous directory
cd ~                 # home directory
cd ~/projects        # relative to home

ls                   # list files
ls -l                # long format (permissions, owner, size, date)
ls -la               # include hidden files (dotfiles)
ls -lh               # human-readable sizes
ls -lt               # sort by modification time (newest first)
ls -lR               # recursive listing
ls -ld /etc          # info about directory itself, not contents
```

---

## I/O Redirection

```bash
command > file         # redirect stdout to file (overwrite)
command >> file        # redirect stdout (append)
command 2> file        # redirect stderr to file
command 2>&1           # redirect stderr to stdout
command &> file        # redirect both stdout+stderr to file
command < file         # use file as stdin
command1 | command2    # pipe stdout of cmd1 to stdin of cmd2
command > /dev/null    # discard stdout
command 2>/dev/null    # discard stderr
command &>/dev/null    # discard everything
```

### File Descriptors
| FD | Name | Default |
|----|------|---------|
| 0 | stdin | keyboard |
| 1 | stdout | terminal |
| 2 | stderr | terminal |

---

## Variables and Environment

```bash
name="Alice"           # define variable (NO spaces around =)
echo $name             # use variable
echo "${name}!"        # use variable with text adjacent
unset name             # delete variable

export PATH="$PATH:/opt/myapp/bin"   # add to PATH for child processes
env                    # list all environment variables
printenv HOME          # print single env var
set                    # list all shell variables + functions
```

### Special Variables
```bash
$0        # script name
$1, $2    # positional args
$#        # number of args
$@        # all args (each quoted)
$*        # all args (one string)
$?        # exit code of last command
$$        # PID of current shell
$!        # PID of last background job
$_        # last argument of previous command
```

---

## Command Chaining and Control

```bash
cmd1 && cmd2      # run cmd2 only if cmd1 succeeds (exit 0)
cmd1 || cmd2      # run cmd2 only if cmd1 fails (exit != 0)
cmd1 ; cmd2       # run cmd2 regardless
cmd &             # run in background
(cmd1; cmd2)      # run in subshell
{ cmd1; cmd2; }   # run in current shell (note trailing ;)
```

---

## Command Types and Resolution

```bash
type ls            # is it alias, function, builtin, or binary?
which python3      # path to binary
whereis ls         # binary + man page location
command -v git     # check if command exists (scriptable)
hash               # show cached command paths
```

### Command Resolution Order:
1. Aliases
2. Functions
3. Builtins (`cd`, `echo`, `read`, etc.)
4. External programs (searched via `$PATH`)

---

## Quoting Rules

```bash
echo "Hello $USER"      # double quotes: variable expansion happens
echo 'Hello $USER'      # single quotes: NO expansion, literal
echo "It's here"        # single quote inside double = fine
echo $'tab:\there'      # $'...' allows escape sequences (\t, \n)
echo "Line1\nLine2"     # \n is NOT a newline here (use $'...' or printf)
printf "Line1\nLine2\n" # printf interprets escape sequences
```

---

## History

```bash
history               # list command history
!!                    # repeat last command
!n                    # repeat command number n
!ls                   # repeat last command starting with "ls"
!$                    # last argument of previous command
Ctrl+R                # reverse search through history
Ctrl+G                # cancel reverse search
history -c            # clear history
HISTSIZE=5000         # number of commands in memory
HISTFILESIZE=10000    # number of commands saved to ~/.bash_history
HISTCONTROL=ignoredups:erasedups  # no duplicates
```

---

## Aliases and Functions

```bash
alias ll='ls -lah'                          # create alias
alias                                        # list aliases
unalias ll                                   # remove alias

# Function (more powerful than alias)
mkcd() {
  mkdir -p "$1" && cd "$1"
}
```

Put aliases/functions in `~/.bashrc` to persist them.

---

## Keyboard Shortcuts (Readline)

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Kill foreground process |
| `Ctrl+Z` | Suspend (background) process |
| `Ctrl+D` | EOF / logout |
| `Ctrl+L` | Clear screen |
| `Ctrl+A` | Start of line |
| `Ctrl+E` | End of line |
| `Ctrl+U` | Delete to start of line |
| `Ctrl+K` | Delete to end of line |
| `Ctrl+W` | Delete previous word |
| `Alt+F` | Move forward one word |
| `Alt+B` | Move backward one word |
| `Tab` | Autocomplete |
| `Tab Tab` | Show all completions |

---

## Lab Exercises

**Exercise 1**: Navigate and inspect.
```bash
cd /var/log
ls -lht | head -10        # 10 most recently modified log files
cd -                      # go back
```

**Exercise 2**: I/O redirection.
```bash
ls /etc > /tmp/etc_files.txt 2>/dev/null
cat /tmp/etc_files.txt | wc -l              # count files
ls /nonexistent 2>> /tmp/errors.log        # append errors
```

**Exercise 3**: Chaining.
```bash
mkdir /tmp/testdir && cd /tmp/testdir && touch file1 file2 file3 && ls
```

**Exercise 4**: Variable usage.
```bash
MYAPP="nginx"
echo "Checking status of $MYAPP"
systemctl status $MYAPP 2>/dev/null || echo "$MYAPP not found"
```

**Exercise 5**: History tricks.
```bash
history | grep "sudo apt"   # find past apt commands
!sudo                        # re-run last sudo command
```

---

## Gotchas / Traps
- `VAR = value` (with spaces) is a **syntax error**. `VAR=value` is correct.
- `echo "text"` and `printf "text\n"` differ: `printf` is portable, `echo -e` is not POSIX.
- `cd` with no args goes to `$HOME`, not `/`.
- `2>&1 > file` is **wrong order** — redirect stdout first: `> file 2>&1`.
- Aliases are **not inherited** by child processes or scripts — use functions for that.
- `$@` vs `$*`: always use `"$@"` in scripts to preserve arguments with spaces.
