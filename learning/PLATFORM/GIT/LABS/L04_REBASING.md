# Lab 04 — Rebasing & Interactive Rebase

> **Goal**: Understand rebase as "replay commits on a new base", use interactive rebase to sculpt history, and know when to use rebase vs merge.
> **Time**: ~45 minutes
> **Prereq**: [[L03_BRANCHING_AND_MERGING]]

---

## Setup

```bash
mkdir git-lab-04 && cd git-lab-04
git init
git config user.name "Lab User"
git config user.email "lab@example.com"

# Build a base history
cat > main.py << 'EOF'
def run():
    print("App starting")

if __name__ == "__main__":
    run()
EOF
git add main.py && git commit -m "init: main entry point"

echo "VERSION = '1.0'" > version.py
git add version.py && git commit -m "feat: add version module"

echo "# My App" > README.md
git add README.md && git commit -m "docs: add README"
```

---

## Part 1 — What Rebase Actually Does

Create a diverged situation (main has moved after you branched):

```bash
git switch -c feature/user-module

# Two commits on the feature branch
cat > user.py << 'EOF'
def get_user(user_id):
    return {"id": user_id, "name": "Alice"}
EOF
git add user.py && git commit -m "feat: add get_user"

cat >> user.py << 'EOF'

def list_users():
    return [{"id": 1}, {"id": 2}]
EOF
git add user.py && git commit -m "feat: add list_users"

# Meanwhile, two commits land on main
git switch main
echo "LOG_LEVEL = 'INFO'" > config.py
git add config.py && git commit -m "feat: add config"

echo "## Changelog" >> README.md
git add README.md && git commit -m "docs: start changelog"

git log --oneline --graph --all
# * <sha> docs: start changelog          ← main
# * <sha> feat: add config               ← main
# | * <sha> feat: add list_users         ← feature
# | * <sha> feat: add get_user           ← feature
# |/
# * <sha> docs: add README               ← common ancestor
```

Now rebase the feature branch on top of main:

```bash
git switch feature/user-module
git rebase main
```

Git will:
1. Find the common ancestor (the README commit)
2. Temporarily remove your two commits
3. Fast-forward to the tip of main
4. Replay your two commits on top, creating **new SHAs**

```bash
git log --oneline --graph --all
# * <sha> feat: add list_users           ← feature (NEW SHA)
# * <sha> feat: add get_user             ← feature (NEW SHA)
# * <sha> docs: start changelog          ← main
# * <sha> feat: add config               ← main
# * <sha> docs: add README
```

The history is now linear. When you merge into main, it's a fast-forward — no merge commit.

```bash
git switch main
git merge feature/user-module
git log --oneline --graph
# Clean linear history, no diamond
```

**Key insight**: Rebasing creates new commit objects (new SHAs) that are copies of the originals. The originals still exist until GC. Never rebase commits already pushed to a shared remote — you'd be replacing SHAs others have.

---

## Part 2 — Rebase Conflict Resolution

Conflicts during rebase happen commit-by-commit, not all at once like merge.

```bash
git switch -c feature/conflicting

# Change a file main will also change
python -c "
content = open('README.md').read()
open('README.md', 'w').write(content + '\n## API\nUser endpoints.\n')
"
git add README.md && git commit -m "docs: add API section"

python -c "
content = open('README.md').read()
open('README.md', 'w').write(content + '\n## Config\nSee config.py.\n')
"
git add README.md && git commit -m "docs: add Config section"

# Commit to main that conflicts with first feature commit
git switch main
python -c "
content = open('README.md').read()
open('README.md', 'w').write(content + '\n## REST API\nHTTP endpoints here.\n')
"
git add README.md && git commit -m "docs: add REST API section"

git switch feature/conflicting
git rebase main
```

When a conflict occurs:

```
CONFLICT (content): Merge conflict in README.md
error: could not apply <sha>... docs: add API section
```

Git is paused **after** attempting to apply the first conflicting commit. The others haven't been attempted yet.

```bash
git status          # shows conflicting files

# Resolve the conflict in README.md
# Remove <<<< ==== >>>> markers and edit to the right content

git add README.md
git rebase --continue   # apply the next commit in the sequence
```

If the next commit also conflicts, resolve it the same way. Repeat until done.

```bash
# If you want to give up entirely:
git rebase --abort      # returns to the pre-rebase state
```

---

## Part 3 — Interactive Rebase (`-i`)

Interactive rebase is your history editing tool. Use it to clean up before opening a PR.

Create a branch with messy history (realistic "how you actually work"):

