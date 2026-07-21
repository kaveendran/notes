# Month 1 — Python + SQL + Linux + Git

**Goal:** Lock in the fundamentals that every other skill builds on.
**Daily minimum:** 1 LeetCode SQL problem + 30 min Python scripting. Non-negotiable.

---

## Week 1 — Python Mastery

### What to Learn
- Lists, dicts, sets — operations and complexity
- Functions: args, kwargs, closures, decorators
- Classes: dunder methods, inheritance, dataclasses
- Generators and iterators (memory-efficient data processing)
- Type hints: `str`, `int`, `list[str]`, `Optional`, `TypedDict`
- Virtual environments: `venv`, `pip`, `requirements.txt`
- File I/O, context managers (`with` statement)
- Exception handling patterns

### Resource
- *Python for Data Analysis* — Wes McKinney (focus Ch. 1-4)
- Python docs: https://docs.python.org/3/

### Practice Tasks
- [ ] Write a decorator that logs function call time
- [ ] Write a generator that streams lines from a large CSV without loading it all into memory
- [ ] Build a dataclass-based config loader that reads from a JSON file
- [ ] Write a context manager for database connections (fake DB, just the pattern)

### Done When
- [ ] Can explain what a generator is and why it's better than a list for large data
- [ ] Wrote 3 decorators from scratch without looking it up

---

## Week 2 — SQL Mastery

### What to Learn
- Window functions: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`
- CTEs: `WITH` clause, recursive CTEs
- Aggregations: `GROUP BY`, `HAVING`, `ROLLUP`, `CUBE`
- Joins: INNER, LEFT, RIGHT, FULL OUTER, CROSS, SELF JOIN
- Subqueries vs CTEs vs window functions — when to use each
- Query execution plans: `EXPLAIN ANALYZE`
- Indexing: B-tree, hash, composite indexes, when indexes hurt

### Resources
- Mode SQL Tutorial: https://mode.com/sql-tutorial/
- LeetCode SQL 50 problem set

### Practice Tasks
- [ ] LeetCode: solve 15 SQL problems (at least 5 medium difficulty)
- [ ] Write a query that finds the top 3 products per category using window functions
- [ ] Write a recursive CTE that traverses an org chart (manager → reports)
- [ ] Run EXPLAIN ANALYZE on a query and identify the bottleneck

### Done When
- [ ] Can write window functions without referencing docs
- [ ] Understand what a query plan is and can read a basic one

---

## Week 3 — Linux CLI Mastery

### What to Learn
- Filesystem: `ls`, `find`, `locate`, permissions (`chmod`, `chown`), symlinks
- Text processing: `grep`, `awk`, `sed`, `sort`, `uniq`, `wc`, `cut`
- Process management: `ps`, `kill`, `htop`, `systemctl`, `journalctl`
- Networking: `curl`, `wget`, `netstat`, `ss`, `ping`, `traceroute`, `dig`
- Shell scripting: variables, conditionals, loops, functions, exit codes
- Environment variables: `export`, `.bashrc`, `.bash_profile`, `env`
- SSH: key generation, `~/.ssh/config`, tunneling basics

### Resource
- *The Linux Command Line* — William Shotts (free at https://linuxcommand.org/tlcl.php)

### Practice Tasks
- [ ] Write a bash script that: scans a directory, finds all `.log` files modified in the last 24 hours, gzips them, and moves them to an archive folder
- [ ] Write a script that checks if a process is running and restarts it if not
- [ ] SSH into any remote machine (cloud VM or home server) and run commands

### Done When
- [ ] Can navigate and manage a Linux system without needing a GUI
- [ ] Not afraid to write a basic bash script

---

## Week 4 — Git + Professional Workflow

### What to Learn
- Branching: `git branch`, `git checkout -b`, `git switch`
- Merging vs rebasing: when to use each, `git rebase -i`
- Conflict resolution
- Remote workflows: `git fetch`, `git pull --rebase`, `git push`
- `git log --oneline --graph`, `git diff`, `git blame`
- `.gitignore` patterns
- Conventional commits: `feat:`, `fix:`, `chore:`, `docs:`
- GitHub: pull requests, code review, branch protection rules

### Resource
- *Pro Git* — free at https://git-scm.com/book/en/v2 (Chapters 1-3 + 6)

### Practice Tasks
- [ ] Create a repo, make 5 commits with conventional commit messages
- [ ] Create a feature branch, make changes, rebase onto main, merge via PR
- [ ] Intentionally create a merge conflict and resolve it
- [ ] Set up a `.gitignore` for a Python project

### Done When
- [ ] Comfortable with rebase workflow
- [ ] Can resolve merge conflicts without panic

---

## Month 1 Exit Milestone

Build this project combining everything:

**"Data Pipeline Script"**
- Python script that reads a CSV of sales data
- Cleans and transforms it using pandas
- Writes summary statistics to a SQLite database
- Exposes a CLI interface with argparse
- Packaged in a git repo with proper `.gitignore`, conventional commits, README
- Runs in a Python virtual environment with `requirements.txt`

If you can build this cleanly, Month 1 is done.
