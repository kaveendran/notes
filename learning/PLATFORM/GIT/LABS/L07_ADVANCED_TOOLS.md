# Lab 07 — Advanced Tools: Bisect, Cherry-Pick, Worktree

> **Goal**: Master the power tools that senior engineers reach for — git bisect for bug hunting, cherry-pick for surgical commits, worktrees for parallel branches, and stash workflows.
> **Time**: ~45 minutes
> **Prereq**: [[L06_UNDOING_THINGS]]

---

## Setup

```bash
mkdir git-lab-07 && cd git-lab-07
git init
git config user.name "Lab User"
git config user.email "lab@example.com"
```

---

## Part 1 — git bisect (Binary Search for Bugs)

`git bisect` cuts your search space in half with each step. For a 1000-commit history, it finds the bad commit in ~10 steps.

### Build a history with a bug introduced at a known point

```bash
# Create 10 commits, one of which introduces a "bug"
for i in $(seq 1 10); do
  echo "feature $i code" >> app.py
  git add app.py
  git commit -m "commit $i"
done

# The "bug": commit 6 sets a value that breaks things
git log --oneline | tail -5    # find commit 6's SHA
```

We'll simulate the bug by checking if app.py contains "feature 6" (the "breaking change").

### Run bisect

```bash
git bisect start

# Tell Git the current state is broken
git bisect bad HEAD

# Tell Git a known good state (commit 3 was fine)
git bisect good HEAD~7         # 7 commits ago = commit 3

# Git will checkout the midpoint and wait for your assessment
git log --oneline -1           # see which commit we're on

# Test: is the bug here?
grep -q "feature 6" app.py && echo "BUG PRESENT" || echo "CLEAN"

# Mark accordingly
git bisect bad     # OR: git bisect good
```

Repeat: Git checks out a new midpoint, you test, you mark. After ~3 rounds Git identifies the exact commit.

```bash
# When bisect finishes:
# "<sha> is the first bad commit"

git bisect reset               # return to HEAD
```

### Automate bisect with a test script

```bash
# Create a test script
cat > /tmp/test.sh << 'EOF'
#!/bin/bash
grep -q "feature 6" app.py
# Exit 0 = good, Exit 1 = bad (for git bisect run)
# Invert: if "feature 6" is present, the commit is bad
if grep -q "feature 6" app.py; then
    exit 1   # bad
else
    exit 0   # good
fi
EOF
chmod +x /tmp/test.sh

git bisect start
git bisect bad HEAD
git bisect good HEAD~7

git bisect run /tmp/test.sh    # fully automatic!
git bisect reset
```

**Real-world use**: Replace the test script with your actual failing test (`pytest tests/test_regression.py`, returning 0 for pass, non-zero for fail).

---

## Part 2 — cherry-pick (Apply a Specific Commit)

Cherry-pick copies a commit from anywhere in the history and applies it to the current branch. Creates a new commit with a new SHA.

### Setup: two branches with different work

```bash
git switch -c release/v1

# Commits on release branch
echo "def stable_feature(): return True" > stable.py
git add stable.py && git commit -m "feat: stable feature"

echo "def stable_v2(): return 2" >> stable.py
git add stable.py && git commit -m "feat: stable v2"

# A critical fix commit we need on main too
cat > bugfix.py << 'EOF'
def critical_fix():
    # fixes the data corruption bug
    return "fixed"
EOF
git add bugfix.py && git commit -m "fix: critical data corruption bug"

# More release work
echo "def stable_v3(): return 3" >> stable.py
git add stable.py && git commit -m "feat: stable v3"

git log --oneline
# Note the SHA of "fix: critical data corruption bug"
```

Now apply just that fix to main without merging the whole release branch:

```bash
FIX_SHA=$(git log --oneline | grep "critical data corruption" | awk '{print $1}')

git switch main
git cherry-pick $FIX_SHA

git log --oneline
# The fix is now on main with a new SHA
# The fix is also still on release/v1
```

### Cherry-pick a range

```bash
git log release/v1 --oneline
# Pick the first 2 commits from release/v1 (not the fix, not v3)
FIRST=$(git log release/v1 --oneline | tail -4 | head -1 | awk '{print $1}')
SECOND=$(git log release/v1 --oneline | tail -3 | head -1 | awk '{print $1}')

git cherry-pick $FIRST^..$SECOND    # inclusive range
```

### Cherry-pick without committing

