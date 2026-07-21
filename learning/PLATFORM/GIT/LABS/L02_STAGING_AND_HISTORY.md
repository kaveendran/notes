# Lab 02 — Staging, Commits & History

> **Goal**: Master the index (staging area), partial staging, and reading history like a detective.
> **Time**: ~35 minutes
> **Prereq**: [[L01_GIT_INTERNALS]] or basic `git init/add/commit` familiarity

---

## Setup

```bash
mkdir git-lab-02 && cd git-lab-02
git init
git config user.name "Lab User"
git config user.email "lab@example.com"
```

---

## Part 1 — The Staging Area Is Real

Create a file, stage part of it, and prove the index is a separate state from both HEAD and the working directory.

```bash
cat > app.py << 'EOF'
def greet(name):
    return f"Hello, {name}"

def farewell(name):
    return f"Goodbye, {name}"
EOF

git add app.py
git commit -m "add app.py"
```

Now make two separate changes in the same file:

```bash
cat > app.py << 'EOF'
def greet(name):
    return f"Hi there, {name}!"   # changed

def farewell(name):
    return f"Goodbye, {name}"

def shout(name):                  # new function
    return f"HEY {name.upper()}"
EOF
```

Stage only the `greet` change using interactive patch staging:

```bash
git add -p app.py
```

Git splits the file into hunks and asks you what to do with each:
- `y` — stage this hunk
- `n` — skip this hunk
- `s` — split into smaller hunks
- `e` — manually edit the hunk
- `q` — quit

Stage the `greet` change, skip the `shout` addition.

Now observe all three trees are different:

```bash
git diff --staged      # index vs HEAD    → shows greet change only
git diff               # working vs index → shows shout addition only
git diff HEAD          # working vs HEAD  → shows both changes
```

Commit only what's staged:

```bash
git commit -m "refine greeting message"
git diff               # shout is still unstaged
```

---

## Part 2 — Building a Meaningful History

Create a small project with intentional, well-scoped commits:

```bash
# Commit 1: project scaffold
mkdir src tests
touch src/__init__.py tests/__init__.py
echo "# My App" > README.md
git add .
git commit -m "init: project scaffold"

# Commit 2: core feature
cat > src/calculator.py << 'EOF'
def add(a, b): return a + b
def subtract(a, b): return a - b
def multiply(a, b): return a * b
EOF
git add src/calculator.py
git commit -m "feat: add calculator module"

# Commit 3: tests
cat > tests/test_calculator.py << 'EOF'
from src.calculator import add, subtract, multiply

def test_add():    assert add(2, 3) == 5
def test_sub():    assert subtract(5, 3) == 2
def test_mul():    assert multiply(3, 4) == 12
EOF
git add tests/test_calculator.py
git commit -m "test: calculator unit tests"

# Commit 4: bug fix
# Oops, multiply had an edge case
cat >> src/calculator.py << 'EOF'

def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
EOF
git add src/calculator.py
git commit -m "feat: add divide with zero-guard"

# Commit 5: README update
cat > README.md << 'EOF'
# My App

A simple calculator library.

## Functions
- add, subtract, multiply, divide
EOF
git add README.md
git commit -m "docs: update README with function list"
```

---

## Part 3 — Reading History

```bash
# One-line overview
git log --oneline

# With graph (useful once branches exist)
git log --oneline --graph --all

# Full details
git log

# Stats: which files changed in each commit
git log --stat

# Actual diffs inline
git log -p

# Filter by author
git log --author="Lab User"

# Filter by date
git log --since="1 hour ago"

# Filter by message
git log --grep="feat"

# Show only commits that touched a specific file
git log --oneline -- src/calculator.py

# Show what changed in a specific commit
git show HEAD~2

# Show only file names that changed
git show --stat HEAD~1
```

---

## Part 4 — git blame

```bash
git blame src/calculator.py
```

Each line shows: `<sha> (<author> <date>) <code>`

```bash
# Blame only lines 1-3
git blame -L 1,3 src/calculator.py

# Blame ignoring whitespace
git blame -w src/calculator.py

# Show the full SHA (not abbreviated)
git blame --line-porcelain src/calculator.py | head -20
```

**Use case**: You found a bug in line 7. `git blame` tells you which commit introduced it. Then `git show <sha>` tells you the full context of that change.

---

## Part 5 — git diff Mastery

```bash
# Working dir vs index
git diff

# Index vs HEAD (what's staged for commit)
git diff --staged
git diff --cached      # same thing, older syntax

# Working dir vs HEAD (all changes)
git diff HEAD

# Between two commits
git diff HEAD~3 HEAD

# Between two commits, only file names
git diff --name-only HEAD~3 HEAD

# Between two commits, with stats
git diff --stat HEAD~3 HEAD

# A specific file between two commits
git diff HEAD~2 HEAD -- src/calculator.py

# Ignore whitespace
git diff -w

# Word-level diff (great for prose / docs)
git diff --word-diff
```

---

## Part 6 — Stash for Context Switching

Scenario: You're mid-way through a change and need to switch branches urgently.

```bash
# Make some in-progress changes
echo "# work in progress" >> src/calculator.py

# Can't commit — it's not done. Stash it.
git stash push -m "wip: adding power function"

git status              # clean working tree

# Do your urgent work...
git log --oneline       # still on same branch, clean state

# Come back
git stash list
git stash pop           # restore + drop stash

git diff                # your changes are back
```

Multiple stashes:

```bash
git stash push -m "wip: feature A"
git stash push -m "wip: feature B"
git stash list
# stash@{0}: On main: wip: feature B
# stash@{1}: On main: wip: feature A

git stash apply stash@{1}    # apply without dropping
git stash drop stash@{1}
```

---

## Challenges

1. Use `git add -p` to stage exactly the `divide` function from a file that also has other changes. Commit just that.

2. Use `git log` to find which commit first introduced the word "divide" into the codebase. (Hint: `git log -S "divide"` — the pickaxe flag.)

3. Run `git log --format="%h %an %ar %s"` — what does each `%` token mean? Try `%H`, `%ae`, `%ad`, `%b`.

4. Use `git diff HEAD~4..HEAD -- README.md` to see exactly what changed in README over the last 4 commits.

---

## Summary

| Command | What it compares |
|---------|-----------------|
| `git diff` | Working dir ↔ Index |
| `git diff --staged` | Index ↔ HEAD |
| `git diff HEAD` | Working dir ↔ HEAD |
| `git diff A B` | Commit A ↔ Commit B |
| `git log -S "term"` | Find when a string appeared/disappeared |
| `git blame` | Who wrote each line |
| `git stash` | Temporarily shelve dirty state |

*Next: [[L03_BRANCHING_AND_MERGING]]*
