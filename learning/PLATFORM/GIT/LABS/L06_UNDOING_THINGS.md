# Lab 06 — Undoing Things & Recovery

> **Goal**: Confidently recover from every common Git disaster using reset, revert, restore, and reflog. Know exactly what each command touches.
> **Time**: ~40 minutes
> **Prereq**: [[L05_REMOTE_WORKFLOWS]] (for the pushed-commit scenarios)

---

## The Three-Trees Mental Model (reminder)

```
HEAD (last commit)      ← git reset moves this
     ↓
Index (staging area)    ← git restore --staged targets this
     ↓
Working Dir (your files)← git restore targets this
```

Every "undo" command is really about which tree(s) to move, and how far back.

---

## Setup

```bash
mkdir git-lab-06 && cd git-lab-06
git init
git config user.name "Lab User"
git config user.email "lab@example.com"

# Build some history
echo "line 1" > file.txt && git add . && git commit -m "commit 1"
echo "line 2" >> file.txt && git add . && git commit -m "commit 2"
echo "line 3" >> file.txt && git add . && git commit -m "commit 3"
echo "line 4" >> file.txt && git add . && git commit -m "commit 4"
echo "line 5" >> file.txt && git add . && git commit -m "commit 5"

git log --oneline
# commit 5
# commit 4
# commit 3
# commit 2
# commit 1
```

---

## Part 1 — git restore (Discard Changes)

`git restore` is the safest undo — it only touches the working directory or the index. It does NOT move the branch pointer.

```bash
# Make an unsaved change
echo "accidental change" >> file.txt
cat file.txt

# Discard it — restore working dir from index
git restore file.txt
cat file.txt         # change is gone

# Stage a change, then unstage it
echo "staged change" >> file.txt
git add file.txt
git status           # shows staged

git restore --staged file.txt    # unstage — move from index back to working dir
git status           # now it's unstaged (but still in file.txt)

git restore file.txt             # discard from working dir too
```

Restore a specific file to a specific commit's state:

```bash
# Restore file.txt to how it looked 3 commits ago
git restore --source=HEAD~3 file.txt
cat file.txt         # back to 2 lines

git diff             # working dir shows the "removed" lines
git restore file.txt # discard and go back to HEAD version
```

---

## Part 2 — git reset (Move the Branch Pointer)

`reset` moves the branch pointer. The key question is: what happens to the index and working dir?

```bash
git log --oneline
# Remember: the current tip is "commit 5"
```

### --soft: undo commit, keep everything staged

```bash
git reset --soft HEAD~1
git status           # "commit 5"'s changes are staged
git log --oneline    # only shows up to commit 4
# Working dir: unchanged. Index: has the changes from commit 5.
git commit -m "commit 5 (re-done)"   # recommit
```

### --mixed (default): undo commit, unstage

```bash
git reset HEAD~1     # same as --mixed
git status           # changes from commit 5 are unstaged (in working dir)
git log --oneline    # only up to commit 4
git add file.txt && git commit -m "commit 5 (re-done again)"
```

### --hard: undo commit AND discard all changes

```bash
git reset --hard HEAD~2
git log --oneline    # now at commit 3 (lost commits 4 and 5)
cat file.txt         # file is at state of commit 3
# WARNING: The work from commits 4 and 5 is gone from working dir
```

### Comparison table

```
Command                HEAD    Index   WorkDir
git reset --soft       moved   same    same
git reset --mixed      moved   moved   same      (default)
git reset --hard       moved   moved   moved     (DESTRUCTIVE)
```

---

## Part 3 — git revert (Safe Undo for Shared Branches)

`revert` creates a NEW commit that undoes a previous commit. It never touches history — it only adds to it. Safe for shared branches.

```bash
git log --oneline
# Let's revert commit 2 specifically

git log --oneline | grep "commit 2"
# <sha> commit 2

git revert <sha>
# Git opens editor for the revert commit message
# Save and close

git log --oneline
# * <sha> Revert "commit 2"   ← new commit at top
# * <sha> commit 3
# * <sha> commit 2            ← still here, untouched
# * <sha> commit 1

cat file.txt      # "line 2" is gone but lines 3 and up are still there
```

Revert a range of commits:

```bash
# Revert the last 2 commits (creates 2 separate revert commits)
git revert HEAD~2..HEAD

# Revert without opening editor
git revert HEAD --no-edit
```

Revert a merge commit (requires `-m` to pick which parent is "mainline"):

