`CAPITAL LETTERS` describe a required argument. 

[square brackets] indicate optional parameters, flags, or options. 

The basic command syntax looks like this: 

`command --option PARAMETER`

# List of common commands

- `echo STRING` outputs the string. 
- `ls [-alh] [dir]` displays the contents of the directory `DIR`.
    - `ls -a` lists all files, including `.` and `..`, as well as hidden files (which filenames begin with `.`).
    - `ls -l` lists files with metadata, such as permissions, owner, size, and date. 
        - `ls -lh` reports the information in "human readable" format. 
- `cd DIR` changes the current working directory to `DIR`.
- `mkdir DIR` creates a new directory.
- `rmdir DIR` deletes an empty directory. 
- `rm FILE` deletes a file. (accepts multiple parameters)
- `touch FILE` creates a blank file called `FILE`.
- `cat` concatenates the input stream and prints to the output stream.
    - `cat FILE` prints the content of `FILE`
    - `cat > FILE` will write the standard input stream out to `FILE`. End this command by pressing CTRL-D.
- `man COMMAND` shows the manual page for `COMMAND`.
- `sudo COMMAND` runs `COMMAND` with superuser (root) privileges. 

# GNU coreutils and scripting
- `alias SHORTCUT=LONG_COMMAND` defines SHORTCUT to automatically execute LONG_COMMAND. 
- `grep REGEX` filters the input stream based on a [regular expression](https://www.gnu.org/software/findutils/manual/html_node/find_html/grep-regular-expression-syntax.html). 
    - `fgrep` or `grep -F` forces literal evaluation of string. 
    - I strongly recommend you add `alias grep='grep --color' to your shell's rc file.

### bash features, pipes and logic

Note: an **exit status** of 0 indicates success or normal execution. 

- `command1 &` runs `command1` in the background.
- `jobs` lists the current jobs in the environment. 
- CTRL-Z sleeps a command with `SIGSTOP`.
- `bg [job_id]` sends a job to the background.
- `fg [job_id]` gives a job foreground control (input stream)
- `command1 && command2`: `command2` runs if `command1` succeeds.
- `command1 || command2`: `command2` runs if `command1` fails.
- `command1 | command2`: output from `command1` is piped to the input stream of `command2`.
- `command1 > FILE`: the output from `command1` is written to `FILE`.
- `command1 >> FILE`: the output from `command1` is appended to the end of `FILE`.
- `command1 < FILE`: the content of `FILE` is used as input for `command1`.

# UNIX System administration
- `nano [file]` opens an easy-to-use text-based text editor.
- `vim [file]` opens an advanced text-based text editor.
- `systemctl enable|disable [--now] SERVICE` will configure a daemon to start on boot. 
- `ln -s TARGET LINKNAME` creates a symbolic link.
- `sudo -s` enters `$SHELL` as the root user.
- `sudoedit FILE` edits a file as the root user. (`$SUDO_EDITOR` must be set, recommend `rvim`)
- `dmesg [-H]` print the kernel ring buffer (debug messages produced by the kernel) 
- `journalctl -b [-r]` shows systemd log entries from the current boot.

# OH NO
`CTRL-C` ususally cancels the foreground command by sending `SIGINT` or a `KeyboardInterrupt`.

If you have zombie processes or frozen applications, simply find them and shut them down through the task manager (gnome-system-monitor). Or, 

- `ps` displays information about the current process (probably the shell) and its child processes (background processes executed by the shell).
    - `ps -g` displays information about all running groups of commands. 
    - `ps 
- `pidof PROGRAM` reports the `pid` of that program.
- `kill -kill PID` or `kill -9 PID` sends `SIGKILL` (which cannot be caught or ignored), terminating the process.
- `killall PROGRAM` ends processes by name. 
- `top` or `htop` are high-level text-mode task managers. 