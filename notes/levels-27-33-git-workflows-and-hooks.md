# Levels 27–33: Git History, Branches & Hooks

## Commands Used
- `git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo`
- `cd repo && cat README.md`
- `printf "May I come in?\n" > key.txt && cat -A key.txt`
- `git add -f key.txt`
- `git config user.name "<Name>" && git config user.email "<email>"`
- `git commit -m "Add key.txt with expected content"`
- `git push origin master`

## Why They Are Used
- `git clone` downloads the remote repository locally; `cd repo` enters the Git working tree.
- `git add -f` stages a file even if it matches an ignore rule.
- `git config` sets author metadata required to create commits.
- `git push origin master` sends commits to the remote `master` branch so remote hooks can run.

## What Happened / Troubleshooting
- Running Git commands outside `repo` caused `not a git repository` errors.
- Missing Git email configuration blocked `git commit` until `user.name` and `user.email` were set.
- The remote `pre-receive` hook rejected pushes (`Wrong!`) until `key.txt` matched the exact string and casing (`May I come in?`) with no extra space before `?`.
