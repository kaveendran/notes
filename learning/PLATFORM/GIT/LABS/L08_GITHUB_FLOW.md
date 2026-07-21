# Lab 08 — GitHub Flow Simulation

> **Goal**: Run a complete GitHub Flow cycle from scratch — feature branch → PR simulation → code review → merge → deploy. Everything simulated locally with two developer roles.
> **Time**: ~50 minutes
> **Prereq**: [[L05_REMOTE_WORKFLOWS]], [[L07_ADVANCED_TOOLS]]

---

## What GitHub Flow Is

```
main (always deployable)
  ├── feature/user-auth       → PR → merged → deployed
  ├── bugfix/null-pointer     → PR → merged → deployed
  └── hotfix/db-connection    → PR → merged → deployed
```

**The 6 steps**:
1. Branch off `main`
2. Add commits
3. Open a Pull Request (discussion + review)
4. Discuss and revise
5. Deploy from the branch (or after merge)
6. Merge to `main`

---

## Setup — Project and Two Developers

```bash
mkdir github-flow-lab && cd github-flow-lab
git init --bare origin.git

# Lead developer bootstraps the project
git clone origin.git lead
cd lead
git config user.name "Lead Dev"
git config user.email "lead@example.com"

mkdir -p src tests
cat > src/api.py << 'EOF'
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/health")
def health():
    return jsonify({"status": "ok"})

if __name__ == "__main__":
    app.run(port=5000)
EOF

cat > tests/test_api.py << 'EOF'
def test_health_returns_ok():
    # placeholder
    assert True
EOF

cat > README.md << 'EOF'
# API Service

## Running
python src/api.py

## Testing
pytest tests/
EOF

git add . && git commit -m "init: project scaffold with health endpoint"
git push origin main
cd ..

# Contributor clones
git clone origin.git contributor
cd contributor
git config user.name "Contributor"
git config user.email "contrib@example.com"
cd ..
```

---

## Cycle 1 — Feature Branch: User Listing Endpoint

### Step 1: Branch off main

```bash
cd contributor
git switch main
git pull origin main              # always start fresh from main
git switch -c feature/user-listing
```

### Step 2: Commits (simulate real development)

```bash
# First commit: add the data layer
cat > src/users.py << 'EOF'
USERS = [
    {"id": 1, "name": "Alice", "role": "admin"},
    {"id": 2, "name": "Bob",   "role": "member"},
]

def get_all_users():
    return USERS

def get_user(user_id):
    return next((u for u in USERS if u["id"] == user_id), None)
EOF
git add src/users.py
git commit -m "feat(users): add in-memory user store"

# Second commit: add the API route
python -c "
content = open('src/api.py').read()
addition = '''
from src.users import get_all_users, get_user

@app.route(\"/users\")
def list_users():
    return jsonify(get_all_users())

@app.route(\"/users/<int:user_id>\")
def get_user_by_id(user_id):
    user = get_user(user_id)
    if not user:
        return jsonify({\"error\": \"not found\"}), 404
    return jsonify(user)
'''
# Insert before 'if __name__'
content = content.replace('if __name__', addition + '\nif __name__')
open('src/api.py', 'w').write(content)
"
git add src/api.py
git commit -m "feat(api): add /users and /users/<id> endpoints"

# Third commit: add tests
cat > tests/test_users.py << 'EOF'
from src.users import get_all_users, get_user

def test_get_all_users_returns_list():
    users = get_all_users()
    assert isinstance(users, list)
    assert len(users) == 2

def test_get_user_returns_correct_user():
    user = get_user(1)
    assert user["name"] == "Alice"

def test_get_user_returns_none_for_missing():
    assert get_user(999) is None
EOF
git add tests/test_users.py
git commit -m "test(users): unit tests for user store"
```

### Step 3: Push the branch (open the "PR")

```bash
git push -u origin feature/user-listing

git log --oneline origin/main..HEAD
# Shows 3 commits that would be in the PR
```

### Step 4: Simulate code review (lead reviews)

```bash
cd ../lead
git fetch origin
git switch -c review/user-listing origin/feature/user-listing

# Review: see what changed
git diff main..review/user-listing --stat
git log main..review/user-listing --oneline
git diff main..review/user-listing

# Lead notices: missing input validation on user_id
# Leaves a "comment" by creating a file with review notes
cat > REVIEW_NOTES.txt << 'EOF'
Looks good overall. Two comments:
1. The /users/<id> route should validate that user_id is positive.
2. Test coverage should include the 404 case.
EOF
# (In real GitHub this would be an inline comment — we simulate with a note)
echo "Review notes left. Requesting changes."
cd ..
```

### Step 5: Contributor addresses review feedback

