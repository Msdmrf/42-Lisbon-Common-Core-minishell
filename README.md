*This project has been created as part of the 42 curriculum by marioro2, migusant.*

# Minishell

A limited replica of **bash** built from scratch in C, implementing a full shell pipeline with lexical analysis, syntax validation, variable expansion, quote handling, redirections, heredocs, pipes, and built-in commands. This project demonstrates process management, inter-process communication, and signal handling in a Unix environment.

## Description

The Minishell project implements a functional shell interpreter that processes user input through a multi-stage pipeline: **lexing** (tokenization), **syntax checking**, **parsing** (command structure building), **expansion** (variable substitution, tilde, quote processing), **quote removal**, and **execution** (with redirections, pipes, and built-ins). The shell supports running without environment variables (`env -i`), manages `SHLVL` tracking, and handles signals identically to bash (Ctrl+C, Ctrl+D, Ctrl+\).

### Key Features

- **Lexer** tokenizes input into words, pipes, semicolons, and redirection operators with proper quote-aware scanning
- **Syntax checker** validates token sequences before parsing (unclosed quotes, invalid operator combinations)
- **Parser** builds a linked list of command structures with argument arrays and redirection chains
- **Variable expansion** with `$VAR`, `$?` (exit code), tilde expansion (`~`), and `$'...'` ANSI-C quoting
- **Quote handling** with single quotes (literal), double quotes (with variable expansion), and proper nested quote processing
- **Word splitting** on expanded variables with quote-aware split logic
- **Heredoc support** (`<<`) with variable expansion control based on delimiter quoting, implemented via pipe + fork
- **Input/output redirections** (`<`, `>`, `>>`) with proper file descriptor management
- **Pipe chains** connecting multiple commands via `pipe()` and `fork()` with correct fd plumbing
- **7 built-in commands**: `echo` (`-n`), `cd` (relative/absolute, `-`, `~`), `pwd`, `export` (with append `+=`), `unset`, `env`, `exit`
- **Signal handling** with 4 modes: interactive (readline prompt), ignore (during child execution), default (in child processes), and heredoc (SIGINT closes stdin)
- **Environment management** as a linked list with `get`, `set` (with append), `unset`, and array conversion for `execve()`
- **`SHLVL` tracking** incremented on shell start
- **Debug mode** (`MINISHELL_DEBUG`) for printing token and command lists at each pipeline stage
- **Proper resource cleanup** with separate parent and child cleanup paths to prevent leaks
- **Uses libft** as the authorized utility library including ft_printf and get_next_line

### Project Structure

