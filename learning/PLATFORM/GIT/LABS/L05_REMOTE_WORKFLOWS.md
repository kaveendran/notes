# Lab 05 — Remote Workflows

> **Goal**: Simulate real remote collaboration using local bare repos (no GitHub needed). Master fetch vs pull, tracking branches, force-push safety, and upstream sync.
> **Time**: ~45 minutes
> **Prereq**: [[L04_REBASING]]

---

## Setup — Simulating a Remote Locally

We'll create a bare repo as the "remote server" and two clones as two developers.

```bash
mkdir git-lab-05 && cd git-lab-05

# Create the "remote" (bare repo — no working directory, just .git contents)
git init --bare remote.git

# Developer A clones it
git clone remote.git dev-a
cd dev-a
git config user.name "Dev A"
git config user.email "deva@example.com"

# Create initial project
echo "# Shared App" > README.md
cat > app.py << 'EOF'
def main():
    print("Hello")
EOF
git add . && git commit -m "init: project scaffold"
git push origin main
cd ..

# Developer B clones it
git clone remote.git dev-b
cd dev-b
git config user.name "Dev B"
git config user.email "devb@example.com"
cd ..
```

---

## Part 1 — Fetch vs Pull

`fetch` downloads remote changes but doesn't touch your working directory or local branches.
`pull` = `fetch` + `merge` (or rebase).

```bash
cd dev-a

# Dev A makes changes and pushes
echo "FEATURE_FLAG = True" >> app.py
git add app.py && git commit -m "feat: add feature flag"
git push origin main

cd ../dev-b

# Dev B fetches without merging
git fetch origin

# Local main is still at old commit
git log --oneline main
# → only the init commit

# But origin/main has moved
git log --oneline origin/main
# → feat: add feature flag

# See what's incoming
git diff main..origin/main
git log main..origin/main --oneline

# Now integrate
git merge origin/main         # or: git rebase origin/main
git log --oneline
```

**Rule**: Use `git fetch` + inspect before `git pull` when you want to review changes before integrating.

---

## Part 2 — Tracking Branches

A tracking branch is a local branch configured to follow a remote branch. Git uses this for `git pull` and for the ahead/behind status in `git branch -vv`.

```bash
cd dev-b

# Check tracking configuration
git branch -vv
# → * main  <sha> [origin/main] init: project scaffold

# Manually set tracking on a branch
git branch --set-upstream-to=origin/main main

# Create a new local branch that tracks a remote branch
git switch -c feature/auth --track origin/main

# Push and set upstream in one command
git push -u origin feature/auth
# From now on, plain `git push` and `git pull` work on this branch
```

---

## Part 3 — The Classic Diverged Push Problem

This is the most common remote error beginners hit.

```bash
# Both Dev A and Dev B commit to main at the same time

cd ../dev-a
echo "# Dev A was here" >> README.md
git add README.md && git commit -m "docs: Dev A update"
git push origin main      # succeeds — Dev A was first

cd ../dev-b
git fetch origin           # Dev B now knows origin/main moved
echo "# Dev B was here" >> README.md
git add README.md && git commit -m "docs: Dev B update"
git push origin main
# → REJECTED: Updates were rejected because the remote contains work you do not have
```

**Option 1 — Merge approach** (creates a merge commit):

```bash
git pull origin main       # fetch + merge
git push origin main
```

**Option 2 — Rebase approach** (keeps linear history):

```bash
git pull --rebase origin main   # fetch + rebase your commits on top
git push origin main
```

**What to avoid**: `git push --force` — this would overwrite Dev A's commits.

---

## Part 4 — Force Push Safely

Sometimes you need to force push — e.g., after `git rebase -i` on a feature branch. The safe way:

