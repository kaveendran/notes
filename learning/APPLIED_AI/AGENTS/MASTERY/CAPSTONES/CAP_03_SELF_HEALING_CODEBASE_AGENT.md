# Capstone 3 — Self-Healing Codebase Agent

> **Project**: The most ambitious capstone. An agent that monitors a GitHub repository, reads bug reports (GitHub Issues), understands the codebase, writes fixes, creates tests, opens a PR, reviews it autonomously, and merges it if it passes. This is what autonomous software engineering looks like.

**Skills applied from**: ALL previous phases — this is the synthesis capstone.

**Why this project**: This is the category of agent that will most change software engineering. Claude Code is an early version of this. Building it yourself gives you deep understanding of both the capabilities and the current limitations.

---

## Architecture

```
GitHub Issue Created
        │
        ▼
┌───────────────────────┐
│   ISSUE ANALYZER      │  ← Reads issue, classifies bug type, identifies affected code
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│   CODEBASE READER     │  ← Builds understanding of relevant code sections
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│   HYPOTHESIS ENGINE   │  ← Generates 2-3 possible root causes (ToT style)
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│   FIX GENERATOR       │  ← Writes fix for most likely hypothesis
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│   TEST WRITER         │  ← Writes test that would have caught this bug
└───────────┬───────────┘
            │
     ┌──────▼──────┐
     │   SANDBOX   │  ← Runs tests in Docker container
     └──────┬──────┘
            │
         passes? ── NO ──► back to FIX GENERATOR
            │ YES
            ▼
┌───────────────────────┐
│   PR CREATOR          │  ← Opens GitHub PR with fix + test + description
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│   CODE REVIEWER       │  ← Another agent reviews the PR (adversarial)
└───────────┬───────────┘
            │
     passes? ── NO ──► back to FIX GENERATOR
            │ YES
            ▼
┌───────────────────────┐
│   HITL GATE           │  ← Human approves merge (for safety)
└───────────┬───────────┘
            │ approved
            ▼
         PR MERGED
```

---

## Setup

```bash
mkdir self_healing_agent && cd self_healing_agent
pip install anthropic pygithub gitpython docker python-dotenv

# Environment variables
echo "ANTHROPIC_API_KEY=your-key" > .env
echo "GITHUB_TOKEN=your-github-token" >> .env
echo "TARGET_REPO=owner/repo-name" >> .env
```

---

## Full Implementation

