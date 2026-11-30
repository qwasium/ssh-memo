# Miscellaneous Notes

## Permissions for `~/.ssh`

```text
~/.ssh/                         700  drwx------
├── authorized_keys              600  -rw-------
├── config                       600  -rw-------
├── known_hosts                  600  -rw-------
├── id_ed25519                   600  -rw-------
├── id_ed25519.pub               644  -rw-r--r--
├── id_rsa                       600  -rw-------
├── id_rsa.pub                   644  -rw-r--r--
└── environment                  600  -rw-------
```

## Secure Copy

Copy file from through SSH.

`scp <src> <dest>`

### client -> host

From client: `scp <client source file path> <host user>@<host address>:<host destination file path>`

```mermaid
sequenceDiagram
  client ->> server: scp /path/to/src chicken@192.168.10.100:/path/to/dest
  client -->> server: src file -> dest file
```

### host -> client

From client: `scp <host user>@<host address>:<host source file path> <client destination file path>`

```mermaid
sequenceDiagram
  client ->> server: scp chicken@192.168.10.100:/path/to/src /path/to/dest
  server -->> client: dest file <- src file
```

## SFTP

SSH File Transfer Protocol.

`sftp <host user>@<host address>`

```bash
sftp chicken@192.168.10.100
```

See `man sftp` -> INTERACTIVE COMMANDS

- **host** -> **client**: `get`
- **client** -> **host**: `put`

Or... just use `midnight commande`.

```bash
sudo apt update
sudo apt install mc
```

## SSH to Link Local Machine

You need a way to resolve the host address (link/internet layer).

SSH is an application layer protocol.

No magic here.

## Change/Remove Passphrase from Private Key

```bash
ssh-keygen -p -f <path/to/eprivate key>
```

## BkSp, Tab, etc. keys don't work on SSH host shell

This is likely because stty settings =`$TERM` that is usually set automaticaly didn't work for some reason.

Set `$TERM` manually.

For client side `~/.ssh/config`: `SetEnv TERM=xterm256color`

You can also add to configuration to login script on server side:

```
# ~/.bashrc
if [[ -n $SSH_CONNECTION ]]; then
    export TERM='vt100'
fi
```

