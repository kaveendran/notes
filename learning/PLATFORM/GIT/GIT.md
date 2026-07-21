# Git & Git Workflows — Complete Reference

> **Goal**: Deep understanding of Git internals, everyday commands, branching strategies, and team workflows — from first principles to production.

---

## Table of Contents

1. [[#What Git Actually Is]]
2. [[#The Object Model]]
3. [[#The Three Trees]]
4. [[#Core Commands]]
5. [[#Branching & Merging]]
6. [[#Rebasing]]
7. [[#Remote Workflows]]
8. [[#Undoing Things]]
9. [[#Advanced Tools]]
10. [[#Git Workflows (Team Strategies)]]
11. [[#Configuration & Aliases]]
12. [[#Internals Cheatsheet]]

---

## What Git Actually Is

Git is a **content-addressable filesystem** with a VCS interface layered on top.

- Every object is identified by a **SHA-1 hash** of its contents
- Nothing is ever truly "stored by filename" at the object level — names are metadata
- The repository is a **directed acyclic graph (DAG)** of commits
- Branches are nothing more than **named pointers** to commit SHAs

```
[Working Directory] → (git add) → [Index/Staging] → (git commit) → [Repository]
```

The three areas above are called the **Three Trees** — understanding them eliminates 80% of Git confusion.

---

## The Object Model

Git has exactly **four object types**, all stored in `.git/objects/`:

| Type | What It Stores |
|------|----------------|
| **blob** | Raw file content (no name, no path) |
| **tree** | Directory listing: filenames + blob/tree SHAs |
| **commit** | Tree SHA + parent SHA(s) + author + message |
| **tag** | Annotated tag — pointer to a commit with metadata |

```
commit A
├── tree (root directory snapshot)
│   ├── blob  → src/main.py  (content hash)
│   ├── blob  → README.md
│   └── tree  → src/utils/
│       └── blob → helpers.py
└── parent → commit B (previous commit)
```

Every commit is a **complete snapshot**, not a diff. Git computes diffs on the fly when you ask for them.

### Inspecting Objects

```bash
git cat-file -t <sha>          # type of object
git cat-file -p <sha>          # print contents
git ls-tree HEAD               # show tree for HEAD
git log --oneline --graph      # visualize commit DAG
```

---

## The Three Trees

| Tree | What It Represents |
|------|-------------------|
| **HEAD** | Last commit on current branch (the "committed" state) |
| **Index (Staging Area)** | What your next commit will look like |
| **Working Directory** | Your actual files on disk |

```
HEAD      ←  git reset HEAD~1      (move branch pointer back)
  ↓
Index     ←  git add               (stage changes)
  ↓
Working   ←  git checkout -- file  (discard working dir changes)
```

Understanding this diagram makes `reset`, `checkout`, and `restore` completely predictable.

---

## Core Commands

### Setup

```bash
git init                            # create new repo
git clone <url>                     # clone remote repo
git clone --depth 1 <url>          # shallow clone (no history)
git config --global user.name "Name"
git config --global user.email "email"
```

### Status & Diff

```bash
git status                          # show working tree state
git diff                            # working dir vs index
git diff --staged                   # index vs HEAD (what you're about to commit)
git diff HEAD                       # working dir vs HEAD
git diff main..feature              # compare two branches
git log --oneline --graph --all    # visualise entire DAG
git log -p                          # log with patch (diffs)
git log --stat                      # log with file change stats
git log --author="name"
git log --since="2 weeks ago"
git log --grep="keyword"
git log -- path/to/file            # history of a specific file
git blame file.py                   # who changed each line
git show <sha>                      # show a specific commit
```

### Staging & Committing

```bash
git add file.py                     # stage a file
git add .                           # stage everything
git add -p                          # interactive patch staging (hunk by hunk)
git add -i                          # interactive staging menu
git commit -m "message"
git commit --amend                  # rewrite last commit (message or content)
git commit --amend --no-edit       # amend without changing message
git commit -am "msg"                # stage tracked files + commit in one step
```

### Stash

```bash
git stash                           # stash dirty working dir
git stash push -m "label"          # stash with a name
git stash list
git stash pop                       # apply top stash and drop it
git stash apply stash@{2}          # apply without dropping
git stash drop stash@{0}
git stash branch <branch>          # create branch from stash
```

---

## Branching & Merging

### Branch Basics

```bash
git branch                          # list local branches
git branch -a                       # list all (local + remote)
git branch feature/login            # create branch (stays on current)
git switch feature/login            # switch to branch
git switch -c feature/login         # create AND switch
git branch -d feature/login         # delete merged branch
git branch -D feature/login         # force delete
git branch -m old-name new-name    # rename branch
```

### Merge

A merge creates a **merge commit** that has two parents, preserving the full history of both branches.

```bash
git merge feature/login             # merge into current branch
git merge --no-ff feature/login    # always create merge commit (no fast-forward)
git merge --squash feature/login   # squash all commits into one, then commit manually
git merge --abort                   # abort an in-progress merge
```

**Fast-forward merge**: when the current branch has no new commits since the branch point — Git just moves the pointer forward. No merge commit created.

**3-way merge**: when both branches have diverged — Git finds the common ancestor and creates a merge commit.

```
Before:             After (--no-ff):       After (fast-forward):
  A---B (main)        A---B---M (main)         A---B---C---D (main)
       \                   \ /
        C---D (feat)        C---D
```

### Conflict Resolution

```bash
# When a conflict occurs:
git status                          # see conflicted files
# Edit files — resolve <<<< ==== >>>> markers
git add resolved-file.py
git commit                          # complete the merge

git mergetool                       # open visual merge tool
git checkout --ours file.py        # keep current branch version
git checkout --theirs file.py      # keep incoming version
```

---

## Rebasing

Rebase **replays** your commits on top of another base, rewriting history. This creates a linear history.

```bash
git rebase main                     # rebase current branch onto main
git rebase -i HEAD~3               # interactive rebase (last 3 commits)
git rebase --onto main serverfix bugfix  # rebase bugfix onto main, excluding serverfix
git rebase --abort
git rebase --continue              # after resolving conflicts
git rebase --skip                  # skip the conflicting commit
```

### Interactive Rebase Commands

When running `git rebase -i HEAD~5`, each commit gets an action:

| Command | Effect |
|---------|--------|
| `pick` | Keep commit as-is |
| `reword` | Keep but edit message |
| `edit` | Pause and amend commit |
| `squash` | Merge into previous commit (keep both messages) |
| `fixup` | Merge into previous commit (discard this message) |
| `drop` | Delete the commit entirely |
| `exec` | Run a shell command after the commit |

### Merge vs Rebase

| | Merge | Rebase |
|---|-------|--------|
| History | Preserves exact history, creates merge commits | Linear, clean history, rewrites SHAs |
| Safety | Always safe, non-destructive | **Never rebase shared/public branches** |
| Traceability | Clear when/where branches merged | Harder to trace original branch context |
| PR review | Feature branch history visible | Clean linear diff |
| Use when | Shared branches, release merges | Local cleanup, feature branches before PR |

**Golden Rule**: Never rebase commits that have been pushed to a shared remote.

---

## Remote Workflows

```bash
git remote -v                       # list remotes
git remote add origin <url>
git remote rename origin upstream
git remote remove origin

git fetch origin                    # download remote changes, don't merge
git fetch --all                     # fetch all remotes
git pull                            # fetch + merge (or rebase if configured)
git pull --rebase                   # fetch + rebase instead of merge
git push origin feature/login
git push -u origin feature/login   # set upstream tracking
git push --force-with-lease        # safer force push (fails if remote has new commits)
git push --tags                     # push all tags

git branch -u origin/main main     # set tracking branch
git branch -vv                      # show tracking info for all branches
```

### Syncing a Fork

```bash
git remote add upstream <original-repo-url>
git fetch upstream
git merge upstream/main            # or: git rebase upstream/main
git push origin main
```

---

## Undoing Things

This is where the Three Trees model pays off.

### git restore (modern, preferred)

```bash
git restore file.py                 # discard working dir changes (vs index)
git restore --staged file.py       # unstage (move from index → working keeps changes)
git restore --source=HEAD~2 file.py  # restore file to state 2 commits ago
```

### git reset (moves branch pointer)

```bash
git reset --soft HEAD~1            # undo commit, keep staged
git reset --mixed HEAD~1           # undo commit, unstage (default)
git reset --hard HEAD~1            # undo commit, discard all changes (DESTRUCTIVE)
git reset HEAD file.py             # unstage a file (same as restore --staged)
```

```
                     HEAD   Index  WorkDir
--soft HEAD~1        moved  same   same     # commit undone, changes staged
--mixed HEAD~1       moved  moved  same     # commit undone, changes unstaged
--hard HEAD~1        moved  moved  moved    # everything gone
```

### git revert (safe, creates new commit)

```bash
git revert <sha>                    # create new commit that undoes a commit
git revert HEAD~3..HEAD            # revert a range
git revert -m 1 <merge-commit>    # revert a merge commit
```

**Rule**: Use `revert` on shared branches. Use `reset` on local-only commits.

### reflog — Your Safety Net

```bash
git reflog                          # every HEAD move ever made
git reflog show feature/login
git reset --hard HEAD@{3}          # go back to any previous state
```

The reflog keeps entries for **90 days** by default. Nothing is truly lost until then.

---

## Advanced Tools

### Cherry-Pick

Apply a specific commit from another branch without merging the whole branch.

```bash
git cherry-pick <sha>
git cherry-pick A..B               # pick a range (B inclusive, A exclusive)
git cherry-pick --no-commit <sha>  # apply changes without committing
git cherry-pick --abort
```

### Bisect — Binary Search for Bugs

```bash
git bisect start
git bisect bad                      # current commit is broken
git bisect good v1.2.0             # last known good commit
# Git checks out the midpoint — you test and mark:
git bisect good / git bisect bad
# Repeat until Git identifies the culprit commit
git bisect reset                    # return to HEAD when done
git bisect run pytest tests/       # automate: exit 0 = good, exit 1 = bad
```

### Worktrees

Check out multiple branches simultaneously in separate directories.

```bash
git worktree add ../hotfix-branch hotfix/v2.1
git worktree list
git worktree remove ../hotfix-branch
```

### Submodules

```bash
git submodule add <url> path/to/dir
git submodule update --init --recursive
git submodule foreach git pull origin main
```

### Tags

```bash
git tag v1.0.0                      # lightweight tag
git tag -a v1.0.0 -m "Release"    # annotated tag (stored as object)
git tag -a v1.0.0 <sha>            # tag a past commit
git push origin v1.0.0
git push origin --tags
git tag -d v1.0.0                  # delete local tag
git push origin --delete v1.0.0   # delete remote tag
```

---

## Git Workflows (Team Strategies)

### 1. GitHub Flow (Simple, CI/CD-native)

**Best for**: Web apps, SaaS, continuous deployment

```
main (always deployable)
  └── feature/add-login
  └── bugfix/fix-auth
  └── hotfix/patch-crash
```

**Process**:
1. Branch off `main` for every change
2. Open a PR as soon as you push
3. CI runs on every push to the branch
4. PR reviewed → approved → merged to `main`
5. Deploy `main` immediately after merge

**Rules**:
- `main` is always in a deployable state
- Small, short-lived branches (days, not weeks)
- PR is the only gate before merge

---

### 2. Git Flow (Release-cycle teams)

**Best for**: Versioned software, mobile apps, libraries with scheduled releases

```
main        ← production releases only (tagged v1.x)
develop     ← integration branch
  ├── feature/x  → merges back into develop
  ├── feature/y  → merges back into develop
release/1.1 ← branched from develop when ready, merges to main + develop
hotfix/1.0.1 ← branched from main, merges to main + develop
```

**Branch Types**:

| Branch | Branched From | Merges Into | Purpose |
|--------|--------------|-------------|---------|
| `main` | — | — | Production code only |
| `develop` | `main` | — | Integration of features |
| `feature/*` | `develop` | `develop` | New features |
| `release/*` | `develop` | `main` + `develop` | Release prep, bugfixes |
| `hotfix/*` | `main` | `main` + `develop` | Emergency production fix |

**Process**:
1. Feature branches branch from `develop`, merge back via PR
2. When ready to release: `git flow release start 1.1`
3. Only release-stabilization commits go on `release/*`
4. Merge release into `main` (tag it) and back into `develop`

---

### 3. Trunk-Based Development (TBD)

**Best for**: Large eng teams, Google/Meta-scale continuous integration

```
main (trunk)        ← everyone merges here daily
  └── short-lived feature branch (1-2 days max)
```

**Process**:
1. Every developer commits to `main` (or a branch that lives ≤ 2 days)
2. Feature flags gate incomplete features in production
3. CI must be green before any merge
4. Release branches cut from `main` for stabilization

**Key difference from GitHub Flow**: Even shorter branches, feature flags are a first-class pattern, harder enforcement of "always green trunk".

---

### 4. Forking Workflow (Open Source)

**Best for**: Open-source projects, external contributors

```
upstream/main (canonical repo)
  ↑ PR
fork/main (your fork)
  └── feature/my-change
```

**Process**:
1. Fork the repo to your account
2. Clone your fork locally
3. Add upstream as a remote
4. Branch, commit, push to your fork
5. Open PR from fork branch → upstream main
6. Sync fork regularly: `git fetch upstream && git rebase upstream/main`

---

### Workflow Comparison

| | GitHub Flow | Git Flow | TBD | Forking |
|---|---|---|---|---|
| Release cadence | Continuous | Scheduled | Continuous | Any |
| Branch complexity | Low | High | Very low | Medium |
| Feature flags needed | Optional | No | Yes | No |
| Team size | Any | Medium | Large | Open-source |
| History cleanliness | Good | Complex | Linear | Good |
| Hotfix process | Branch from main | Dedicated hotfix/* | Branch from main | PR to upstream |

---

## Configuration & Aliases

### Global Config

```bash
git config --global core.editor "code --wait"
git config --global pull.rebase true           # pull always rebases
git config --global merge.ff only              # no fast-forward merges
git config --global push.default current       # push current branch
git config --global init.defaultBranch main
git config --global core.autocrlf input        # Linux/Mac
git config --global core.autocrlf true         # Windows
```

### Useful Aliases

```ini
# ~/.gitconfig
[alias]
  st   = status -sb
  co   = checkout
  sw   = switch
  br   = branch -vv
  lg   = log --oneline --graph --all --decorate
  last = log -1 HEAD --stat
  undo = reset HEAD~1 --mixed
  wip  = !git add -A && git commit -m "WIP"
  unstage = restore --staged
  aliases = config --get-regexp alias
```

### .gitignore Patterns

```gitignore
# Directories
node_modules/
.venv/
__pycache__/
dist/
build/

# Files
*.pyc
*.log
.env
.env.local
*.DS_Store

# Negation (un-ignore)
!src/.env.example

# Wildcard
*.secret.*

# Root-anchored (only at repo root)
/config.json
```

---

## Internals Cheatsheet

```
.git/
├── HEAD              ← current branch ref (e.g., ref: refs/heads/main)
├── config            ← repo-level git config
├── index             ← staging area (binary format)
├── objects/          ← all blobs, trees, commits, tags (SHA-addressed)
│   ├── pack/         ← packed objects (efficient storage)
│   └── info/
├── refs/
│   ├── heads/        ← local branches (each file = SHA of tip commit)
│   ├── remotes/      ← remote tracking branches
│   └── tags/         ← lightweight tags
├── logs/
│   └── HEAD          ← reflog
├── COMMIT_EDITMSG    ← last commit message
├── MERGE_HEAD        ← present during a merge (SHA of incoming)
└── FETCH_HEAD        ← last fetched SHA
```

### How a Branch Is Just a File

```bash
cat .git/refs/heads/main
# → a2f4e9c8b1d3...  (just a 40-char SHA)

cat .git/HEAD
# → ref: refs/heads/main  (pointer to pointer)
```

### The Commit Graph Is Immutable

- Every `git commit` creates a new SHA
- `git commit --amend` creates a **new** commit with a new SHA; the old one still exists until GC
- `git rebase` similarly creates **new** copies of commits — old ones persist in reflog
- `git gc` (garbage collection) cleans up unreachable objects after the reflog expiry window

---

## Common Pitfall Reference

| Situation | Command |
|-----------|---------|
| Accidentally committed to main | `git branch feature/x && git reset --hard origin/main` |
| Want to undo last commit but keep changes | `git reset --soft HEAD~1` |
| Pushed a bad commit | `git revert <sha> && git push` |
| Merge conflict, want their version | `git checkout --theirs file && git add file` |
| Need to move uncommitted work to another branch | `git stash && git switch other-branch && git stash pop` |
| Find which commit introduced a bug | `git bisect start/bad/good` |
| Deleted a branch by accident | `git reflog` → find SHA → `git branch recovered-branch <sha>` |
| Remote and local have diverged | `git pull --rebase origin main` |
| See what changed in last release | `git log v1.0.0..v1.1.0 --oneline` |
| Check if file was ever deleted | `git log --all --full-history -- path/to/file` |

---

*See also: [[DOCKER/07_DOCKERFILE_DEEP_DIVE]] for CI/CD integration · [[CONTAINER_ORCHESTRATION/KUBERNETES/15_CICD]] for Kubernetes deployment workflows*