```python
# self_healing_agent.py
import os
import re
import json
import subprocess
import tempfile
from pathlib import Path
from dataclasses import dataclass, field
from typing import Optional
from github import Github
from anthropic import Anthropic

client = Anthropic()
gh = Github(os.environ["GITHUB_TOKEN"])
TARGET_REPO = os.environ["TARGET_REPO"]

# ─── Data Models ─────────────────────────────────────────────────────────────

@dataclass
class BugReport:
    issue_number: int
    title: str
    body: str
    labels: list[str]
    author: str
    
@dataclass
class BugAnalysis:
    bug_type: str               # logic_error, null_pointer, off_by_one, etc.
    affected_files: list[str]   # Best guess of which files are involved
    root_cause_hypotheses: list[str]  # 2-3 possible root causes
    reproduction_steps: str
    severity: str               # low, medium, high, critical

@dataclass 
class Fix:
    hypothesis: str             # Which hypothesis this fix addresses
    files_changed: dict[str, str]  # filename -> new content
    explanation: str
    test_code: str
    confidence: float

# ─── Step 1: Issue Analysis ───────────────────────────────────────────────────

def analyze_bug_report(issue: BugReport, repo_structure: str) -> BugAnalysis:
    """Analyze a bug report and identify the most likely affected code."""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"""Analyze this bug report for a Python codebase.

Bug Report:
Title: {issue.title}
Body: {issue.body}

Repository structure:
{repo_structure}

Provide:
BUG_TYPE: [category: logic_error|null_pointer|off_by_one|race_condition|import_error|other]
AFFECTED_FILES: [comma-separated list of most likely involved files]
HYPOTHESIS_1: [first possible root cause]
HYPOTHESIS_2: [second possible root cause]
HYPOTHESIS_3: [third possible root cause]  
REPRODUCTION: [how to reproduce this bug, step by step]
SEVERITY: [low|medium|high|critical]"""
        }]
    )
    
    text = response.content[0].text
    
    def extract(pattern: str) -> str:
        match = re.search(pattern, text, re.IGNORECASE)
        return match.group(1).strip() if match else ""
    
    files_str = extract(r'AFFECTED_FILES:\s*(.+)')
    files = [f.strip() for f in files_str.split(',') if f.strip()]
    
    hypotheses = [
        extract(r'HYPOTHESIS_1:\s*(.+)'),
        extract(r'HYPOTHESIS_2:\s*(.+)'),
        extract(r'HYPOTHESIS_3:\s*(.+)')
    ]
    hypotheses = [h for h in hypotheses if h]
    
    return BugAnalysis(
        bug_type=extract(r'BUG_TYPE:\s*(\w+)'),
        affected_files=files,
        root_cause_hypotheses=hypotheses,
        reproduction_steps=extract(r'REPRODUCTION:\s*(.+)'),
        severity=extract(r'SEVERITY:\s*(\w+)') or "medium"
    )

# ─── Step 2: Codebase Reading ─────────────────────────────────────────────────

def read_relevant_code(repo, affected_files: list[str]) -> dict[str, str]:
    """Read the content of files relevant to the bug."""
    
    code = {}
    
    for filepath in affected_files:
        try:
            file_content = repo.get_contents(filepath)
            code[filepath] = file_content.decoded_content.decode('utf-8')
        except Exception as e:
            print(f"  Could not read {filepath}: {e}")
    
    return code

def get_repo_structure(repo) -> str:
    """Get a tree view of the repository."""
    
    try:
        contents = repo.get_contents("")
        structure = []
        
        def list_dir(contents, prefix=""):
            for item in contents[:20]:  # Limit to first 20 items
                if item.type == "dir":
                    structure.append(f"{prefix}{item.name}/")
                    try:
                        sub_contents = repo.get_contents(item.path)
                        list_dir(sub_contents, prefix + "  ")
                    except:
                        pass
                else:
                    structure.append(f"{prefix}{item.name}")
        
        list_dir(contents)
        return "\n".join(structure[:100])  # Limit output
    except:
        return "Could not read repository structure"

# ─── Step 3: Fix Generation ───────────────────────────────────────────────────

def generate_fix(analysis: BugAnalysis, code: dict[str, str], 
                 hypothesis_idx: int = 0) -> Fix:
    """Generate a fix for one hypothesis."""
    
    hypothesis = analysis.root_cause_hypotheses[hypothesis_idx]
    
    code_context = "\n\n".join([
        f"=== {filename} ===\n{content[:3000]}"
        for filename, content in code.items()
    ])
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        messages=[{
            "role": "user",
            "content": f"""You are a senior software engineer fixing a bug.

Bug: {analysis.bug_type}
Root cause hypothesis: {hypothesis}

Relevant code:
{code_context}

Provide:
1. FILE_TO_CHANGE: [exact filename to modify]
2. FIXED_CODE: [complete fixed file content — not a diff, the full file]
3. EXPLANATION: [why this fixes the bug]
4. TEST_CODE: [a pytest test function that verifies the fix]
5. CONFIDENCE: [1-10 how confident you are this hypothesis is correct]

Format:
FILE_TO_CHANGE: [filename]
FIXED_CODE:
```python
[complete fixed file]
```
EXPLANATION: [explanation]
TEST_CODE:
```python
[test code]
```
CONFIDENCE: [n]"""
        }]
    )
    
    text = response.content[0].text
    
    # Parse the response
    file_match = re.search(r'FILE_TO_CHANGE:\s*(.+)', text)
    code_match = re.search(r'FIXED_CODE:\s*```python\n(.*?)```', text, re.DOTALL)
    explanation_match = re.search(r'EXPLANATION:\s*(.+?)(?=TEST_CODE:|$)', text, re.DOTALL)
    test_match = re.search(r'TEST_CODE:\s*```python\n(.*?)```', text, re.DOTALL)
    confidence_match = re.search(r'CONFIDENCE:\s*(\d+)', text)
    
    filename = file_match.group(1).strip() if file_match else list(code.keys())[0]
    fixed_code = code_match.group(1) if code_match else ""
    explanation = explanation_match.group(1).strip() if explanation_match else ""
    test_code = test_match.group(1) if test_match else ""
    confidence = float(confidence_match.group(1)) / 10.0 if confidence_match else 0.5
    
    return Fix(
        hypothesis=hypothesis,
        files_changed={filename: fixed_code},
        explanation=explanation,
        test_code=test_code,
        confidence=confidence
    )

# ─── Step 4: Testing in Sandbox ──────────────────────────────────────────────

def run_tests_in_sandbox(fix: Fix, original_code: dict[str, str]) -> dict:
    """Run the fix in an isolated environment."""
    
    with tempfile.TemporaryDirectory() as tmpdir:
        tmppath = Path(tmpdir)
        
        # Write original code
        for filename, content in original_code.items():
            (tmppath / filename).parent.mkdir(parents=True, exist_ok=True)
            (tmppath / filename).write_text(content)
        
        # Apply fix
        for filename, fixed_content in fix.files_changed.items():
            (tmppath / filename).write_text(fixed_content)
        
        # Write test file
        test_file = tmppath / "test_fix.py"
        test_file.write_text(fix.test_code)
        
        # Run tests
        try:
            result = subprocess.run(
                ["python", "-m", "pytest", "test_fix.py", "-v", "--tb=short"],
                cwd=tmpdir,
                capture_output=True,
                text=True,
                timeout=60
            )
            
            return {
                "passed": result.returncode == 0,
                "stdout": result.stdout[-2000:],  # Last 2000 chars
                "stderr": result.stderr[-500:],
                "exit_code": result.returncode
            }
        except subprocess.TimeoutExpired:
            return {"passed": False, "stdout": "", "stderr": "Tests timed out", "exit_code": 1}
        except Exception as e:
            return {"passed": False, "stdout": "", "stderr": str(e), "exit_code": 1}

# ─── Step 5: PR Creation ─────────────────────────────────────────────────────

def create_fix_pr(repo, issue: BugReport, fix: Fix, 
                  test_results: dict) -> str:
    """Create a GitHub PR with the fix."""
    
    # Create a branch
    base_branch = repo.get_branch("main")
    branch_name = f"fix/issue-{issue.issue_number}-{issue.title[:20].lower().replace(' ', '-')}"
    
    repo.create_git_ref(
        ref=f"refs/heads/{branch_name}",
        sha=base_branch.commit.sha
    )
    
    # Commit each changed file
    for filename, content in fix.files_changed.items():
        try:
            existing_file = repo.get_contents(filename, ref=branch_name)
            repo.update_file(
                path=filename,
                message=f"fix: {issue.title[:60]}",
                content=content,
                sha=existing_file.sha,
                branch=branch_name
            )
        except:
            repo.create_file(
                path=filename,
                message=f"fix: {issue.title[:60]}",
                content=content,
                branch=branch_name
            )
    
    # Add test file
    if fix.test_code:
        test_filename = f"tests/test_issue_{issue.issue_number}.py"
        repo.create_file(
            path=test_filename,
            message=f"test: add test for issue #{issue.issue_number}",
            content=fix.test_code,
            branch=branch_name
        )
    
    # Create PR
    pr = repo.create_pull(
        title=f"Fix: {issue.title}",
        body=f"""## Summary
Automated fix for issue #{issue.issue_number}.

## Root Cause
{fix.hypothesis}

## Fix Applied
{fix.explanation}

## Test Results
{'✅ All tests pass' if test_results['passed'] else '❌ Tests failing'}

```
{test_results['stdout'][-500:]}
```

## Files Changed
{chr(10).join(f'- `{f}`' for f in fix.files_changed.keys())}

---
*Generated by Self-Healing Codebase Agent*
Closes #{issue.issue_number}""",
        head=branch_name,
        base="main"
    )
    
    return pr.html_url

# ─── Step 6: Code Review Agent ───────────────────────────────────────────────

def review_pr(fix: Fix, issue: BugReport) -> dict:
    """Adversarial code review of the proposed fix."""
    
    code_diff = "\n".join([
        f"=== {filename} ===\n{content[:2000]}"
        for filename, content in fix.files_changed.items()
    ])
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system="""You are a strict code reviewer. Your job is to find problems with proposed fixes.
Be adversarial — assume the fix might be wrong. Look for:
- Bugs introduced by the fix
- Edge cases not handled
- Security issues
- Performance regressions
- Tests that don't actually test the bug
Be honest — if the fix looks good, say so.""",
        messages=[{
            "role": "user",
            "content": f"""Review this fix for bug: {issue.title}

Root cause: {fix.hypothesis}

Changed code:
{code_diff}

Test:
{fix.test_code}

VERDICT: APPROVE or REQUEST_CHANGES
ISSUES_FOUND: [list any problems, or 'None']
RISK_LEVEL: low|medium|high
REVIEW_NOTES: [detailed review]"""
        }]
    )
    
    text = response.content[0].text
    
    verdict_match = re.search(r'VERDICT:\s*(APPROVE|REQUEST_CHANGES)', text)
    risk_match = re.search(r'RISK_LEVEL:\s*(\w+)', text)
    
    return {
        "approved": verdict_match and verdict_match.group(1) == "APPROVE",
        "verdict": verdict_match.group(1) if verdict_match else "REQUEST_CHANGES",
        "risk_level": risk_match.group(1) if risk_match else "medium",
        "review": text
    }

# ─── Main Pipeline ────────────────────────────────────────────────────────────

async def process_bug_issue(issue_number: int, auto_merge: bool = False):
    """Full pipeline: issue → analysis → fix → test → PR → review → (merge)."""
    
    repo = gh.get_repo(TARGET_REPO)
    issue_obj = repo.get_issue(issue_number)
    
    issue = BugReport(
        issue_number=issue_number,
        title=issue_obj.title,
        body=issue_obj.body or "",
        labels=[l.name for l in issue_obj.labels],
        author=issue_obj.user.login
    )
    
    print(f"\n{'='*60}")
    print(f"Processing issue #{issue_number}: {issue.title}")
    print(f"{'='*60}\n")
    
    # Step 1: Analyze
    print("Step 1: Analyzing bug report...")
    repo_structure = get_repo_structure(repo)
    analysis = analyze_bug_report(issue, repo_structure)
    print(f"  Bug type: {analysis.bug_type}")
    print(f"  Affected files: {analysis.affected_files}")
    print(f"  Hypotheses: {len(analysis.root_cause_hypotheses)}")
    
    # Step 2: Read code
    print("\nStep 2: Reading relevant code...")
    code = read_relevant_code(repo, analysis.affected_files)
    print(f"  Read {len(code)} files")
    
    # Step 3: Generate fix (try each hypothesis if tests fail)
    fix = None
    test_results = None
    
    for hypothesis_idx, hypothesis in enumerate(analysis.root_cause_hypotheses):
        print(f"\nStep 3: Generating fix for hypothesis {hypothesis_idx+1}: {hypothesis[:60]}...")
        
        fix = generate_fix(analysis, code, hypothesis_idx)
        print(f"  Confidence: {fix.confidence:.0%}")
        
        # Step 4: Test
        print("Step 4: Testing fix in sandbox...")
        test_results = run_tests_in_sandbox(fix, code)
        
        if test_results["passed"]:
            print("  ✅ Tests pass!")
            break
        else:
            print(f"  ❌ Tests failed: {test_results['stderr'][:100]}")
            if hypothesis_idx < len(analysis.root_cause_hypotheses) - 1:
                print("  Trying next hypothesis...")
    
    if not test_results or not test_results["passed"]:
        print("\n❌ Could not find a working fix. Marking issue for human review.")
        issue_obj.create_comment(
            "🤖 Automated fix attempted but tests failed. "
            "This issue needs human attention.\n\n"
            f"Hypotheses tried: {chr(10).join(analysis.root_cause_hypotheses)}"
        )
        return
    
    # Step 5: Code review
    print("\nStep 5: Code review by adversarial agent...")
    review = review_pr(fix, issue)
    print(f"  Review verdict: {review['verdict']}")
    print(f"  Risk level: {review['risk_level']}")
    
    if not review["approved"]:
        print("  ❌ Code review rejected the fix. Manual review needed.")
        issue_obj.create_comment(
            f"🤖 Automated fix generated but rejected by code review:\n{review['review'][:500]}"
        )
        return
    
    # Step 6: Create PR
    print("\nStep 6: Creating PR...")
    pr_url = create_fix_pr(repo, issue, fix, test_results)
    print(f"  ✅ PR created: {pr_url}")
    
    # Step 7: HITL (unless auto-merge enabled)
    if auto_merge:
        print("\nStep 7: Auto-merging PR...")
        # Find the PR and merge it
        for pr in repo.get_pulls(state='open'):
            if f"issue-{issue_number}" in pr.head.ref:
                pr.merge(merge_method="squash", 
                        commit_title=f"fix: {issue.title}")
                print("  ✅ PR merged!")
                break
    else:
        print("\nStep 7: PR created. Waiting for human approval before merging.")
        print(f"  Review and merge here: {pr_url}")

# ─── Entry Point ─────────────────────────────────────────────────────────────

if __name__ == "__main__":
    import asyncio
    
    # Process a specific issue
    issue_number = int(input("Enter GitHub issue number to fix: "))
    asyncio.run(process_bug_issue(issue_number, auto_merge=False))
```

