## jobs

- `command1 &` runs `command1` in the background.
- `jobs` lists the current jobs in the environment. 
- <kbd>CTRL-Z</kbd> sleeps a command with <samp>SIGSTOP</samp>.
- `bg [job_id]` sends a job to the background.
- `fg [job_id]` gives a job foreground control (input stream)


## Killing programs

<kbd>CTRL-C</kbd> usually cancels the foreground command by sending <samp>SIGINT</samp> (C) or a <samp>KeyboardInterrupt</samp> (Python).

If you have zombie processes or frozen applications, simply find them and shut them down through the task manager (gnome-system-monitor). Or, 

- `ps` displays information about the current process (probably the shell) and its child processes (background processes executed by the shell).
    - `ps -g` displays information about all running groups of commands. 
- `pidof PROGRAM` reports the `pid` of that program.
- `kill -kill PID` or `kill -9 PID` sends <samp>SIGKILL</samp> (which cannot be caught or ignored), terminating the process.
- `killall PROGRAM` ends processes by name. 
- `top` or `htop` are high-level text-mode task managers. 