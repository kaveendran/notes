# Lab 03 — Branching & Merging

> **Goal**: Understand fast-forward vs 3-way merge, intentionally create and resolve merge conflicts, and practice the full branch lifecycle.
> **Time**: ~40 minutes
> **Prereq**: [[L02_STAGING_AND_HISTORY]]

---

## Setup

```bash
mkdir git-lab-03 && cd git-lab-03
git init
git config user.name "Lab User"
git config user.email "lab@example.com"

# Base commit
cat > config.py << 'EOF'
DATABASE_URL = "sqlite:///dev.db"
DEBUG = True
SECRET_KEY = "dev-secret"
EOF
git add config.py
git commit -m "init: base config"
```

---

## Part 1 — Fast-Forward Merge

A fast-forward merge happens when the base branch has no new commits since you branched. Git just moves the pointer — no merge commit created.

```bash
git switch -c feature/add-logging

# Add two commits on the feature branch
echo "LOG_LEVEL = 'INFO'" >> config.py
git add config.py
git commit -m "feat: add LOG_LEVEL config"

echo "LOG_FILE = '/var/log/app.log'" >> config.py
git add config.py
git commit -m "feat: add LOG_FILE config"

git log --oneline --graph
# * <sha> feat: add LOG_FILE config
# * <sha> feat: add LOG_LEVEL config
# * <sha> init: base config
```

Now merge back to main. Since main hasn't moved, it's a fast-forward:

```bash
git switch main
git merge feature/add-logging

git log --oneline --graph
# → No merge commit. main just moved forward.
```

Force a merge commit even when fast-forward is possible:

```bash
git switch -c feature/add-version
echo "VERSION = '1.0.0'" >> config.py
git add config.py
git commit -m "feat: add VERSION"

git switch main
git merge --no-ff feature/add-version -m "merge: add version config"
git log --oneline --graph
# → Now you see the merge commit with two parents
```

**Rule of thumb**: Use `--no-ff` when you want the merge to be visible in history (e.g., for feature tracking). Use fast-forward (default) for tiny branches you don't care about tracing.

---

## Part 2 — 3-Way Merge (Diverged Branches)

A 3-way merge happens when both branches have new commits since they diverged. Git uses the common ancestor as the third point.

```bash
# Start fresh on a new branch from current main
git switch -c feature/auth

echo "AUTH_BACKEND = 'oauth'" >> config.py
git add config.py
git commit -m "feat: add AUTH_BACKEND"

# Meanwhile, someone commits to main
git switch main
echo "ALLOWED_HOSTS = ['localhost']" >> config.py
git add config.py
git commit -m "feat: add ALLOWED_HOSTS"

git log --oneline --graph --all
# * <sha> feat: add ALLOWED_HOSTS        (main)
# | * <sha> feat: add AUTH_BACKEND       (feature/auth)
# |/
# * <sha> merge: add version config
# ...
```

Now merge — this requires a 3-way merge:

```bash
git merge feature/auth
# Git opens your editor for a merge commit message
# (or auto-creates one)

git log --oneline --graph
# You'll see the diamond shape:
# *   <sha> Merge branch 'feature/auth'
# |\
# | * feat: add AUTH_BACKEND
# * | feat: add ALLOWED_HOSTS
# |/
# * merge: add version config
```

---

## Part 3 — Intentional Merge Conflict

The most important skill: resolving conflicts confidently.

```bash
# Branch A changes the same line as Branch B
git switch -c feature/db-prod
# Change database URL
sed -i 's/sqlite:\/\/\/dev.db/postgresql:\/\/prod:5432\/appdb/' config.py 2>/dev/null || \
  python -c "
content = open('config.py').read()
content = content.replace('sqlite:///dev.db', 'postgresql://prod:5432/appdb')
open('config.py', 'w').write(content)
"
git add config.py
git commit -m "feat: use production postgres URL"

# Another branch changes the SAME line differently
git switch main
python -c "
content = open('config.py').read()
content = content.replace('sqlite:///dev.db', 'mysql://staging:3306/appdb')
open('config.py', 'w').write(content)
"
git add config.py
git commit -m "feat: use staging MySQL URL"

# Now try to merge — CONFLICT
git merge feature/db-prod
```