```bash
git revert -m 1 <merge-commit-sha>
# -m 1 = keep mainline (the branch you merged into)
# -m 2 = keep the merged branch
```

---

## Part 4 — The Reflog (Your Safety Net)

The reflog records every position HEAD has ever been at. It's your undo history for Git operations themselves.

```bash
git reflog
# HEAD@{0}: reset: moving to HEAD~2
# HEAD@{1}: commit: commit 5 (re-done again)
# HEAD@{2}: reset: moving to HEAD~1
# HEAD@{3}: commit: commit 5 (re-done)
# HEAD@{4}: reset: moving to HEAD~1
# HEAD@{5}: commit: commit 5
# ...
```

**Recovering from `git reset --hard`**:

```bash
# You just ran git reset --hard HEAD~2 and panicked
# Find the SHA before the reset in reflog
git reflog
# HEAD@{0}: reset: moving to HEAD~2   ← here's the reset
# HEAD@{1}: commit: commit 5          ← this is what we want to recover

git reset --hard HEAD@{1}
# You're back. The commits are recovered.
```

**Recovering a deleted branch**:

```bash
git branch temp-important
echo "important" >> file.txt && git add . && git commit -m "important work"
git switch main
git branch -D temp-important          # accidentally deleted!

git reflog | grep temp-important
# or search for the commit message
git reflog | grep "important work"
# HEAD@{2}: commit: important work

git branch recovered-branch HEAD@{2}
git log --oneline recovered-branch    # your work is back
```

Reflog for a specific branch:

```bash
git reflog show feature/some-branch
```

---

## Part 5 — Scenario Drills

### Scenario A: Committed to main instead of a feature branch

```bash
echo "accidental main commit" >> file.txt
git add . && git commit -m "should have been on feature branch"

# Solution: create the branch, reset main back
git branch feature/oops            # create branch at current HEAD
git reset --hard HEAD~1            # move main back
git switch feature/oops            # your commit is safe here
```

### Scenario B: Staged the wrong file (e.g., .env)

```bash
echo "SECRET=abc123" > .env
git add .env

git restore --staged .env          # unstage immediately
echo ".env" >> .gitignore
git add .gitignore && git commit -m "chore: ignore .env"
```

### Scenario C: Committed credentials

```bash
echo "API_KEY=super-secret" >> config.py
git add config.py && git commit -m "feat: add config"

# Local only (not pushed): amend the commit
# Remove the secret from the file first
python -c "
content = open('config.py').read()
open('config.py', 'w').write(content.replace('API_KEY=super-secret\n', ''))
"
git add config.py
git commit --amend --no-edit

# If already pushed: you MUST rotate the credential.
# Then use git filter-repo or BFG to scrub history.
# Force-push and notify all collaborators.
```

### Scenario D: Need to undo the last 3 commits but keep the code changes

```bash
git reset --soft HEAD~3
git status                         # all changes are staged
git diff --staged                  # review everything
git commit -m "feat: combined clean commit"
```

### Scenario E: Bad merge commit — undo it

```bash
# If not pushed:
git reset --hard ORIG_HEAD
# After a merge, Git stores the pre-merge HEAD in ORIG_HEAD

# If pushed (safe):
git revert -m 1 <merge-commit-sha>
```

---

## Challenges

1. Create 5 commits. Use `git reset --soft HEAD~3` to undo 3 of them. Verify you can see all those changes staged. Then recommit them as two cleaner commits.

2. Simulate accidentally deleting a branch with 3 commits. Recover it using only `git reflog`.

3. Create a commit with a deliberate "bug" (a typo). Run `git revert` to undo it. Confirm the original commit still exists in history and the revert commit is visible.

4. Use `git reset --hard` to go back 4 commits. Immediately realize you made a mistake and use `git reflog` to get back to where you were.

---

## Command Decision Tree

```
Do I want to undo committed changes?
├── Not pushed yet → git reset (destructive ok on local)
│   ├── Keep changes staged    → --soft
│   ├── Keep in working dir    → --mixed (default)
│   └── Discard completely     → --hard
└── Already pushed → git revert (safe, adds new commit)

Do I want to discard uncommitted changes?
├── In working dir → git restore <file>
├── In staging     → git restore --staged <file>
└── Both           → git restore --staged <file> && git restore <file>

Something went wrong with Git itself (bad reset, deleted branch)?
└── git reflog → find the right HEAD@{N} → git reset --hard HEAD@{N}
```

*Next: [[L07_ADVANCED_TOOLS]]*