```bash
cd contributor
git switch feature/user-listing

# Address feedback: validation + 404 test
python -c "
content = open('src/api.py').read()
content = content.replace(
    'def get_user_by_id(user_id):',
    'def get_user_by_id(user_id):\n    if user_id <= 0:\n        return jsonify({\"error\": \"invalid id\"}), 400'
)
open('src/api.py', 'w').write(content)
"
git add src/api.py
git commit -m "fix(api): validate user_id is positive"

cat >> tests/test_users.py << 'EOF'

def test_get_user_404_case():
    # Ensures None is returned, API layer should return 404
    assert get_user(-1) is None
    assert get_user(9999) is None
EOF
git add tests/test_users.py
git commit -m "test(users): add 404 and invalid-id coverage"

git push origin feature/user-listing
```

### Step 6: Merge to main (PR approved)

```bash
cd ../lead
git switch main
git pull origin main

# Option A: Regular merge (preserves branch history)
git merge --no-ff origin/feature/user-listing -m "merge: add user listing endpoints (#1)"

# Option B: Squash merge (clean single commit on main)
# git merge --squash origin/feature/user-listing
# git commit -m "feat: user listing endpoints with validation (#1)"

git push origin main

# Clean up the feature branch on remote
git push origin --delete feature/user-listing
cd ..
```

---

## Cycle 2 — Hotfix: Production Bug

A bug report comes in. The `/health` endpoint returns the wrong status code under load.

```bash
cd lead
git switch main
git pull origin main

# Hotfix branches directly off main
git switch -c hotfix/health-status-code

python -c "
content = open('src/api.py').read()
content = content.replace(
    'return jsonify({\"status\": \"ok\"})',
    'return jsonify({\"status\": \"ok\", \"version\": \"1.0\"}), 200'
)
open('src/api.py', 'w').write(content)
"
git add src/api.py
git commit -m "fix(health): explicitly return 200 with version"

git push -u origin hotfix/health-status-code

# Fast PR — immediate merge for hotfixes
git switch main
git merge --no-ff hotfix/health-status-code -m "hotfix: health endpoint explicit 200 (#2)"
git push origin main
git push origin --delete hotfix/health-status-code

git tag -a v1.0.1 -m "hotfix: health endpoint"
git push origin v1.0.1
cd ..
```

---

## Cycle 3 — Concurrent Feature Branches

Simulate two features developed at the same time.

```bash
# Contributor works on feature/search
cd contributor
git switch main && git pull origin main
git switch -c feature/search
echo "def search_users(query): return []" > src/search.py
git add src/search.py && git commit -m "feat(search): stub search module"
git push -u origin feature/search

# Lead works on feature/pagination
cd ../lead
git switch main && git pull origin main
git switch -c feature/pagination
echo "def paginate(items, page, size): return items[page*size:(page+1)*size]" > src/pagination.py
git add src/pagination.py && git commit -m "feat(pagination): add paginate utility"
git push -u origin feature/pagination

# Lead's feature merges first
git switch main && git pull origin main
git merge --no-ff origin/feature/pagination -m "merge: add pagination utility (#3)"
git push origin main
git push origin --delete feature/pagination

# Contributor needs to update their branch before merging
cd ../contributor
git switch feature/search
git fetch origin
git rebase origin/main            # keep it up to date, linear history
git push --force-with-lease origin feature/search

git switch main && git pull origin main
git merge --no-ff origin/feature/search -m "merge: add search stub (#4)"
git push origin main
```

---

## Final State Audit

```bash
cd ../lead
git pull origin main
git log --oneline --graph

# Expected:
# * merge: add search stub (#4)
# * merge: add pagination utility (#3)
# * hotfix: health endpoint explicit 200 (#2)
# * merge: add user listing endpoints (#1)
# * init: project scaffold with health endpoint
```

---

## Challenges

1. Add a CI "gate" simulation: write a `ci.sh` script that runs `python -m py_compile src/*.py` and exits non-zero if it fails. Before each merge, run `bash ci.sh` and refuse to merge if it fails.

2. Simulate a conflict between two concurrent feature branches (both modify `api.py`). Resolve it during the rebase step before merging.

3. Practice the `--squash` merge strategy for one of the feature cycles. Compare the resulting `git log` to the `--no-ff` version.

4. Tag every merge to main with a semver tag (`v1.0.0`, `v1.1.0`, etc.) and use `git log v1.0.0..v1.1.0 --oneline` to generate a "what changed in this release" summary.

---

## GitHub Flow Rules Summary

| Rule | Why |
|------|-----|
| `main` is always deployable | No half-finished features on main |
| Every change gets a branch | Isolation, reviewability |
| Branch names are descriptive | `feature/`, `bugfix/`, `hotfix/` prefixes |
| Open PR early, not last | PR is for discussion, not just review gate |
| Delete branches after merge | Keep the repo clean |
| Tag releases on main | Traceability |

*Next: [[L09_GIT_FLOW]]*
