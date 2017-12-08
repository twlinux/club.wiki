**Hashcat** is a password <span title="It's really just a password cracker.">"recovery"</span> utility.

<details><summary><b>Background</b></summary>
<p>
Passwords are most often stored using one-way <a href="https://simple.wikipedia.org/wiki/Cryptographic_hash_function" target="_blank">cryptographic hash functions</a>.
</p>
<p>
Windows uses their own proprietary <a href="https://en.wikipedia.org/wiki/NT_LAN_Manager" target="_blank">NTLM</a> protocols.
</p>
<p>
Most UNIX systems use the more common <a href="https://en.wikipedia.org/wiki/SHA-2" target="_blank">SHA-512</a> algorithm.
</p>
<p>
Password storage is a critical responsibility. Systems today employ increasingly complex solutions, such as <a href="https://en.wikipedia.org/wiki/Salt_(cryptography)" target="_blank" title="potatoes">hash and salt</a>.
</p>
<p>
Computing a large number of hashes is resource intensive. An alternative method is to use <a href="https://en.wikipedia.org/wiki/Rainbow_table" target="_blank">rainbow tables</a>, which are large databases of pre-hashed data. This is a trade-off between reducing computational load for greater disk storage requirements.
</p>
<hr />
</details>
<br />
Passwords can be brute-forced (trying every possible combination) or you can try a dictionary attack (testing specific words from a list).

The [Metasploit frameworks provides a few wordlists](https://github.com/rapid7/metasploit-framework/tree/master/data/wordlists), which can be founds in Kali under the directory `/usr/share/metasploit-framework/data/wordlists`.

### Example

To guess what kind of hash you have, try [hash-identifier](https://tools.kali.org/password-attacks/hash-identifier).

```bash
hashcat -m 100 -a 0 -w 3 --status --status-timer=1 -o hashcat.out --outfile-format=3 input.hash /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt
```

Flag                  |Option                |Parameter setting
----------------------|----------------------|----------------------
`-m 100`              |hash mode             |SHA1
`-a 0`                |attack mode           |straight (dictionary attack)
`-w 3`                |workload profile      |high performance (higher resource consumption)
`--status`            |display status        |enable automatic update of the status screen
`--status-timer=10`   |status timer          |update status screen every 10 seconds
`-o hashcat.out`      |outfile               |write recovered hashes to hashcat-run0.out
`--outfile-format=3`  |Outfile format        |hash[:salt]:plain

Using `input.hash` as an input file, and `/usr/share/metasploit-framework/data/wordlists/unix_passwords.txt` as the dictionary.
