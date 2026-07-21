# Lab 10 — Trunk-Based Development

> **Goal**: Simulate TBD — the workflow used by Google, Meta, and most large-scale continuous delivery teams. Short-lived branches, feature flags, fast CI, and always-green trunk.
> **Time**: ~50 minutes
> **Prereq**: [[L09_GIT_FLOW]]

---

## What TBD Is

```
main (trunk) ← always green, always releasable
  ├── short-lived branch (dev-a, 1 day)   → merge via PR
  ├── short-lived branch (dev-b, 6 hours) → merge via PR
  └── short-lived branch (dev-c, 2 days)  → merge via PR
```

**Key differences from GitHub Flow**:
- Branches live at most **1-2 days** (ideally hours)
- Incomplete features are hidden behind **feature flags**, not kept on branches
- **CI must be green** before any merge — trunk never breaks
- Releases are cut from trunk (not from long-lived branches)
- Teams commit to trunk multiple times per day

**Why it's hard**: requires discipline, feature flags as a first-class pattern, excellent test coverage, and fast CI.

---

## Setup

```bash
mkdir tbd-lab && cd tbd-lab
git init --bare trunk.git

git clone trunk.git dev-a
cd dev-a
git config user.name "Dev A"
git config user.email "deva@example.com"

# Build the project foundation
mkdir -p src tests
cat > src/flags.py << 'EOF'
import os

# Feature flags — control what's live without deploying
FLAGS = {
    "new_checkout": os.getenv("FF_NEW_CHECKOUT", "false").lower() == "true",
    "ai_search":    os.getenv("FF_AI_SEARCH",    "false").lower() == "true",
    "dark_mode":    os.getenv("FF_DARK_MODE",    "true").lower()  == "true",
}

def is_enabled(flag_name: str) -> bool:
    return FLAGS.get(flag_name, False)
EOF

cat > src/api.py << 'EOF'
from src.flags import is_enabled

def handle_checkout(cart):
    if is_enabled("new_checkout"):
        return _new_checkout(cart)
    return _legacy_checkout(cart)

def _legacy_checkout(cart):
    return {"method": "legacy", "total": sum(i["price"] for i in cart)}

def _new_checkout(cart):
    raise NotImplementedError("new checkout not yet built")
EOF

cat > src/ci.sh << 'EOF'
#!/bin/bash
set -e
echo "=== Running CI ==="
python -m py_compile src/*.py
echo "Syntax OK"
# python -m pytest tests/ -q  # uncomment when tests exist
echo "=== CI PASSED ==="
EOF
chmod +x src/ci.sh

git add . && git commit -m "init: trunk baseline with feature flag system"
git push origin main
cd ..

git clone trunk.git dev-b
cd dev-b
git config user.name "Dev B"
git config user.email "devb@example.com"
cd ..
```

---

## Part 1 — Short-Lived Feature Branch: ≤1 Day

Dev A works on a small change that can be completed and merged today.

```bash
cd dev-a
git switch main && git pull origin main

# Branch with a descriptive name and start date
git switch -c da/add-cart-validation

# Do the work — ONE focused change
cat > src/cart.py << 'EOF'
def validate_cart(cart):
    if not cart:
        raise ValueError("Cart is empty")
    for item in cart:
        if item.get("price", 0) <= 0:
            raise ValueError(f"Invalid price for item: {item}")
    return True
EOF

cat > tests/test_cart.py << 'EOF'
import pytest
from src.cart import validate_cart

def test_empty_cart_raises():
    with pytest.raises(ValueError, match="empty"):
        validate_cart([])

def test_invalid_price_raises():
    with pytest.raises(ValueError, match="Invalid price"):
        validate_cart([{"name": "x", "price": -1}])

def test_valid_cart_passes():
    assert validate_cart([{"name": "Widget", "price": 9.99}]) is True
EOF

git add src/cart.py tests/test_cart.py
git commit -m "feat: add cart validation with tests"

# Run CI before pushing
bash src/ci.sh

git push -u origin da/add-cart-validation

# Self-review / fast PR → merge (same day)
git switch main
git merge --no-ff origin/da/add-cart-validation -m "merge: cart validation (#1)"
git push origin main
git push origin --delete da/add-cart-validation
git branch -d da/add-cart-validation
```

