# Linux user and group cheat sheet
 
Commands that change accounts need `sudo`. Replace `alice` and `dev` with your own user and group names.
 
## Users
 
| Task | Command | What the arguments mean |
| --- | --- | --- |
| Create a user with a home directory and Bash | `sudo useradd -m -s /bin/bash alice` | `-m` creates the home directory; `-s` sets the login shell; `alice` is the new username |
| Create a user interactively (Debian, Ubuntu) | `sudo adduser alice` | `alice` is the new username; it prompts for the password and details |
| Rename a user | `sudo usermod -l newname alice` | `-l` sets the new login name; `alice` is the current one. The home directory keeps its name |
| Move the home directory | `sudo usermod -d /home/newdir -m alice` | `-d` sets the new home path; `-m` moves the existing contents there |
| Change the login shell | `sudo usermod -s /bin/bash alice` | `-s` is followed by the path of the shell |
| Change the user ID | `sudo usermod -u 2000 alice` | `-u` is followed by the new UID |
| Delete a user, keep the home directory | `sudo userdel alice` | With no options, the home directory is kept |
| Delete a user, home directory and mail spool | `sudo userdel -r alice` | `-r` also removes the home directory and mail spool |
 
⚠️ `userdel -r` permanently deletes files, so back up anything you need first.
 
## Groups
 
| Task | Command | What the arguments mean |
| --- | --- | --- |
| Create a group | `sudo groupadd dev` | `dev` is the new group name |
| Rename a group | `sudo groupmod -n newname dev` | `-n` sets the new name; `dev` is the current one |
| Change the group ID | `sudo groupmod -g 2000 dev` | `-g` is followed by the new GID |
| Delete a group | `sudo groupdel dev` | `dev` is the group to remove; it can't be a user's primary group |
| Add a user to a group | `sudo usermod -aG dev alice` | `-a` appends; `-G` names supplementary groups (comma-separated for several) |
| Remove a user from a group | `sudo gpasswd -d alice dev` | `-d` deletes a member; the user comes first, then the group |
| Change the primary group | `sudo usermod -g dev alice` | Lowercase `-g` sets the primary group, which must already exist |
| Grant sudo (Debian, Ubuntu) | `sudo usermod -aG sudo alice` | Appends `alice` to the `sudo` group |
| Grant sudo (RHEL, Fedora) | `sudo usermod -aG wheel alice` | Appends `alice` to the `wheel` group |
 
⚠️ Keep the `-a` in `-aG`. Using `-G` alone replaces all of the user's supplementary groups. New membership applies at the next login.
 
## Passwords, locking and expiry
 
| Task | Command | What the arguments mean |
| --- | --- | --- |
| Set or reset a password | `sudo passwd alice` | `alice` is whose password to set |
| Change your own password | `passwd` | No argument means the current user |
| Force a password change at next login | `sudo chage -d 0 alice` | `-d` sets the date of the last password change; `0` forces a change |
| Require a new password every 90 days | `sudo chage -M 90 alice` | `-M` sets the maximum number of days a password stays valid |
| Show password and account expiry | `sudo chage -l alice` | `-l` lists the current settings |
| Lock the password | `sudo usermod -L alice` | `-L` puts `!` before the password hash |
| Unlock the password | `sudo usermod -U alice` | `-U` removes that `!` |
| Suspend the account | `sudo usermod -L -e 1 -s /usr/sbin/nologin alice` | `-L` locks the password; `-e 1` expires the account (a date in 1970); `-s` sets a shell that refuses logins |
| Restore it (if the shell was Bash) | `sudo usermod -U -e "" -s /bin/bash alice` | `-U` unlocks; `-e ""` clears the expiry date; `-s` restores the shell |
| End the user's running processes | `sudo pkill -KILL -u alice` | `-KILL` sends a signal that can't be ignored; `-u` selects processes by user |
 
`usermod -L` alone does not stop SSH key logins. Suspending also leaves running processes alive, and `pkill -KILL` ends them without saving work.
 
## Looking up and switching users
 
| Task | Command | What the arguments mean |
| --- | --- | --- |
| Show a user's IDs and groups | `id alice` | `alice` is the user to look up; omit it for yourself |
| Show group names only | `groups alice` | `alice` is the user to look up; omit it for yourself |
| Show the account entry | `getent passwd alice` | `passwd` is the database to search; `alice` is the key |
| Show a group and its listed members | `getent group dev` | `group` is the database; `dev` is the group name |
| Show who is logged in | `who` or `w` | No arguments needed; `w` also shows what each user is running |
| Show login history | `last` | No arguments shows all recorded logins |
| Open a login shell as another user | `su - alice` | `-` loads that user's login environment; `alice` is the target user |
| Run one command as another user | `sudo -u alice whoami` | `-u` picks the user; `whoami` is the command to run |
| Open a root shell | `sudo -i` | `-i` starts a login shell, as root by default |
| Start a shell with a different current group | `newgrp dev` | `dev` becomes the current group in the new shell |
 
## Account files and safe editing
 
| File | Contents | Edit with | What the command means |
| --- | --- | --- | --- |
| `/etc/passwd` | Accounts, IDs, home directories, shells | `sudo vipw` | Opens the file with a lock against concurrent changes |
| `/etc/shadow` | Password hashes and expiry | `sudo vipw -s` | `-s` selects the shadow file |
| `/etc/group` | Groups and members | `sudo vigr` | Opens the group file with a lock |
| `/etc/gshadow` | Secure group data | `sudo vigr -s` | `-s` selects the shadow group file |
| `/etc/sudoers` | Sudo rules | `sudo visudo` | Checks the syntax before saving |
| `/etc/login.defs` | Defaults such as UID ranges | any editor with `sudo` | `sudo` gives write access |
| `/etc/skel/` | Files copied into new home directories | any editor with `sudo` | `sudo` gives write access |
 
After manual edits, check consistency with `sudo pwck` and `sudo grpck`.
 