You'll see:

```
CONFLICT (content): Merge conflict in config.py
Automatic merge failed; fix conflicts then commit the result.
```

Open `config.py` — it looks like:

```python
<<<<<<< HEAD
DATABASE_URL = "mysql://staging:3306/appdb"
=======
DATABASE_URL = "postgresql://prod:5432/appdb"
>>>>>>> feature/db-prod
```

The anatomy:
- `<<<<<<< HEAD` — your current branch's version
- `=======` — the divider
- `>>>>>>> feature/db-prod` — the incoming branch's version

Resolve it by editing to keep the right version:

```bash
python -c "
content = open('config.py').read()
# Remove conflict markers and pick the right value
import re
content = re.sub(r'<<<<<<< HEAD\n.*?\n=======\n(.*?)\n>>>>>>> feature/db-prod\n', r'\1\n', content, flags=re.DOTALL)
open('config.py', 'w').write(content)
"
cat config.py    # verify it looks right

git add config.py
git status       # "All conflicts fixed but you are still merging"
git commit       # complete the merge
```

**Alternative — just take one side entirely:**

```bash
# If you want current branch version entirely:
git checkout --ours config.py && git add config.py

# If you want the incoming branch entirely:
git checkout --theirs config.py && git add config.py
```

---

## Part 4 — Squash Merge

Squash all commits from a feature branch into one commit on main. Keeps main history clean.

```bash
git switch -c feature/messy-work

echo "# draft 1" >> notes.txt && git add notes.txt && git commit -m "wip"
echo "# draft 2" >> notes.txt && git add notes.txt && git commit -m "wip2"
echo "# draft 3" >> notes.txt && git add notes.txt && git commit -m "wip3"

git log --oneline    # three messy commits

git switch main
git merge --squash feature/messy-work
git status           # all changes are staged but NOT committed
git commit -m "feat: add notes file (3 drafts squashed)"

git log --oneline    # one clean commit
```

**Note**: After a squash merge, the feature branch is NOT marked as merged. `git branch -d feature/messy-work` will warn you — use `-D` to force delete.

---

## Part 5 — Branch Lifecycle Management

```bash
# List all branches with tracking info
git branch -vv

# List merged branches (safe to delete)
git branch --merged main

# List unmerged branches
git branch --no-merged main

# Delete a merged branch
git branch -d feature/add-logging

# Find the merge base (common ancestor) of two branches
git merge-base main feature/auth

# See what commits are on feature but not main
git log main..feature/auth --oneline

# See what commits are on main but not feature
git log feature/auth..main --oneline
```

---

## Challenges

1. Create two branches that both add a new function to the same Python file but in different places. Merge them — Git should auto-resolve without conflict (changes are in different hunks). Verify the result.

2. Create a merge conflict in the same line. Resolve it by editing the conflict markers manually to produce a third value (a combination of both). Commit the resolution.

3. Create a branch with 5 small "wip" commits. Squash-merge it into main as a single clean commit. Then delete the branch. Use `git log --oneline` to confirm main has only one new commit.

4. Use `git log feature/auth..main --oneline` and `git log main..feature/auth --oneline` to understand what "ahead/behind" means in `git branch -vv`.

---

## Summary

| Scenario | Strategy |
|----------|----------|
| Branch hasn't diverged from main | Fast-forward (default) |
| Both branches have new commits | 3-way merge commit |
| Want linear history, no merge commits | `--no-ff` intentionally off, use rebase |
| Many WIP commits → clean single commit | `--squash` merge |
| Merge conflict | Edit markers → `git add` → `git commit` |
| Take entirely one side | `--ours` or `--theirs` |

*Next: [[L04_REBASING]]*