```bash
git switch main
git switch -c feature/payment

echo "def process_payment(amount): pass" > payment.py
git add payment.py && git commit -m "wip"

echo "def validate_card(card): return True" >> payment.py
git add payment.py && git commit -m "add validate"

echo "# typo fix" >> payment.py
git add payment.py && git commit -m "fix tyop"

echo "def refund(transaction_id): pass" >> payment.py
git add payment.py && git commit -m "wip: refund"

echo "def refund(transaction_id): return True" > /tmp/fix.py
python -c "
lines = open('payment.py').readlines()
for i,l in enumerate(lines):
    if 'def refund' in l:
        lines[i] = 'def refund(transaction_id): return True\n'
open('payment.py', 'w').writelines(lines)
"
git add payment.py && git commit -m "fix refund logic"

cat payment.py >> /dev/null
echo "PAYMENT_GATEWAY = 'stripe'" >> payment.py
git add payment.py && git commit -m "add gateway config"

git log --oneline
# 6 messy commits that should be 2 clean ones
```

Now clean it up with interactive rebase:

```bash
git rebase -i HEAD~6
```

Git opens your editor with:

```
pick <sha> wip
pick <sha> add validate
pick <sha> fix tyop
pick <sha> wip: refund
pick <sha> fix refund logic
pick <sha> add gateway config
```

Edit it to:

```
reword <sha> wip
fixup  <sha> add validate
fixup  <sha> fix tyop
squash <sha> wip: refund
fixup  <sha> fix refund logic
pick   <sha> add gateway config
```

Save and close. Git will:
1. Stop on the first commit for you to reword it → write: `feat: add payment processing`
2. Apply `add validate` silently into the first commit
3. Apply `fix tyop` silently into the first commit
4. Stop for `squash` — opens editor showing both messages → write: `feat: add refund support`
5. Apply `fix refund logic` silently into the squash commit
6. Apply `add gateway config` as-is

```bash
git log --oneline
# Three clean commits instead of six messy ones
```

---

## Part 4 — `rebase --onto` (Advanced)

Scenario: You branched a feature off another feature, and now want to rebase it directly onto main.

```bash
git switch main
git switch -c feature/base-work
echo "def base(): pass" > base.py && git add base.py && git commit -m "base work"

git switch -c feature/child-work
echo "def child(): pass" > child.py && git add child.py && git commit -m "child work"
echo "def child_v2(): pass" >> child.py && git add child.py && git commit -m "child v2"

git log --oneline --graph --all
# * child v2           ← feature/child-work
# * child work
# * base work          ← feature/base-work
# * ...main commits...
```

You want to land `child-work` directly on main (without `base-work`):

```bash
git rebase --onto main feature/base-work feature/child-work
# Syntax: git rebase --onto <newbase> <upstream> <branch>
# "Take commits after feature/base-work, up to feature/child-work, and put them on main"

git log --oneline --graph --all
# * child v2           ← feature/child-work (rebased onto main)
# * child work
# * ...main...
# | * base work        ← feature/base-work (untouched)
```

---

## Part 5 — `git pull --rebase`

Configure pull to always rebase instead of merge:

```bash
git config pull.rebase true
# Now `git pull` = `git fetch` + `git rebase origin/main`
# Instead of creating a merge commit for upstream changes
```

This keeps your local history linear even when working on a shared branch.

---

## Challenges

1. Create a branch with 8 commits. Use `git rebase -i` to:
   - Squash the first 3 into one commit with a clean message
   - Drop commit #5 entirely
   - Reword commit #7
   - Leave the rest as-is

2. Intentionally create a rebase conflict. Resolve it mid-rebase for the first commit, then let the remaining commits apply cleanly. Verify the final log is correct.

3. Use `git rebase --onto` to move a 3-commit branch that was accidentally based on `feature/X` so that it's based on `main` instead.

4. Compare: create two identical branches. Merge one into main with `--no-ff`. Rebase the other onto main and merge. Use `git log --graph` to compare the resulting histories.

---

## Rebase Command Reference

```bash
git rebase main                    # rebase current branch onto main
git rebase -i HEAD~N              # interactive rebase last N commits
git rebase --onto <new> <old>     # move branch to new base
git rebase --continue             # after resolving a conflict
git rebase --skip                 # skip the conflicting commit
git rebase --abort                # cancel and restore pre-rebase state
```

## Summary

| Use case | Command |
|----------|---------|
| Bring feature up to date with main | `git rebase main` |
| Clean up WIP commits before PR | `git rebase -i HEAD~N` |
| Move branch to different base | `git rebase --onto <new> <old> <branch>` |
| Always pull cleanly | `git pull --rebase` |
| Conflict mid-rebase | resolve → `git add` → `git rebase --continue` |

*Next: [[L05_REMOTE_WORKFLOWS]]*
