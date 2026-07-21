# Lab 09 — Git Flow

> **Goal**: Simulate a full Git Flow release cycle — feature branches, a release branch, a hotfix, and the double-merge rule (main + develop). Understand exactly when each branch type is used and why.
> **Time**: ~60 minutes
> **Prereq**: [[L08_GITHUB_FLOW]]

---

## Git Flow Branch Map

```
main        ← production only (tagged at every release)
develop     ← integration branch (always working state)
  ├── feature/x       → merges into: develop
  ├── feature/y       → merges into: develop
  └── feature/z       → merges into: develop
release/1.1 ← branched from: develop
            → merges into: main AND develop
hotfix/1.0.1← branched from: main
             → merges into: main AND develop
```

**When to use Git Flow**: Versioned software with scheduled releases (e.g., libraries, mobile apps, enterprise software with QA cycles).

---

## Setup

```bash
mkdir git-flow-lab && cd git-flow-lab
git init --bare origin.git
git clone origin.git repo
cd repo
git config user.name "Dev"
git config user.email "dev@example.com"
```

### Initialize the two permanent branches

```bash
# main: production baseline
cat > app.py << 'EOF'
VERSION = "1.0.0"

def run():
    print(f"App v{VERSION} starting")
EOF
git add app.py && git commit -m "init: v1.0.0 production baseline"
git push origin main
git tag v1.0.0
git push origin v1.0.0

# develop: integration branch, branched from main
git switch -c develop
git push -u origin develop
```

---

## Part 1 — Feature Branches

Feature branches **always branch from `develop`** and **always merge back into `develop`**.

### Feature A: User Authentication

```bash
git switch develop
git switch -c feature/user-auth

# Three commits of real work
cat > auth.py << 'EOF'
def login(username, password):
    if username == "admin" and password == "secret":
        return {"token": "abc123", "user": username}
    return None
EOF
git add auth.py && git commit -m "feat(auth): add login function"

cat >> auth.py << 'EOF'

def logout(token):
    # invalidate token
    return True
EOF
git add auth.py && git commit -m "feat(auth): add logout function"

cat > tests/test_auth.py << 'EOF'
from auth import login, logout

def test_valid_login():
    result = login("admin", "secret")
    assert result is not None
    assert "token" in result

def test_invalid_login():
    assert login("admin", "wrong") is None
EOF
mkdir -p tests && mv tests/test_auth.py tests/test_auth.py 2>/dev/null; git add tests/
git commit -m "test(auth): add login/logout tests"

# Merge back into develop (NOT main)
git switch develop
git merge --no-ff feature/user-auth -m "merge: user authentication (#1)"
git branch -d feature/user-auth
```

### Feature B: Product Catalog (developed in parallel)

```bash
git switch develop
git switch -c feature/product-catalog

cat > catalog.py << 'EOF'
PRODUCTS = [
    {"id": 1, "name": "Widget", "price": 9.99},
    {"id": 2, "name": "Gadget", "price": 24.99},
]

def list_products():
    return PRODUCTS

def get_product(product_id):
    return next((p for p in PRODUCTS if p["id"] == product_id), None)
EOF
git add catalog.py && git commit -m "feat(catalog): add product listing"

cat >> catalog.py << 'EOF'

def search_products(query):
    return [p for p in PRODUCTS if query.lower() in p["name"].lower()]
EOF
git add catalog.py && git commit -m "feat(catalog): add product search"

git switch develop
git merge --no-ff feature/product-catalog -m "merge: product catalog (#2)"
git branch -d feature/product-catalog
```

### Feature C: Shopping Cart (not ready for this release)

```bash
git switch develop
git switch -c feature/shopping-cart

echo "# Shopping cart — WIP" > cart.py
git add cart.py && git commit -m "feat(cart): begin shopping cart (WIP)"

# This feature will NOT be in v1.1 — it stays on its branch
# (We come back to it in a future release cycle)
```

---

## Part 2 — Release Branch

When develop is ready to ship, cut a release branch. **Only bug fixes and release-prep commits go here — no new features.**

```bash
git switch develop
git switch -c release/1.1

# Release-prep: bump version, update changelog
python -c "
content = open('app.py').read()
open('app.py', 'w').write(content.replace('VERSION = \"1.0.0\"', 'VERSION = \"1.1.0\"'))
"
git add app.py && git commit -m "chore(release): bump version to 1.1.0"

cat > CHANGELOG.md << 'EOF'
# Changelog

## v1.1.0

### Features
- User authentication (login/logout)
- Product catalog with search

### Bug Fixes
- (none)
EOF
git add CHANGELOG.md && git commit -m "docs: add v1.1.0 changelog"

# QA finds a bug DURING the release cycle — fix goes on release branch
python -c "
content = open('auth.py').read()
content = content.replace(
    'if username == \"admin\" and password == \"secret\"',
    'if not username or not password:\n        return None\n    if username == \"admin\" and password == \"secret\"'
)
open('auth.py', 'w').write(content)
"
git add auth.py && git commit -m "fix(auth): reject empty credentials"
```

### The Double-Merge: release → main AND develop

This is the critical Git Flow step. The release branch closes into **both** long-running branches.

