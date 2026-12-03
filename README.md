## Minishell Project

> [!NOTE]
> Summary:
>151 Files   / 
>4537 Code lines   / 
>app +700 functions

The **minishell** project involves creating a simplified version of a shell, similar to bash, that efficiently handles command execution, redirections, pipes, and signals, while implementing essential built-in commands with the following functionalities:
</br>

... see more on [Wiki](https://github.com/xilen0x/42_minishell/wiki) section.

## Team and contributions

minishell was built by a team of two at 42 Barcelona between January and July 2024, with a similar share of the work (around 185 and 200 commits each). We split the shell along its processing pipeline: one of us owned the front end, which turns the input line into commands, and the other the back end, which executes them.

`input line → tokenizer → parser + syntax check → expander` (Joan) `→ executor, redirections, heredoc → exit status` (Carlos)

### Joan Cuní · [@jocuni-p](https://github.com/jocuni-p)

Input analysis (front end):

- **Tokenizer:** splits the input line into words and operators (pipes and redirections).
- **Parser and syntax check:** builds the list of commands with their arguments and redirections, and rejects invalid syntax such as consecutive operators.
- **Expander:** expands environment variables (`$VAR`) and the last exit status (`$?`), handling single and double quotes and removing them afterwards.
- **Data structures:** the environment variable list, the token, command and redirection lists, and helpers for 2D arrays.
- **Memory:** tracked down and fixed memory leaks and double frees using a leak tester.
- **Debug printers** for tokens, commands and redirections.

### Carlos Astorga · [@xilen0x](https://github.com/xilen0x)

Command execution (back end):

- **Executor:** process creation, pipes and command lookup in `PATH`.
- **Redirections and heredoc.**
- **Built-in commands:** `echo`, `cd`, `pwd`, `export`, `unset`, `env` and `exit`.
- **Signal handling.**
- **Exit status and error messages.**

### Shared

- Main loop, shared header and initialisation of the execution context.
- Integration of both halves and joint testing.