---

## Part 2 — Feature Flag Pattern (Incomplete Feature on Trunk)

Dev B starts the `new_checkout` feature. It will take 3 days. Rather than keeping a 3-day branch open, they commit daily behind a flag.

### Day 1: Commit stub behind flag (branch lives <1 day)

```bash
cd ../dev-b
git switch main && git pull origin main
git switch -c db/new-checkout-day1

# The flag already exists in flags.py (FF_NEW_CHECKOUT=false by default)
# Implement the first slice: data validation
python -c "
content = open('src/api.py').read()
content = content.replace(
    'def _new_checkout(cart):\n    raise NotImplementedError(\"new checkout not yet built\")',
    '''def _new_checkout(cart):
    # Step 1: validate (day 1 — more steps behind flag)
    from src.cart import validate_cart
    validate_cart(cart)
    total = sum(i[\"price\"] for i in cart)
    return {\"method\": \"new\", \"total\": total, \"validated\": True}'''
)
open('src/api.py', 'w').write(content)
"

git add src/api.py
git commit -m "feat(checkout): implement basic new checkout flow [FF: new_checkout]"

bash src/ci.sh    # CI passes — feature is behind flag

git push -u origin db/new-checkout-day1

# Merge to trunk same day — the flag keeps it dark
git switch main
git merge --no-ff origin/db/new-checkout-day1 -m "merge: new checkout day 1 [flag: off] (#2)"
git push origin main
git push origin --delete db/new-checkout-day1
git branch -d db/new-checkout-day1
```

### Day 2: Another slice, another short branch

```bash
git switch main && git pull origin main
git switch -c db/new-checkout-day2

# Add discount calculation to new checkout
python -c "
content = open('src/api.py').read()
content = content.replace(
    '    return {\"method\": \"new\", \"total\": total, \"validated\": True}',
    '''    discount = total * 0.1 if total > 50 else 0
    return {
        \"method\": \"new\",
        \"subtotal\": total,
        \"discount\": discount,
        \"total\": total - discount,
        \"validated\": True,
    }'''
)
open('src/api.py', 'w').write(content)
"
git add src/api.py
git commit -m "feat(checkout): add discount logic to new checkout [FF: new_checkout]"

bash src/ci.sh

git push -u origin db/new-checkout-day2

git switch main
git merge --no-ff origin/db/new-checkout-day2 -m "merge: new checkout day 2 [flag: off] (#3)"
git push origin main
git push origin --delete db/new-checkout-day2
git branch -d db/new-checkout-day2
```

### Day 3: Flip the flag on (gradual rollout)

```bash
git switch main && git pull origin main
git switch -c db/enable-new-checkout

# Update flag default to true (or remove the env var override)
python -c "
content = open('src/flags.py').read()
content = content.replace(
    '\"new_checkout\": os.getenv(\"FF_NEW_CHECKOUT\", \"false\").lower() == \"true\"',
    '\"new_checkout\": os.getenv(\"FF_NEW_CHECKOUT\", \"true\").lower() == \"true\"'
)
open('src/flags.py', 'w').write(content)
"
git add src/flags.py
git commit -m "feat(flags): enable new_checkout by default — rolling out"

bash src/ci.sh

git push -u origin db/enable-new-checkout

git switch main
git merge --no-ff origin/db/enable-new-checkout -m "merge: roll out new checkout (#4)"
git push origin main
git push origin --delete db/enable-new-checkout
git branch -d db/enable-new-checkout
```

---

## Part 3 — Release From Trunk

In TBD, releases are cut from trunk at any point. No release branches for stabilization — CI ensures trunk is always stable.

