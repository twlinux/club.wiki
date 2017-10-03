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
- `apt` provides a high-level front-end to the Debian package manager. 
    - `apt update` downloads all packages' information. 
    - `apt upgrade [pkg]` upgrades the specified package, or upgrades every installed out-of-date package.
    - `apt install PKG` installs the package listed. (accepts multiple parameters, must be ran as root)
    - `apt remove [--purge] PKG` uninstalls the package. (must be ran as root)
        - `--purge`, all (modified) configuration and data files are deleted as well.
    - `apt autoremove` removes all orphaned packages (unused dependencies). (must be ran as root)
    - `apt search KEYWORD` searches the repository for `KEYWORD`.

# GNU coreutils and scripting
- `alias SHORTCUT=LONG_COMMAND` defines SHORTCUT to automatically execute LONG_COMMAND. 
- `grep REGEX` filters the input stream based on a [regular expression](https://www.gnu.org/software/findutils/manual/html_node/find_html/grep-regular-expression-syntax.html). 
    - `fgrep` or `grep -F` forces literal evaluation of string. 
    - I strongly recommend you add `alias grep='grep --color' to your shell's rc file.

# UNIX System administration
- `nano [file]` opens an easy-to-use text-based text editor.
- `vim [file]` opens an advanced text-based text editor.
- `systemctl enable|disable [--now] SERVICE` will configure a daemon to start on boot. 
- `hostnamectl set-hostname HOSTNAME` sets the machine's [hostname](https://en.wikipedia.org/wiki/Hostname#Restrictions_on_valid_hostnames).
- `ln -s TARGET LINKNAME` creates a symbolic link.
- `sudo -s` enters `$SHELL` as the root user.
- `sudo visudo` configures sudoers rules. 
- `sudoedit FILE` edits a file as the root user. 

# OH NO
`CTRL-C` ususally cancels the foreground command by sending `SIGINT` or a `KeyboardInterrupt`.