```bash
# 1. Merge into main and tag
git switch main
git merge --no-ff release/1.1 -m "release: merge v1.1.0 to production"
git tag -a v1.1.0 -m "Release 1.1.0 — auth + catalog"
git push origin main
git push origin v1.1.0

# 2. Merge into develop (so develop has the release fixes too)
git switch develop
git merge --no-ff release/1.1 -m "release: sync v1.1.0 fixes back to develop"
git push origin develop

# 3. Delete the release branch (it's served its purpose)
git branch -d release/1.1
```

```bash
git log --oneline --graph --all
# You should see the diamond structure:
#
# *   release: sync v1.1.0 fixes back to develop  (develop)
# |\
# | *   release: merge v1.1.0 to production        (main, tag: v1.1.0)
# |/|
# | |
# * | merge: product catalog (#2)
# | |
# * | merge: user authentication (#1)
# |/
# * init: v1.0.0 production baseline
```

---

## Part 3 — Hotfix Branch

A critical bug is discovered in production (v1.1.0). Hotfix branches **always branch from `main`** (not develop), because develop may have unfinished work from future releases.

```bash
git switch main
git switch -c hotfix/1.1.1

# Fix the critical production bug
python -c "
content = open('auth.py').read()
content = content.replace(
    'return {\"token\": \"abc123\", \"user\": username}',
    'import secrets\n    return {\"token\": secrets.token_hex(16), \"user\": username}'
)
open('auth.py', 'w').write(content)
"
git add auth.py && git commit -m "fix(auth): use cryptographically secure token"

python -c "
content = open('app.py').read()
open('app.py', 'w').write(content.replace('VERSION = \"1.1.0\"', 'VERSION = \"1.1.1\"'))
"
git add app.py && git commit -m "chore(release): bump version to 1.1.1"
```

### Hotfix double-merge (same rule as release)

```bash
# 1. Merge into main and tag
git switch main
git merge --no-ff hotfix/1.1.1 -m "hotfix: secure token generation (#3)"
git tag -a v1.1.1 -m "Hotfix 1.1.1 — secure auth tokens"
git push origin main
git push origin v1.1.1

# 2. Merge into develop (critical: don't lose the fix)
git switch develop
git merge --no-ff hotfix/1.1.1 -m "hotfix: sync secure token fix to develop"
git push origin develop

# 3. Delete
git branch -d hotfix/1.1.1
```

---

## Part 4 — Continue the Next Release Cycle

The shopping cart feature (still on its branch) can now be resumed for v1.2.

```bash
git switch feature/shopping-cart

# It was based on old develop — update it
git rebase develop

# Finish the work
cat > cart.py << 'EOF'
CART = []

def add_to_cart(product_id, quantity=1):
    CART.append({"product_id": product_id, "quantity": quantity})
    return CART

def view_cart():
    return CART

def clear_cart():
    CART.clear()
EOF
git add cart.py && git commit -m "feat(cart): implement add/view/clear cart"

git switch develop
git merge --no-ff feature/shopping-cart -m "merge: shopping cart (#4)"
git branch -d feature/shopping-cart

# Cut release/1.2 when ready
git switch -c release/1.2
python -c "
content = open('app.py').read()
open('app.py', 'w').write(content.replace('VERSION = \"1.1.1\"', 'VERSION = \"1.2.0\"'))
"
git add app.py && git commit -m "chore(release): bump version to 1.2.0"

git switch main
git merge --no-ff release/1.2 -m "release: merge v1.2.0 to production"
git tag -a v1.2.0 -m "Release 1.2.0 — shopping cart"

git switch develop
git merge --no-ff release/1.2 -m "release: sync v1.2.0 to develop"
git branch -d release/1.2
```

---

## Git Flow Rules Summary

| Branch | Branches from | Merges into | When |
|--------|--------------|-------------|------|
| `feature/*` | `develop` | `develop` | New features |
| `release/*` | `develop` | `main` + `develop` | Release prep |
| `hotfix/*` | `main` | `main` + `develop` | Production emergency |

### Critical Rules

1. **Features never go to main directly** — always via develop
2. **Hotfixes branch from main, not develop** — develop may have future work
3. **Release branches get bug fixes only** — no features
4. **Double-merge is mandatory** — both main and develop must get the release/hotfix changes
5. **Tag every main merge** — traceability

---

## Challenges

1. Create two features (A and B) in parallel on separate branches from `develop`. Feature A merges first. Feature B has a conflict with A. Resolve the conflict and merge B.

2. Simulate QA finding two bugs during the release cycle. Fix both on the `release/*` branch before doing the double-merge.

3. After merging a hotfix to main, forget to merge to develop. Simulate the consequence (develop is missing the fix). Then correct it with a cherry-pick.

4. Compare the git log graph of this lab vs the GitHub Flow lab (L08). Which is easier to read? Which is safer for continuous deployment?

---

## When to Choose Git Flow vs GitHub Flow

| Factor | GitHub Flow | Git Flow |
|--------|-------------|---------|
| Release cadence | Multiple per day | Scheduled (weekly/monthly) |
| QA process | Automated CI/CD | Dedicated QA phase |
| Rollback strategy | Revert + redeploy | Hotfix branch |
| Team size | Any | Medium to large |
| Complexity | Low | High |
| Mobile/library/enterprise | Poor fit | Good fit |

*Next: [[L10_TRUNK_BASED_DEV]]*