```bash
git cherry-pick --no-commit $FIX_SHA
git status           # changes are staged, not committed
# You can modify before committing
git commit -m "fix: port critical fix from release branch"
```

### Cherry-pick conflict resolution

```bash
# If cherry-pick hits a conflict:
# → resolve the conflict in the file
git add resolved-file.py
git cherry-pick --continue
# OR abort entirely:
git cherry-pick --abort
```

---

## Part 3 — git worktree (Two Branches at Once)

Worktrees let you check out multiple branches simultaneously in separate directories. No stashing, no switching.

**Use case**: You're deep in a feature. A hotfix is needed on main. You don't want to stash 20 files.

```bash
git switch main

# Add a worktree for the hotfix
git worktree add ../hotfix-work hotfix/urgent-patch
# Creates a new directory with hotfix/urgent-patch checked out

ls ../hotfix-work    # it's a full working directory

cd ../hotfix-work
echo "hotfix content" > hotfix.py
git add hotfix.py
git commit -m "fix: urgent hotfix"

# Go back to feature work — main worktree untouched
cd ../git-lab-07
git log --oneline    # still on main, clean

# List all worktrees
git worktree list

# Merge the hotfix (while staying in main worktree)
git merge hotfix/urgent-patch

# Clean up
git worktree remove ../hotfix-work
git branch -d hotfix/urgent-patch
```

You can have as many worktrees as you want. Each has its own index and HEAD. One limitation: you can't check out the same branch in two worktrees at once.

---

## Part 4 — Stash Workflows (Advanced)

You already know basic stash. Here are the power patterns.

### Stash with untracked files

```bash
echo "new untracked file" > untracked.py
git status              # shows untracked

git stash               # does NOT stash untracked files by default
git status              # untracked.py is still there

git stash push -u       # -u includes untracked files
git stash push -a       # -a includes untracked AND ignored files
```

### Partial stash (stash specific files)

```bash
echo "change A" >> app.py
echo "new B" > b.py

# Stash only app.py, leave b.py
git stash push app.py -m "stash just app.py changes"
git status              # b.py still dirty, app.py stashed
```

### Create a branch from a stash

```bash
git stash list
git stash branch feature/from-stash stash@{0}
# Creates a new branch at the commit where stash was created
# Applies the stash and drops it
# Useful when the stash conflicts with current branch
```

---

## Part 5 — git grep (Search the Codebase)

Faster than `grep` because it searches only tracked files.

```bash
git grep "critical_fix"             # search in working tree
git grep "critical_fix" HEAD~3      # search in a past commit
git grep -n "def "                  # show line numbers
git grep -l "stable"                # only show filenames
git grep -i "fix"                   # case insensitive
git grep --and -e "def" -e "fix"    # lines matching both terms
```

---

## Part 6 — git log Power Flags

```bash
# Find all commits that added or removed a specific string (the pickaxe)
git log -S "critical_fix" --oneline

# Find commits where the string changed (not just appeared)
git log -G "def.*fix" --oneline      # regex

# Find what commit deleted a file
git log --all --full-history -- deleted-file.py

# Find all commits between two tags
git log v1.0..v2.0 --oneline

# Show merge commits only
git log --merges --oneline

# Show non-merge commits only
git log --no-merges --oneline

# Show commits touching a directory
git log --oneline -- src/

# Visualize with custom format
git log --format="%Cred%h%Creset %s %Cgreen(%ar) %Cblue<%an>%Creset" --oneline
```

---

## Challenges

1. Create a 20-commit history where commit #13 introduces a bug (e.g., a specific string appears). Use `git bisect run` with a shell script to automatically find it. Confirm the identified commit is #13.

2. Create two branches. One has a critical fix commit buried among other commits. Cherry-pick only that fix to the other branch. Verify with `git log` that both branches have the fix but with different SHAs.

3. Create a worktree for a hotfix branch. Make a commit in the worktree. Back in the main worktree, verify you can see the commit in the worktree's branch via `git log hotfix/your-branch --oneline` without switching.

4. Use `git log -S "some_function"` to find which commit first introduced a function in your codebase.

---

## Summary

| Tool | When to use |
|------|-------------|
| `git bisect` | Bug regression — "this worked in v1, broken in v2" |
| `git cherry-pick` | Port a specific commit to another branch |
| `git worktree` | Work on two branches simultaneously |
| `git stash push -u` | Quick context switch including untracked files |
| `git grep` | Fast search across tracked files |
| `git log -S` | Find when a string appeared/disappeared |

*Next: [[L08_GITHUB_FLOW]]*
