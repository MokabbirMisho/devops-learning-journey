# Git Branching

A branch allows me to work on changes independently
without directly affecting the main branch.

## Branch Commands

| Command                  | Description                             |
| ------------------------ | --------------------------------------- |
| `git branch`             | List local branches                     |
| `git branch <name>`      | Create a branch                         |
| `git switch <name>`      | Switch to a branch                      |
| `git switch -c <name>`   | Create and switch to a branch           |
| `git checkout -b <name>` | Create and switch to a branch           |
| `git merge <name>`       | Merge a branch into the current branch  |
| `git branch -d <name>`   | Delete a merged branch                  |
| `git branch -a`          | List local and remote-tracking branches |

## Why Use Branches?

- Develop new features independently.
- Fix bugs without directly changing the main branch.
- Collaborate with other developers.
- Review changes before merging.