```
├── includes/
│   └── minishell.h                         # Main header with all structures, enums, and prototypes
├── src/
│   ├── main.c                              # Entry point, shell singleton, init, loop, and cleanup
│   ├── main_utils.c                        # Input validation (EOF, empty, whitespace-only)
│   ├── main_pipeline.c                     # Tokenize -> parse -> expand -> execute orchestration
│   ├── main_debug.c                        # Debug printing for tokens and command lists
│   ├── parsing/
│   │   ├── lexer/
│   │   │   ├── lexer.c                     # Main lexer loop, tokenization entry point
│   │   │   ├── lexer_helpers.c             # Token creation and linked list insertion
│   │   │   ├── lexer_checks.c              # Character classification (whitespace, special chars)
│   │   │   ├── lexer_utils.c               # Word extraction with quote-aware boundary detection
│   │   │   └── lexer_quotes.c              # Quoted section copying for token values
│   │   ├── syntax/
│   │   │   └── syntax_checker.c            # Token sequence validation (pipes, redirections, quotes)
│   │   ├── parser/
│   │   │   ├── parser.c                    # Command list builder from token stream
│   │   │   ├── parser_utils.c              # Single command parsing (args + redirections)
│   │   │   ├── parser_split_mark.c         # Marks tokens for word splitting after expansion
│   │   │   ├── parser_heredoc_mark.c       # Marks heredoc delimiters for expansion control
│   │   │   ├── parser_split_apply.c        # Applies word splitting on marked tokens
│   │   │   └── parser_split_apply_utils.c  # Quote-aware string splitting utility
│   │   ├── expander/
│   │   │   ├── expander.c                  # Token expansion orchestration and routing
│   │   │   ├── expander_quotes.c           # Single/double/ANSI-C quote expansion
│   │   │   ├── expander_substitutions.c    # $VAR, $?, tilde expansion
│   │   │   ├── expander_heredoc.c          # Variable expansion within heredoc lines
│   │   │   └── expander_utils.c            # String append helpers and variable lookup
│   │   ├── quotes/
│   │   │   ├── quote_removal.c             # Final quote stripping from expanded tokens
│   │   │   ├── quote_removal_utils.c       # Unquoted length counting and copying
│   │   │   ├── quote_removal_single.c      # Single quote removal logic
│   │   │   └── quote_removal_double.c      # Double quote removal logic
│   │   ├── signals/
│   │   │   └── signals.c                   # Signal setup (interactive, ignore, default, heredoc)
│   │   └── free.c                          # Token, command, and split array cleanup
│   └── execution/
│       ├── builtins/
│       │   ├── builtin_cd.c                # cd with relative/absolute paths, -, ~, OLDPWD/PWD
│       │   ├── builtin_cd_utils.c          # Target resolution for cd arguments
│       │   ├── builtin_echo.c              # echo with -n flag support
│       │   ├── builtin_env.c               # env (print environment variables)
│       │   ├── builtin_exit.c              # exit with numeric argument validation
│       │   ├── builtin_export.c            # export with = and += assignment
│       │   ├── builtin_export_print.c      # Sorted export display (declare -x format)
│       │   ├── builtin_export_utils.c      # Identifier validation and error messages
│       │   ├── builtin_pwd.c               # pwd (print working directory)
│       │   └── builtin_unset.c             # unset environment variables
│       ├── env/
│       │   ├── env_init.c                  # Environment linked list initialization from envp
│       │   ├── env_set.c                   # Set/append environment variable
│       │   ├── env_shlvl.c                 # SHLVL increment on shell start
│       │   ├── env_unset.c                 # Remove environment variable by key
│       │   ├── env_utils.c                 # Lookup, find, and env-to-array conversion
│       │   └── free_env.c                  # Environment node and array cleanup
│       ├── executor/
│       │   ├── exec_main.c                 # Executor dispatch (single vs pipeline)
│       │   ├── exec_single.c               # Single command execution (builtin or fork+execve)
│       │   ├── exec_pipeline.c             # Multi-command pipeline with pipe/fork loop
│       │   ├── exec_pipeline_utils.c       # Pipeline fd setup, child exec, and wait logic
│       │   ├── exec_redirect.c             # Redirection application (open, dup2, heredoc fd)
│       │   ├── exec_paths.c                # PATH resolution and execve with path search
│       │   ├── exec_paths_utils.c          # Command error messages and direct execve
│       │   ├── exec_utils.c                # Builtin detection, fd save/restore, child status
│       │   └── heredoc.c                   # Heredoc collection via fork + pipe + readline
│       └── libft_plus/
│           ├── ft_strcmp.c                  # String comparison utility
│           └── ft_itoa_heredoc.c           # Integer to string for heredoc naming
├── libft/                                  # Custom C utility library (libft, ft_printf, get_next_line)
├── valgrind.supp                           # Valgrind suppression file for readline and system binary leaks
└── Makefile
```

## Instructions

### Compilation

```bash
make        # Compile the project (builds libft, then minishell)
make v      # Run with Valgrind (leak-check, fd tracking, child tracing, suppressions)
make clean  # Remove object files
make fclean # Remove object files and executable
make re     # Recompile from scratch
```

This produces the `minishell` executable.

### Execution

```bash
./minishell         # Start minishell with inherited environment
env -i ./minishell  # Start minishell without environment variables
```

### Usage

The shell presents a `minishell$ ` prompt and accepts commands like bash:

```bash
# Simple commands
ls -la
echo hello world

# Pipes
ls -la | grep .c | wc -l
cat file.txt | sort | uniq -c

# Redirections
echo "hello" > output.txt
cat < input.txt
echo "append" >> output.txt

# Heredoc
cat << EOF
Hello $USER
EOF

# Variable expansion
echo $HOME
echo $?
echo "Current dir: $PWD"

# Quoting
echo 'no $expansion here'
echo "expanded: $HOME"
echo $'tab:\there'

# Built-in commands
cd /tmp
pwd
export MY_VAR="hello"
export MY_VAR+=" world"
env | grep MY_VAR
unset MY_VAR
echo -n "no newline"
exit 0
```

### Built-in Commands

| Command | Description |
|---------|-------------|
| `echo [-n]` | Print arguments to stdout, `-n` suppresses trailing newline |
| `cd [path]` | Change directory (supports relative, absolute, `-`, `~`) |
| `pwd` | Print current working directory |
| `export [name[=value]]` | Set/append environment variables, or print all in `declare -x` format |
| `unset [name]` | Remove environment variables |
| `env` | Print all environment variables |
| `exit [n]` | Exit the shell with optional numeric status code |

## Technical Implementation

### Shell Pipeline Architecture

User input flows through a multi-stage processing pipeline:

```
Input -> Lexer -> Syntax Check -> Parser -> Expander -> Quote Removal -> Executor
                                    |           |
                              Word Split    Word Split
                               Marking      Application
```

1. **Lexer:** Scans input character by character, producing a linked list of `t_token` nodes (WORD, PIPE, SEMICOLON, REDIR_IN, REDIR_OUT, REDIR_APPEND, REDIR_HEREDOC). Handles quoted strings as single tokens.

2. **Syntax Checker:** Validates token sequences — rejects unclosed quotes, pipes at start/end, consecutive operators, and redirections without targets.

