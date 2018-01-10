https://twlinux.github.io/2017-10-24-sysadmin/

Systemd is the default [`init`](http://www.tldp.org/LDP/intro-linux/html/sect_04_02.html) solution to many modern Linux distros. It manages daemons (background services).

`systemd-analyze blame` reports the services that started at boot, in descending order of CPU time.

`systemctl start|stop UNIT` activates (starts) or deactivates) a unit **immediately**.

`systemctl enable|disable [--now] UNIT` enables or disables services from **starting at boot**.

`systemctl status UNIT` shows runtime status (active (running), inactive (dead), failed) and log messages of a unit.

`systemctl kill UNIT` forces the service to end.

`systemctl restart UNIT` restarts a unit.