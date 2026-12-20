# UNIX-SHELL
Developed a Unix-like shell in C supporting command execution, foreground and background processes, multi-stage pipelines, I/O redirection, and built-in commands. Implemented signal handling, process synchronization, background job tracking, and resource cleanup.

Key features:

* Process creation and execution using fork(), execvp(), and waitpid().
* Multi-stage pipelines using pipe() and dup2().
* Background job management using doubly linked lists.
* Signal handling using SIGCHLD and SIGUSR2.
* Built-in commands including cd, fg, bglist, and exit.
* Standard input, output, and error redirection.

Tech stack: C, Linux, POSIX, Unix System Calls, Process Management, IPC.
