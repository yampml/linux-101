# UFW Cheatsheet

UFW (Uncomplicated Firewall) is a front end for configuring the Linux netfilter firewall. It is preinstalled on Ubuntu but disabled by default. Most commands need `sudo`.

## Safe first-time setup

> **Warning:** on a remote machine, allow SSH *before* enabling UFW, or you may lock yourself out.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH            # or your custom port: 2222/tcp
sudo ufw enable
sudo ufw status verbose
```

## Status and control

| Command | Purpose |
|---|---|
| `ufw status` | Show active rules |
| `ufw status verbose` | Also show defaults and logging level |
| `ufw status numbered` | Show rule numbers |
| `ufw show added` | List your rules, even while inactive |
| `ufw enable` / `ufw disable` | Turn on or off (persists across reboots) |
| `ufw reload` | Reload rule files |
| `ufw reset` | Disable and remove your rules |

## Allow, deny, reject, limit

| Action | Effect |
|---|---|
| `allow` | Accept |
| `deny` | Drop silently |
| `reject` | Refuse and tell the sender |
| `limit` | Accept, but rate-limit repeated connections |

```bash
ufw allow 80/tcp
ufw allow 6000:6007/tcp                         # range (protocol required)
ufw allow proto tcp to any port 80,443          # several ports
ufw allow 'Nginx Full'                          # application profile
ufw deny 23
ufw limit ssh
```

## Filter by address or interface

```bash
ufw allow from 192.168.1.10
ufw allow from 192.168.1.0/24 to any port 22 proto tcp
ufw deny from 203.0.113.5
ufw allow in on eth0 to any port 80
ufw deny out 25
ufw allow 8080/tcp comment 'dev server'
```

## Order, insert, delete

The first matching rule wins, so put specific rules above general ones.

```bash
ufw insert 1 deny from 203.0.113.5   # add at the top
ufw status numbered
ufw delete 3                         # by number (numbers shift afterwards)
ufw delete allow 80/tcp              # by rule
```

## Argument syntax

```
ufw allow|deny|reject|limit [in|out [on INTERFACE]] [log|log-all] [proto PROTOCOL]
    [from ADDRESS [port PORT]] [to ADDRESS [port PORT]] [comment 'TEXT']

ufw default allow|deny|reject [incoming|outgoing|routed]
ufw logging on|off|low|medium|high|full
```

## Help and testing

```bash
ufw --help
man ufw                          # then /RULE SYNTAX
ufw --dry-run allow 80/tcp       # preview without applying
ufw app list
ufw app info OpenSSH
```

## Logs

```bash
sudo ufw logging on
sudo journalctl -k | grep UFW
sudo tail -f /var/log/ufw.log    # if rsyslog is installed
```

## Under the hood

- Your rules: `/etc/ufw/user.rules`, `user6.rules`
- Advanced rules: `/etc/ufw/before.rules`, `after.rules`
- Defaults: `/etc/default/ufw`

```bash
ss -tlnp                         # what is listening
sudo iptables -S                 # includes rules UFW doesn't manage
sudo nft list ruleset
```

## Gotchas

- `ufw status` shows only rules added through UFW.
- **Docker published ports bypass UFW.** Bind to `127.0.0.1` or filter in the `DOCKER-USER` chain.
- **Kubernetes nodes:** allow the required ports first (for example 6443 and 10250, plus your CNI's).
- Avoid `iptables -F`; it wipes rules from UFW, Docker and Kubernetes in the filter table.