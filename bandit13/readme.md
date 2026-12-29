# OverTheWire Bandit — Level 13 → Level 14

## Objective
Log in to the `bandit14` account using a private SSH key (`sshkey.private`) provided in the home directory of `bandit13`, then retrieve the password stored in `/etc/bandit_pass/bandit14`.

## Key Commands
- `ls -la` — Verified the `sshkey.private` file in the `bandit13` home directory.
- `scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .` — Copied the private key to my local machine.
- `chmod 600 sshkey.private` — Restricted file permissions to owner read/write only so SSH would accept the key.
- `ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220` — Authenticated into `bandit14` using SSH key-based login.
- `cat /etc/bandit_pass/bandit14` — Read the password for the next level.

## What I Learned
- **SSH key authentication:** Using `-i` lets you specify a private key file instead of a password.
- **Least-privilege permissions:** SSH rejects private keys with overly open permissions; setting `600` (`-rw-------`) ensures only the owner can read or write the file.

## Evidence
![copied the ssh key into my local machine](copied_with_scp.png)
![Authenticated with ssh key and changging permissions](authenticated_and_permissions.png)
