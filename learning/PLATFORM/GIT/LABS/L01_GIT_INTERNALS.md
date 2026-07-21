# Lab 01 — Git Object Model & Internals

> **Goal**: See exactly what Git stores under `.git/objects/`. Understand that commits are content-addressed snapshots, not diffs.
> **Time**: ~30 minutes
> **Prereq**: `git` installed

---

## Setup

```bash
mkdir git-lab-01 && cd git-lab-01
git init
```

---

## Part 1 — Your First Blob

A **blob** is Git's name for raw file content. Git hashes the content before even creating a commit.

```bash
# Hash content without writing anything to the repo
echo "hello git" | git hash-object --stdin
# → e69de... (some SHA)

# Now actually store it as an object
echo "hello git" | git hash-object --stdin -w
```

Go find it on disk:

```bash
ls .git/objects/
# You'll see a directory named with the first 2 chars of the SHA
# and a file named with the remaining 38 chars
```

Inspect it:

```bash
git cat-file -t <sha>     # → blob
git cat-file -p <sha>     # → hello git
```

**Key insight**: The SHA is deterministic. Run the same `echo "hello git" | git hash-object --stdin` on any machine, anywhere — you get the same SHA. Git is a content-addressed store.

---

## Part 2 — Building a Commit by Hand

Most people never do this, but it shows exactly what `git commit` does internally.

### Step 1: Write a file and stage it

```bash
echo "# My Project" > README.md
echo "print('hello')" > main.py
git add README.md main.py
```

### Step 2: Look at what's now in the index

```bash
git ls-files --stage
# → 100644 <blob-sha> 0    README.md
# → 100644 <blob-sha> 0    main.py
```

You can see the blob SHAs directly. Those blobs already exist in `.git/objects/`.

### Step 3: Write a tree object

```bash
git write-tree
# → <tree-sha>

git cat-file -p <tree-sha>
# → 100644 blob <sha>    README.md
# → 100644 blob <sha>    main.py
```

### Step 4: Write a commit object manually

```bash
git commit-tree <tree-sha> -m "my first commit"
# → <commit-sha>

git cat-file -p <commit-sha>
# → tree <tree-sha>
# → author ...
# → committer ...
# →
# → my first commit
```

### Step 5: Point HEAD at it

```bash
git update-ref refs/heads/main <commit-sha>
git log --oneline
```

You just created a full commit without using `git commit`. This is exactly what Git does internally.

---

## Part 3 — Make a Real Commit and Explore

Now use the normal workflow and compare:

```bash
echo "version 2" >> README.md
git add README.md
git commit -m "update README"

git log --oneline
```

Explore the second commit:

```bash
git cat-file -p HEAD
# Note the "parent" field — it points to the first commit SHA

git cat-file -p HEAD^{tree}
# The tree for the second commit

# Compare the two trees
git diff HEAD~1 HEAD
```

**Key insight**: The second commit stores a **complete new tree snapshot**, not a diff. The unchanged `main.py` blob SHA is identical in both trees — Git deduplicates via content addressing.

---

## Part 4 — Anatomy of `.git/`

```bash
# What branch are we on?
cat .git/HEAD
# → ref: refs/heads/main

# What commit does main point to?
cat .git/refs/heads/main
# → the SHA of your latest commit

# All objects on disk
find .git/objects -type f | head -20
```

Create a new branch and watch what happens to `.git/`:

```bash
git branch experiment
cat .git/refs/heads/experiment
# Same SHA as main — a branch is just a file with a SHA
```

---

## Part 5 — Tags vs Branches

```bash
# Lightweight tag — just a file like a branch
git tag v0.1
cat .git/refs/tags/v0.1
# → same SHA as HEAD

# Annotated tag — a real object
git tag -a v0.2 -m "version 0.2"
cat .git/refs/tags/v0.2
# → a different SHA! It points to the tag object, not the commit

git cat-file -t $(cat .git/refs/tags/v0.2)
# → tag

git cat-file -p $(cat .git/refs/tags/v0.2)
# → object <commit-sha>
# → type commit
# → tag v0.2
# → tagger ...
# → version 0.2
```

---

## Challenges

1. Create a file, stage it, delete the file from disk (`rm file.py`). Then use `git cat-file -p <blob-sha>` to recover the content from the object store. This is what Git uses when you `git checkout -- file.py`.

2. Run `git gc` and look at `.git/objects/pack/`. The loose objects get compressed into a single packfile. Verify you can still `git cat-file -p <sha>` after packing.

3. Create two files with identical content. Stage both. How many blob objects are created? Prove it.

---

## Summary

| Concept | Reality |
|---------|---------|
| A branch | A 40-char file in `.git/refs/heads/` |
| A commit | An object with: tree + parent + message |
| A file in Git | A blob object, SHA of its raw content |
| HEAD | A pointer (usually to a branch ref) |
| History | A linked list of commit objects |

*Next: [[L02_STAGING_AND_HISTORY]]*
