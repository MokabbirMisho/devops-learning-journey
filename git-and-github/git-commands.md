# Basic Git Commands

Git is a distributed version control system that helps track
changes in files and manage different versions of a project.

GitHub is a platform for hosting Git repositories and
collaborating with other developers.

## Git Configuration

| Command                          | Description         |
| -------------------------------- | ------------------- |
| `git config --global user.name`  | Check Git username  |
| `git config --global user.email` | Check Git email     |
| `git config --list`              | List configurations |

## Repository Management

| Command                   | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| `git init`                | Initialize a local repository                                 |
| `git clone <url>`         | Clone a remote repository                                     |
| `git status`              | Check repository status                                       |
| `git add <file>`          | Stage a specific file                                         |
| `git add .`               | Stage changes in the current directory and its subdirectories |
| `git commit -m "message"` | Commit staged changes                                         |
| `git push`                | Push local commits to a remote repository                     |
| `git pull`                | Fetch and integrate remote changes                            |
| `git log`                 | View commit history                                           |
| `git remote -v`           | View remote repository URLs                                   |

## Basic Git Workflow

1. Make changes to files.
2. Check changes using git status.
3. Stage changes using git add.
4. Save changes using git commit.
5. Upload commits using git push.
