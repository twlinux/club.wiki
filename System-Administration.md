## User creation

Default settings for user creation is found in `/etc/default/useradd`.

Example of creating a user with the username "jenni" and a new home directory at `/home/jenni/`

```sh
useradd -m jenni
```

### Optional parameters

- Set a real name: `-c "Jennings Zhang"`
- Specify a shell (bash): `-s /bin/bash`
- Group: use `-U` to add as a normal user, or `-G wheel` to add as an administrator.

### Setting a password

```sh
passwd jenni
```

Optionally, populate the home directory after logging in with `xdg-user-dirs-update`.


## User permissions

`sudo` is used to delegate administrative responsibilities to UNIX users.

https://help.ubuntu.com/community/Sudoers

```sh
# let normal user "jenni" use `apt` (on ALL hosts)
jenni  ALL= /usr/bin/apt
```

## Remote system administration

### Telnet

> Telnet is the traditional protocol for making remote console connections over TCP.

The telnet daemon running on a server listens for telnet connections on TCP port 23.

Ubuntu: `sudo apt install telnetd`

> Telnet traffic is easily sniffed for passwords and connections should never be made over any untrusted network [...] For a secure alternative see [SSH](https://wiki.archlinux.org/index.php/Secure_Shell).

https://help.ubuntu.com/community/SSH

*****

[1] Documentation about telnet reproduced from https://wiki.archlinux.org/index.php/telnet under the [GNU FDL 1.3](https://www.gnu.org/licenses/fdl-1.3.txt)

