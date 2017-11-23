https://tools.kali.org/information-gathering/sslstrip

> sslstrip is a tool that transparently hijacks HTTP traffic on a network, watch for HTTPS links and redirects, and then map those links into look-alike HTTP links or homograph-similar HTTPS links.

sslstrip can fail against [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security).

## 1. modify iptables.

[iptables](https://wiki.archlinux.org/index.php/iptables) is used to configure the Linux firewall.


*****

Based on

https://www.cybrary.it/0p3n/using-sslstrip-in-kali-linux/