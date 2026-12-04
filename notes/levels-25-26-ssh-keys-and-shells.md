# Levels 25–26: SSH Keys & Restricted Shells

## Commands Used
- `ssh -i <keyfile> -p 2220 bandit26@bandit.labs.overthewire.org`
- Inside `more` pager (when output exceeds terminal height): press `v` to open `vim`
- Inside `vim`: `:set shell=/bin/bash` then `:shell`

## Why They Are Used
- `-i` specifies the SSH private key; `-p 2220` sets the Bandit SSH port.
- Escaping a restricted wrapper/pager into `/bin/bash` allows running interactive commands and binaries in the home directory.

## What Happened / Troubleshooting
- Non-interactive commands or narrow/tall terminal output can stall or exit before giving an interactive shell.
- Resizing the terminal window to trigger `more` and switching to `/bin/bash` via `vim` resolved the shell constraint.
