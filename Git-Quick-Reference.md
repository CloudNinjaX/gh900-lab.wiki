Welcome to the gh900-lab wiki!
# Git Quick Reference

A short guide to the Git commands and GitHub workflow used in the **gh900-lab** repository.

## How Git works

Working folder → `git add` → Staging area → `git commit` → Local repo → `git push` → GitHub

## Getting started

| Task | Command |
|---|---|
| Create a new repo | `git init` |
| Copy this repo to your PC | `git clone https://github.com/CloudNinjaX/gh900-lab.git` |
| Check the linked remote | `git remote -v` |

## Everyday commands

| Task | Command |
|---|---|
| See what changed | `git status` |
| Stage a file | `git add <file>` |
| Stage everything | `git add .` |
| Save a snapshot | `git commit -m "Describe the change"` |
| Upload to GitHub | `git push` |
| Get the latest changes | `git pull` |
| View history | `git log --oneline` |

## Branching

| Task | Command |
|---|---|
| List branches | `git branch` |
| Create and switch to a branch | `git switch -c <branch-name>` |
| Switch branch | `git switch main` |
| Merge a branch into the current one | `git merge <branch-name>` |

## Contribution workflow

1. Create a branch: `git switch -c docs/my-change`
2. Make your changes and commit them.
3. Push the branch: `git push -u origin docs/my-change`
4. Open a **pull request** on GitHub into `main`.
5. After review, **merge** the pull request and delete the branch.
6. Update your local copy: `git switch main` then `git pull`

## Tips

- Run `git status` often. It usually tells you what to do next.
- Write clear commit messages, for example "Add quickstart guide" rather than "update".
- Keep each branch focused on one change.
- In Windows PowerShell 5.1 (and ISE), Git progress messages can appear in red. That isn't an error. Use PowerShell 7 (`pwsh`) or VS Code to avoid it.

## Related pages

- [[Home]]