```bash
cd ../dev-a
git switch -c feature/cleanup
echo "line1" > cleanup.py && git add . && git commit -m "cleanup 1"
echo "line2" >> cleanup.py && git add . && git commit -m "cleanup 2"
git push -u origin feature/cleanup

# Now you clean up history with interactive rebase
git rebase -i HEAD~2       # squash cleanup 2 into cleanup 1

# Your local and remote have diverged (different SHAs)
# You MUST force push
git push --force-with-lease origin feature/cleanup
# --force-with-lease: fails if anyone else pushed to this branch since your last fetch
# Much safer than --force
```

**Never force-push `main` or `develop`** — shared branches are sacred.

---

## Part 5 — Simulating a Fork + PR Workflow

```bash
mkdir fork-simulation && cd fork-simulation
git init --bare upstream.git

# Maintainer sets up the project
git clone upstream.git maintainer
cd maintainer
git config user.name "Maintainer"
git config user.email "maint@example.com"
echo "# Open Source Project" > README.md
echo "def core(): pass" > core.py
git add . && git commit -m "init"
git push origin main
cd ..

# Contributor "forks" (clones and sets upstream)
git clone upstream.git contributor
cd contributor
git config user.name "Contributor"
git config user.email "contrib@example.com"
git remote rename origin fork            # rename so we know it's our fork
git remote add upstream ../upstream.git  # track the canonical upstream
git remote -v
# fork      ../upstream.git (fetch)  ← our copy
# upstream  ../upstream.git (fetch)  ← canonical (in real life, different URL)

# Contributor creates a feature branch
git switch -c feature/docs
echo "## Installation\nnpm install" >> README.md
git add README.md && git commit -m "docs: add installation guide"
git push fork feature/docs

# Maintainer "merges the PR"
cd ../maintainer
git fetch origin
# In real GitHub this would be via the PR UI, here we merge manually
git merge origin/feature/docs            # or rebase, or squash
git push origin main
cd ../contributor

# Contributor syncs their fork with upstream
git fetch upstream
git switch main
git rebase upstream/main
git push fork main --force-with-lease    # update fork's main
```

---

## Part 6 — Remote Branch Management

```bash
cd ../dev-a

# List remote branches
git branch -r

# See all branches (local + remote)
git branch -a

# Delete a remote branch
git push origin --delete feature/auth

# Prune stale remote-tracking refs (branches deleted on remote)
git fetch --prune
git remote prune origin

# See what's on the remote
git ls-remote origin
```

---

## Challenges

1. Simulate Dev A and Dev B both modifying the **same line** of `app.py` and both trying to push. Walk through the rejection → resolve with `git pull --rebase` → push.

2. Dev A creates `feature/x` and pushes it. Dev B fetches and creates a local `feature/x` tracking `origin/feature/x`. Dev A does `git rebase -i` and force-pushes (with `--force-with-lease`). What happens when Dev B tries to pull? How do you fix it?

3. Use `git log --oneline @{u}..HEAD` to see commits you have locally that haven't been pushed yet. (`@{u}` is shorthand for your tracking upstream branch.)

4. Use `git log --oneline HEAD..@{u}` to see commits on the remote that you haven't pulled yet.

---

## Remote Command Reference

```bash
git remote -v                          # list remotes
git remote add <name> <url>
git fetch origin                       # download, don't integrate
git fetch --prune                      # also delete stale remote refs
git pull                               # fetch + merge
git pull --rebase                      # fetch + rebase
git push origin <branch>
git push -u origin <branch>            # push + set tracking
git push --force-with-lease            # safe force push
git push origin --delete <branch>      # delete remote branch
git branch -vv                         # show tracking + ahead/behind
git log @{u}..HEAD --oneline           # commits not yet pushed
git log HEAD..@{u} --oneline           # commits not yet pulled
```

---

## Summary

| Situation | Command |
|-----------|---------|
| Download remote without merging | `git fetch origin` |
| Inspect what's coming before pulling | `git diff HEAD..origin/main` |
| Integrate cleanly (linear) | `git pull --rebase` |
| Safe force push after rebase | `git push --force-with-lease` |
| See ahead/behind status | `git branch -vv` |
| Clean up deleted remote branches | `git fetch --prune` |

*Next: [[L06_UNDOING_THINGS]]*
