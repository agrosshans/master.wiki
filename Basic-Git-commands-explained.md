# Basic Git commands explained

Explain what basic Git commands are and how to use them. Include commands like `git status`, `git init`, `git clone`, `git add`, `git commit`, `git push`, and `git pull`. Provide examples for each command.

## Copilot

# Basic Git Commands Guide

Git is a version control system that helps you track changes to files and collaborate with others. Here are the essential commands you need to know:

## 1. **git init** – Initialize a New Repository

Creates a new Git repository in your current directory.

```bash
git init
```

**Example:**
```bash
cd my-project
git init
# Output: Initialized empty Git repository in /path/to/my-project/.git/
```

This creates a `.git` folder that stores all version history and metadata.

---

## 2. **git clone** – Copy an Existing Repository

Downloads a complete copy of a remote repository to your local machine.

```bash
git clone <repository-url>
```

**Example:**
```bash
git clone https://github.com/username/my-repo.git
# Output: Cloning into 'my-repo'...
# remote: Counting objects: 100% (42/42)
# Receiving objects: 100% (42/42), 8.50 KiB | 1.28 MiB/s, done.
```

This creates a directory named `my-repo` with all files and history.

---

## 3. **git status** – Check Repository Status

Shows which files have been modified, staged, or are untracked.

```bash
git status
```

**Example:**
```bash
git status
# Output:
# On branch main
# Changes not staged for commit:
#   (use "git add <file>..." to stage for commit)
#         modified:   README.md
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#         new-file.txt
```

---

## 4. **git add** – Stage Changes

Prepares files to be included in the next commit. You can stage individual files or all changes.

```bash
# Stage a specific file
git add <filename>

# Stage all changes
git add .
```

**Example:**
```bash
# Stage one file
git add README.md

# Stage all modified and new files
git add .

# Verify with git status
git status
# Output:
# Changes to be committed:
#   (use "git restore --staged <file>..." to unstage)
#         modified:   README.md
#         new file:   new-file.txt
```

---

## 5. **git commit** – Save Changes to History

Creates a snapshot of your staged changes with a descriptive message.

```bash
git commit -m "Your commit message"
```

**Example:**
```bash
git commit -m "Add user authentication feature"
# Output:
# [main 3d4c2e1] Add user authentication feature
#  2 files changed, 15 insertions(+), 3 deletions(-)
```

**Best Practice:** Write clear, descriptive messages that explain *what* changed and *why*.

---

## 6. **git push** – Upload Changes to Remote Repository

Sends your local commits to the remote repository (e.g., GitHub).

```bash
git push <remote> <branch>
```

**Example:**
```bash
# Push to the main branch on origin (default remote)
git push origin main
# Output:
# Enumerating objects: 5, done.
# Counting objects: 100% (5/5), done.
# Writing objects: 100% (3/3), 268 bytes | 268.00 B/s, done.
# Total 3 (delta 1), reused 0 (delta 0), reused pack 0
# b4e8c2f..3d4c2e1  main -> main

# Shorthand (if tracking branch is set)
git push
```

---

## 7. **git pull** – Download and Merge Remote Changes

Fetches updates from the remote repository and merges them into your local branch.

```bash
git pull <remote> <branch>
```

**Example:**
```bash
# Pull updates from the main branch
git pull origin main
# Output:
# remote: Enumerating objects: 10, done.
# remote: Counting objects: 100% (10/10), done.
# Unpacking objects: 100% (6/6), done.
# From https://github.com/username/my-repo
#    2d4c1e2..b4e8c2f  main       -> origin/main
# Updating 2d4c1e2..b4e8c2f
# Fast-forward
#  feature.js | 5 ++++-
#  1 file changed, 4 insertions(+)

# Shorthand (if tracking branch is set)
git pull
```

---

## Typical Workflow Example

Here's how these commands work together:

```bash
# 1. Clone a repository
git clone https://github.com/username/my-repo.git
cd my-repo

# 2. Check the status
git status

# 3. Make changes to files (edit, create, delete)
# ... make your changes ...

# 4. Check what changed
git status

# 5. Stage your changes
git add .

# 6. Commit with a message
git commit -m "Implement new feature"

# 7. Pull latest changes from team (good practice before pushing)
git pull origin main

# 8. Push your changes
git push origin main
```

---

## Quick Reference Table

| Command | Purpose |
|---------|---------|
| `git init` | Create a new repository |
| `git clone <url>` | Copy an existing repository |
| `git status` | View file status |
| `git add <file>` | Stage changes |
| `git commit -m "msg"` | Save changes with message |
| `git push` | Upload commits to remote |
| `git pull` | Download and merge remote changes |

These commands form the foundation of Git workflow. As you get comfortable with these, you can explore more advanced features like branching, merging, and rebasing!