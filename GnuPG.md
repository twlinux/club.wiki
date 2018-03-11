https://twlinux.github.io//2017-10-17-crypto/

For more details, see <https://wiki.archlinux.org/index.php/GnuPG>

Install the [gnupg](https://packages.ubuntu.com/artful/gnupg) package.

Generate a key pair:

```sh
gpg --full-gen-key
```

For the commands below:

- `public.key` refers to a public key (ASCII).
- `user-id` identifies a key. It can be the key ID< fingerprint, or a person's name or email address.
- `doc` represents an unencrypted file.
- `doc.gpg` represents an encrypted file.

### Export your public key

```sh
gpg --output public.key --armor --export user-id
```

### Decryption

```sh
gpg --output doc --decrypt doc.gpg
```


### Importing a public key

```sh
gpg --import public.key
```

### Encryption

```
gpg --recipient user-id --encrypt doc
```
