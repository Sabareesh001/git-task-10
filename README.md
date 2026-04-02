# Task 10: Git Reflog - Recovering Lost Commits

## Objective

Learn how to use git reflog to recover lost commits and understand Git's safety mechanisms:

- View the reference log (reflog) to see all HEAD changes
- Recover deleted commits or branches
- Understand how reflog differs from regular logs
- Use reflog for debugging and recovery
- Navigate through your Git history safely

## Setup Instructions

This task is part of the git-fundamentals project. Ensure you have:

- Git installed on your system
- A local git repository initialized in this directory
- Basic knowledge of git commits and branches
- Understanding of Git history and HEAD references
- A code editor (VS Code recommended)

## Exercise Overview

Git reflog is a powerful tool that records every change to HEAD in your repository. Unlike `git log` which shows the project's commit history, reflog shows the history of where you've been. This is invaluable for recovering work that was accidentally deleted.

### Files Included

- **index.html** - HTML template with basic structure
- **styles.css** - CSS styling for the project
- **index.js** - JavaScript initialization code

## Key Concepts

### What is Reflog?

Reflog (reference logs) records updates to the tips of branches and other references. Git keeps this information locally for 90 days by default.

**Key differences from `git log`:**

- Shows **reference movements**, not commit order
- Includes **deleted commits** and branches
- Shows **reset**, **rebase**, **merge** operations
- Local to your repository only

### Basic Reflog Commands

**View reflog:**

```bash
# Show reflog for HEAD
git reflog

# Show reflog for specific branch
git reflog master

# Show reflog with detailed format
git reflog show
```

**Example output:**

```
7cf90e6 HEAD@{0}: commit: Add JavaScript file
1d2450f HEAD@{1}: commit: Add CSS stylesheet
68c6a26 HEAD@{2}: commit: Initial commit
```

### Recovering Lost Commits

**Recover deleted branch:**

```bash
# Find the commit in reflog
git reflog

# Recreate the branch at that commit
git checkout -b recovered-branch 7cf90e6
```

**Undo a reset:**

```bash
# See what you reset
git reflog

# Reset back to before the reset
git reset --hard HEAD@{1}
```

**Recover a deleted commit:**

```bash
# Find commit hash in reflog
git reflog

# Create branch pointing to that commit
git branch recovery 7cf90e6
```

### Advanced Reflog Usage

**Following branch history:**

```bash
# See all changes to a specific branch
git reflog master

# Go back 5 positions in history
git checkout HEAD@{5}
```

**Combining reflog with other tools:**

```bash
# Find commits in reflog but not in current branch
git log --oneline --graph $(git reflog show --all --format=%h)

# Search reflog for specific changes
git reflog | grep "merge"
```

## Important Notes

- Reflog is **local** - doesn't exist on remote repositories
- Entries expire after **90 days** by default (configurable)
- Provides a **safety net** for accidental deletions
- **Not meant for undo** alone - use with caution
- Useful for **auditing** repository changes

## Best Practices

1. Use reflog when you need to **find a lost commit**
2. Combine with `git show` to **inspect commits** before recovering
3. Remember reflog is **local** - backup important branches
4. Use `git reset --hard HEAD@{n}` for **complete recovery**
5. Document why you needed recovery for **team awareness**
