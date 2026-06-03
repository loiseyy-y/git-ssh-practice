# git-ssh-practice

SSH uses two keys, a private one that stays on your computer and a public one on GitHub, so your password is never sent online.

HTTPS passwords can be guessed, stolen or hacked, which makes them less secure than SSH keys.

Even if someone sees your public key, they cannot use it to figure out your private key.

If someone steals your HTTPS password they get in immediately, but with SSH they also need your key file from your computer.

SSH creates a unique code for every login session, so a hacker cannot reuse an old one to get in.

