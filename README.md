# OverTheWire Bandit Walkthrough & Notes

Command-line and Git notes from completing the OverTheWire Bandit wargame (including Levels 20–33).

> **Security Notice:** Real passwords and private SSH keys are intentionally omitted or redacted.

## What This Repository Covers
- Port connections and output filtering (`nc`, `grep`)
- SSH authentication, key permissions (`chmod 600`), and `scp -P` vs `ssh -p`
- Restricted shells / pagers (`more`, `showtext`) and `vim` shell escapes (`:set shell=/bin/bash`, `:shell`)
- Git workflows: `git clone`, `git log -p`, `git branch -a`, `git checkout`, `.gitignore`, `git add -f`, `git config`, and `pre-receive` hook validation

## Folder Structure
- `README.md` — Project overview and topics covered
- `.gitignore` — Ignored sensitive and temporary files
- `notes/` — Level-by-level command notes, explanations, and troubleshooting