```bash
# Tag a release directly on main
git switch main
git pull origin main
git log --oneline -5    # review recent commits

git tag -a v2.0.0 -m "Release 2.0.0 — new checkout, cart validation"
git push origin v2.0.0

# If a release needs emergency stabilization, a release branch is cut
# (rare in TBD — usually you just revert on trunk)
git switch -c release/2.0
git push -u origin release/2.0
# Only cherry-pick critical fixes here if needed
```

---

## Part 4 — Simulating the "Always Green" Requirement

```bash
# Write a pre-merge check script
cat > src/gate.sh << 'EOF'
#!/bin/bash
set -e
echo "=== Pre-merge gate ==="
python -m py_compile src/*.py
echo "Syntax check: PASS"

# Check no branch is older than 2 days
BRANCH_AGE=$(git log --format="%ar" origin/HEAD..HEAD | tail -1)
echo "Branch age: $BRANCH_AGE"

echo "=== Gate PASSED — safe to merge ==="
EOF
chmod +x src/gate.sh
git add src/gate.sh
git commit -m "chore: add pre-merge gate script"
git push origin main
```

Simulate a **breaking commit being blocked**:

```bash
git switch -c db/broken-change

# Introduce a syntax error
echo "def broken(" >> src/api.py
git add src/api.py && git commit -m "wip: broken syntax"

bash src/ci.sh || echo "CI FAILED — do not merge"
# Fix it before you can merge
git revert HEAD --no-edit
git push -u origin db/broken-change

git switch main
bash src/ci.sh && git merge --no-ff origin/db/broken-change -m "merge: fixed (#5)"
git push origin main
```

---

## Part 5 — Comparing Trunk State to Deployed Versions

```bash
# See exactly what changed between the last deployed tag and trunk
git log v2.0.0..HEAD --oneline
git diff v2.0.0..HEAD --stat

# List all tags
git tag --sort=-version:refname | head -10

# Find when a specific function was added
git log -S "new_checkout" --oneline

# Audit: who's committed to trunk in the last 24 hours
git log --since="24 hours ago" --format="%h %an %s" 
```

---

## Challenges

1. Create a feature flag for `ai_search`. Implement the feature in 3 daily branches (each branch lives <1 day, each merges to main with the flag off). On day 4, flip the flag on.

2. Simulate a breaking change reaching trunk. Immediately revert it on trunk using `git revert`. Confirm CI passes on the reverted trunk. Then fix the issue properly on a short branch.

3. Compare the `git log --graph` of this lab vs L09 (Git Flow). TBD should be almost entirely linear. Git Flow should have many diamonds.

4. Write a `pre-push` hook (in `.git/hooks/pre-push`) that runs `bash src/ci.sh` and refuses to push if it fails. Test it by trying to push a branch with broken Python.

---

## TBD vs Other Workflows

| | GitHub Flow | Git Flow | TBD |
|---|---|---|---|
| Branch lifespan | Days–weeks | Days–weeks | Hours–2 days |
| Feature flags required | No | No | Yes |
| Incomplete features | Stay on branch | Stay on branch | On trunk, behind flag |
| Release process | Tag main | Release branch | Tag main |
| Emergency fix | Branch from main | Hotfix branch | Revert + fix on trunk |
| CI requirements | Strong | Moderate | Extremely strong |
| Team discipline required | Medium | High | Very high |

---

## TBD Core Principles

1. **Branch lifespan ≤ 2 days** — if longer, split the work or use a flag
2. **Trunk is always green** — CI is the enforcement mechanism
3. **Feature flags over feature branches** — ship the code, hide the feature
4. **Revert over fix-forward** — if trunk breaks, revert immediately, fix properly on a branch
5. **Small, focused commits** — each commit should be a single logical change
6. **Everyone owns trunk quality** — no "it works on my branch" excuses

*See also: [[GIT]] — reference · [[L08_GITHUB_FLOW]] · [[L09_GIT_FLOW]]*