3. **Parser:** Converts the token list into a linked list of `t_cmd` structures, each containing an argument array (`char **args`) and a redirection chain (`t_redir` linked list). Marks tokens for word splitting and heredoc expansion control.

4. **Expander:** Processes each token for variable substitution (`$VAR`, `$?`), tilde expansion (`~` to `$HOME`), single/double quote content handling, and ANSI-C quoting (`$'...'`). Heredoc delimiters are skipped to preserve literal matching.

5. **Quote Removal:** Strips outer quotes from expanded tokens while preserving quoted content.

6. **Executor:** Dispatches to single-command or pipeline execution. Single builtins run in the parent process (preserving environment changes); external commands and pipeline stages run in forked child processes with proper fd plumbing.

### Process and Pipe Management

- **Single commands:** Builtins execute in the parent process; external commands `fork()` + `execve()` with fd save/restore for redirections
- **Pipelines:** Each command runs in a forked child with `pipe()` connecting stdout to the next command's stdin. The parent tracks all PIDs and waits for the last child to determine the exit code
- **Heredocs:** Collected before execution via `fork()` + `pipe()` — the child reads input with `readline("> ")` and writes to the pipe; the parent reads from the pipe fd during redirection application

### Signal Handling

| Mode | SIGINT (Ctrl+C) | SIGQUIT (Ctrl+\) | Context |
|------|------------------|-------------------|---------|
| Interactive | New prompt line (`rl_replace_line` + `rl_redisplay`), exit code 130 | Ignored | Waiting for user input |
| Ignore | Ignored | Ignored | Parent waiting for child process |
| Default | Default behavior (terminate) | Default behavior (core dump) | Inside child processes |
| Heredoc | Closes stdin to break readline loop, exit code 130 | Ignored | Inside heredoc child process |

### Environment Management

The environment is stored as a `t_env` linked list (key-value pairs) rather than modifying `envp` directly. This enables:
- **Dynamic modification** via `export` and `unset` builtins
- **Append mode** (`export VAR+=value`) for concatenation
- **Array conversion** (`env_to_array()`) for passing to `execve()`
- **`SHLVL` tracking** incremented at shell start, clamped to valid range
- **Graceful `env -i` support** with minimal PWD initialization when no environment is provided

## Resources

### Shell & Bash Reference

- `man bash(1)` — Bash reference manual (quoting, expansion, redirections, builtins)
- [Bash Reference Manual (GNU)](https://www.gnu.org/software/bash/manual/bash.html) — Comprehensive bash documentation
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html) — Shell specification
- [devhints.io/bash](https://devhints.io/bash) — Bash cheat sheet

### Compiler Theory

- *Lex & Yacc* 2nd Edition, O'Reilly Media — Tony Mason & Doug Brown — Lexer and parser design patterns

### Process Management

- `man fork(2)` — Process creation
- `man execve(2)` — Program execution
- `man pipe(2)` — Inter-process communication
- `man dup2(2)` — File descriptor duplication
- `man waitpid(2)` — Process status collection
- `man open(2)` — File opening with flags

### Signal Handling

- `man signal(2)` — Signal disposition
- `man sigaction(2)` — Signal action configuration

### Readline Library

- `man readline(3)` — Line reading with editing
- `man add_history(3)` — Command history management
- `rl_on_new_line`, `rl_replace_line`, `rl_redisplay` — Prompt redisplay after signal

### Debugging Tools

- `man valgrind(1)` — Memory error detection
- [Valgrind Manual](https://valgrind.org/docs/manual/manual.html) — Leak checking and fd tracking

### AI Usage

AI tools (GitHub Copilot, ChatGPT) were used as a **thinking partner and debugging assistant** to discuss problems and approaches, but all final code, architecture decisions, and bug fixes were produced by the students after understanding the underlying concepts.

**Documentation & Understanding:**
- Explaining bash tokenization rules and quoting semantics
- Clarifying variable expansion order and word splitting behavior
- Understanding heredoc implementation strategies (pipe vs temp file)
- Discussing signal handling in multi-process shell environments
- Refining and structuring README.md documentation to accurately represent technical implementations

**Code Review:**
- Identifying potential fd leaks in pipeline and heredoc paths
- Reviewing quote removal logic for edge cases with nested quotes
- Verifying proper cleanup in parent vs child process contexts

**Learning Resources:**
- Providing reference for POSIX shell behavior and bash-specific extensions
- Clarifying readline library integration and signal interaction
- Explaining process group and job control concepts

**Testing Assistance & Debugging:**
- Helping design test cases for edge scenarios (empty commands, nested quotes, consecutive pipes)
- Debugging signal handling race conditions between parent and child processes
- Identifying memory leaks via Valgrind suppression patterns for readline

## License

This project is part of the 42 Common Core curriculum. See [LICENSE](LICENSE) for details.
