# Minishell

A custom Unix shell implementation written in C as part of the 42 School curriculum.

## Description

**Minishell** is a simplified Unix shell designed to reproduce some of the fundamental behaviors of Bash.

The project focuses on understanding how shells process commands, manage processes, handle file descriptors, parse user input, expand environment variables, and execute programs.

The implementation is organized into several stages:

- **Tokenization & Lexing:** Convert user input into tokens and identify operators.
- **Expansion:** Handle environment variables, exit status, and quoted expressions.
- **Parsing:** Validate syntax and build command structures.
- **Execution:** Execute built-in and external commands, manage processes, pipes, and redirections.

## Features

### Command Processing
- Interactive command-line prompt using GNU Readline.
- Tokenization and lexical analysis.
- Command parsing and syntax validation.
- Quote handling for single and double quotes.
- Environment variable expansion.
- Exit status expansion using `$?`.
- Tilde expansion for directory navigation.

### Built-in Commands

| Command | Description |
|---|---|
| `echo` | Display text, with support for `-n` |
| `cd` | Change the current working directory |
| `pwd` | Display the current working directory |
| `export` | Create or update environment variables |
| `unset` | Remove environment variables |
| `env` | Display environment variables |
| `exit` | Exit the shell with a specified status |

### Redirections

| Operator | Description |
|---|---|
| `<` | Redirect standard input |
| `>` | Redirect standard output and truncate the file |
| `>>` | Redirect standard output in append mode |
| `<<` | Read input until a specified delimiter (Here Document) |

### Pipes

- Execute multiple commands connected through pipes.
- Transfer standard output from one process to the next.
- Manage pipe file descriptors and child processes.
- Wait for child processes and retrieve their exit status.

### Signal Handling

- `Ctrl+C` (`SIGINT`): Interrupt the current input or operation.
- `Ctrl+D`: Exit the interactive shell through EOF.
- `Ctrl+\` (`SIGQUIT`): Ignored in the interactive prompt.

### Environment Management

- Maintain a shell-specific environment.
- Retrieve and expand environment variables.
- Update variables using `export`.
- Remove variables using `unset`.
- Maintain `PWD` and `OLDPWD` during directory navigation.
- Track the last command's exit status.

## Architecture

The project follows a modular architecture that separates command processing from execution.

```text
User Input
    |
    v
Tokenization & Lexer
    |
    v
Syntax Validation
    |
    v
Variable Expansion
    |
    v
Parsing
    |
    v
Command Structures
    |
    v
Here Document Handling
    |
    v
Execution
    |
    +---- Built-in Commands
    |
    +---- External Commands
    |
    +---- Pipes
    |
    +---- Redirections
```

## Project Structure

```text
minishell/
│
├── include/
│   ├── libft/
│   │   ├── libft.h
│   │   ├── ft_printf.h
│   │   └── ...
│   │
│   ├── execution.h
│   ├── minishell.h
│   ├── structs.h
│   └── token_list.h
│
├── src/
│   ├── built-in/
│   │   ├── ft_cd.c
│   │   ├── ft_echo.c
│   │   ├── ft_exit.c
│   │   ├── ft_export.c
│   │   ├── ft_pwd.c
│   │   ├── ft_unset.c
│   │   └── utils/
│   │
│   ├── execution/
│   │   ├── check_builtin.c
│   │   ├── child_status.c
│   │   ├── exec_cmd.c
│   │   ├── exec_pipe.c
│   │   ├── external_cmd.c
│   │   ├── get_cmd_path.c
│   │   └── exec_utils.c
│   │
│   ├── expansion/
│   │   ├── expand.c
│   │   ├── expand1.c
│   │   ├── after_expand.c
│   │   ├── after_expand1.c
│   │   └── ...
│   │
│   ├── history_utils/
│   │
│   ├── init_and_free/
│   │
│   ├── parsing/
│   │
│   ├── redirections/
│   │
│   ├── tokenization_and_lexer/
│   │
│   ├── validation_not_required/
│   │
│   ├── main.c
│   └── shell.c
│
├── Makefile
└── README.md
```

## Requirements

- GCC or Clang
- GNU Make
- GNU Readline development library
- Unix-like operating system

On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install build-essential libreadline-dev
```

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd minishell
```

Compile the project:

```bash
make
```

This generates the `minishell` executable.

## Usage

Run the shell:

```bash
./minishell
```

You can now execute commands through the interactive prompt.

### Examples

**Basic commands**

```bash
minishell > echo "Hello, World!"
minishell > pwd
minishell > ls -la
```

**Environment variables**

```bash
minishell > export USER=developer
minishell > echo $USER
minishell > echo $?
minishell > env
```

**Pipes**

```bash
minishell > ls -la | grep minishell
minishell > cat file.txt | grep "42" | wc -l
```

**Redirections**

```bash
minishell > echo "Hello" > output.txt
minishell > cat < output.txt
minishell > echo "Another line" >> output.txt
```

**Here Documents**

```bash
minishell > cat << EOF
Hello from Minishell
EOF
```

**Directory navigation**

```bash
minishell > cd ..
minishell > cd ~
minishell > cd -
minishell > pwd
```

## Makefile Commands

| Command | Description |
|---|---|
| `make` | Compile the project |
| `make clean` | Remove object files |
| `make fclean` | Remove object files and executable |
| `make re` | Rebuild the project |

## Technologies

- **C** – Core programming language.
- **GNU Readline** – Interactive input and command history.
- **POSIX System Calls** – Process and file descriptor management.
- **Pipes & Signals** – Inter-process communication and signal handling.
- **Make** – Build automation.

## Learning Objectives

This project provides practical experience with:

- Unix process management using `fork`, `execve`, and `waitpid`.
- Inter-process communication using pipes.
- File descriptor manipulation using `dup`, `dup2`, and `close`.
- File operations and I/O redirection.
- Signal handling.
- Parsing and lexical analysis.
- Dynamic memory allocation and resource management.
- Environment variable management.
- Shell command execution and process status handling.

## Contributors

- [Essa iabiesat](https://github.com/Essa0)
- [ME](https://github.com/triplePoint3r)

## Another fork
### nashmi-bash

[nashmi-bash](https://github.com/Essa0/nashmi-bash)

![img](https://github.com/Essa0/nashmi-bash/blob/main/bash-demo.gif)

## Resources
https://www.gnu.org/software/bash/manual/bash.html

https://www.geeksforgeeks.org/nlp/what-is-tokenization/

https://mywiki.wooledge.org/BashParser

https://www.linux.org/threads/bash-03-%E2%80%93-command-line-processing.38676/

https://brennan.io/2015/01/16/write-a-shell-in-c/