---

## What to Use This On

1. Build a simple Python library with intentional bugs
2. Create GitHub Issues describing the bugs
3. Run the agent to fix them
4. Review the PRs to learn what the agent gets right vs. wrong

---

## Current Limitations (And Why They Matter)

Understanding limitations is part of mastery:

1. **No execution environment for reproduction** — the agent can't actually run the buggy code to reproduce the issue. It reasons about the bug from code reading alone.
2. **Limited to small files** — files > 3000 tokens get truncated. Real codebases have large files.
3. **No dependency understanding** — the agent doesn't execute `pip install` or understand virtual environments
4. **Test quality varies** — the agent-written tests sometimes test the wrong thing
5. **No architectural understanding** — the agent doesn't understand the design intent, only the code

These limitations define the current research frontier in code agents. Each one is an active research problem.

---

## Extension Challenges

1. **Add a test runner that actually imports the project** — run pytest with the project installed, not just standalone
2. **Add codebase indexing** — embed all files in a vector DB and retrieve only the most relevant ones for any given bug
3. **Add change impact analysis** — before merging, check if the fix breaks any other tests in the repo
4. **Add a hallucination detector** — sometimes the agent invents code that doesn't exist. Add a checker.
5. **Build this into AgentPlane** — wire this as a skill that triggers on GitHub webhook events

---

## What You Learned

Completing this capstone means you can:
- Build a multi-step autonomous agent pipeline for a real-world task
- Combine multiple reasoning strategies (analysis + ToT-style hypothesis generation + testing)
- Wire agents to external systems (GitHub API, subprocess sandbox)
- Implement proper HITL for high-stakes operations
- Understand the current limitations of code agents — and therefore where the opportunities are

---

*Prev: [[CAP_02_ENTERPRISE_AGENT_MESH]] | Back to: [[../00_MASTERY_ROADMAP]]*
