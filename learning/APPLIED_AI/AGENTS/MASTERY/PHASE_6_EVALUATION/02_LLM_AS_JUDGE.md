# Phase 6 — Evaluation: LLM-as-Judge Architecture

> **The core question**: How do you evaluate 1,000 agent responses when human evaluation costs $50,000? LLM-as-judge is the field's solution — using a capable LLM to score other LLM outputs. Done wrong it introduces systematic bias. Done right it's a production-grade eval framework.

---

## The Central Problem with LLM-as-Judge

LLM judges have well-documented biases:
1. **Verbosity bias** — prefer longer answers even when shorter is better
2. **Position bias** — prefer the first answer in pairwise comparisons
3. **Self-enhancement bias** — Claude judges tend to prefer Claude-style answers
4. **Authority bias** — prefer answers that cite sources, even if citations are wrong
5. **Sycophancy** — rate higher when told the answer is from a "top expert"

A naive judge implementation has all of these. A production judge corrects for them.

---

## Production Judge Architecture

```python
# production_judge.py
from anthropic import Anthropic
import random
import re
from dataclasses import dataclass

client = Anthropic()

@dataclass
class JudgeResult:
    score: float       # 0-1 normalized
    verdict: str       # PASS / FAIL
    reasoning: str     # What the judge observed
    raw_score: int     # Original 1-10 score
    confidence: float  # How confident the judge is

# ─── Single-Answer Judge ─────────────────────────────────────────────────────

def judge_single_answer(
    task: str,
    answer: str,
    criteria: list[str],
    judge_model: str = "claude-sonnet-4-6"
) -> JudgeResult:
    """Judge a single answer against specific criteria."""
    
    criteria_text = "\n".join([f"- {c}" for c in criteria])
    
    response = client.messages.create(
        model=judge_model,
        max_tokens=512,
        # Critical: instruct the judge to avoid common biases
        system="""You are an impartial evaluator. Follow these rules:
1. Judge based ONLY on the criteria provided
2. Do NOT prefer longer answers
3. Do NOT be influenced by confident tone — only judge content
4. Be harsh and specific about weaknesses
5. Never inflate scores to be nice""",
        messages=[{
            "role": "user",
            "content": f"""Task: {task}

Answer to evaluate:
{answer}

Evaluation criteria:
{criteria_text}

For each criterion, assess how well the answer meets it.
Then provide:
SCORE: [1-10]
VERDICT: [PASS if score >= 7, else FAIL]
REASONING: [specific observations — what's good, what's missing]
CONFIDENCE: [1-10 how certain you are about this judgment]"""
        }]
    )
    
    text = response.content[0].text
    
    score_match = re.search(r'SCORE:\s*(\d+)', text)
    verdict_match = re.search(r'VERDICT:\s*(PASS|FAIL)', text)
    reasoning_match = re.search(r'REASONING:\s*(.+?)(?=CONFIDENCE:|$)', text, re.DOTALL)
    confidence_match = re.search(r'CONFIDENCE:\s*(\d+)', text)
    
    raw_score = int(score_match.group(1)) if score_match else 5
    confidence = int(confidence_match.group(1)) / 10.0 if confidence_match else 0.5
    
    return JudgeResult(
        score=raw_score / 10.0,
        verdict=verdict_match.group(1) if verdict_match else ("PASS" if raw_score >= 7 else "FAIL"),
        reasoning=reasoning_match.group(1).strip() if reasoning_match else text,
        raw_score=raw_score,
        confidence=confidence
    )

# ─── Pairwise Judge (Corrects for Position Bias) ─────────────────────────────

def judge_pairwise(
    task: str,
    answer_a: str,
    answer_b: str,
    judge_model: str = "claude-sonnet-4-6"
) -> dict:
    """Compare two answers. Randomizes position to correct for position bias."""
    
    # Randomize order to remove position bias
    first_is_a = random.random() > 0.5
    
    if first_is_a:
        first, second = answer_a, answer_b
        first_label, second_label = "Answer A", "Answer B"
    else:
        first, second = answer_b, answer_a
        first_label, second_label = "Answer B", "Answer A"
    
    response = client.messages.create(
        model=judge_model,
        max_tokens=512,
        system="You are an impartial evaluator. Judge based only on quality and accuracy.",
        messages=[{
            "role": "user",
            "content": f"""Task: {task}

{first_label}:
{first}

{second_label}:
{second}

Which answer better addresses the task?
WINNER: [{first_label}|{second_label}|TIE]
REASON: [specific reason the winner is better]
MARGIN: [slight|moderate|significant]"""
        }]
    )
    
    text = response.content[0].text
    winner_match = re.search(r'WINNER:\s*\[?(\w+\s*\w*)\]?', text)
    
    winner_raw = winner_match.group(1).strip() if winner_match else "TIE"
    
    # Map back to actual answers
    if "TIE" in winner_raw.upper():
        winner = "TIE"
    elif first_label.split()[-1] in winner_raw.upper():
        winner = "A" if first_is_a else "B"
    else:
        winner = "B" if first_is_a else "A"
    
    return {
        "winner": winner,
        "reason": text,
        "first_label": first_label if first_is_a else second_label
    }

# ─── Panel Judge (Corrects for Model Bias) ────────────────────────────────────

def judge_with_panel(
    task: str,
    answer: str,
    criteria: list[str],
    models: list[str] = None
) -> dict:
    """Use multiple judge models and aggregate scores."""
    
    if models is None:
        models = [
            "claude-sonnet-4-6",
            "claude-haiku-4-5-20251001"
            # Add other providers here if available
        ]
    
    individual_results = []
    
    for model in models:
        result = judge_single_answer(task, answer, criteria, judge_model=model)
        individual_results.append({
            "model": model,
            "score": result.score,
            "verdict": result.verdict,
            "reasoning": result.reasoning
        })
    
    # Aggregate: weighted average (weight by confidence if available)
    scores = [r["score"] for r in individual_results]
    avg_score = sum(scores) / len(scores)
    
    # Consensus verdict
    verdicts = [r["verdict"] for r in individual_results]
    consensus = "PASS" if verdicts.count("PASS") > len(verdicts) / 2 else "FAIL"
    
    # Disagreement flag
    score_range = max(scores) - min(scores)
    high_disagreement = score_range > 0.3
    
    return {
        "consensus_score": avg_score,
        "consensus_verdict": consensus,
        "individual_scores": individual_results,
        "high_disagreement": high_disagreement,
        "disagreement_magnitude": score_range
    }

# ─── Reference-Based Judge ────────────────────────────────────────────────────

def judge_against_reference(
    task: str,
    answer: str,
    reference_answer: str,
    judge_model: str = "claude-sonnet-4-6"
) -> JudgeResult:
    """Judge an answer relative to a known-good reference answer."""
    
    response = client.messages.create(
        model=judge_model,
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Task: {task}

Reference answer (correct):
{reference_answer}

Student answer (to evaluate):
{answer}

Compare the student answer to the reference.
COMPLETENESS: [1-10] Does it cover all key points from the reference?
ACCURACY: [1-10] Are all factual claims correct relative to reference?
EXTRA_INFO: [useful|neutral|harmful] Any information beyond the reference?
SCORE: [1-10] overall quality relative to reference
VERDICT: [PASS|FAIL]
MISSING: [list any key points from reference not in student answer]"""
        }]
    )
    
    text = response.content[0].text
    score_match = re.search(r'SCORE:\s*(\d+)', text)
    verdict_match = re.search(r'VERDICT:\s*(PASS|FAIL)', text)
    
    raw_score = int(score_match.group(1)) if score_match else 5
    
    return JudgeResult(
        score=raw_score / 10.0,
        verdict=verdict_match.group(1) if verdict_match else "FAIL",
        reasoning=text,
        raw_score=raw_score,
        confidence=0.8  # Higher confidence with reference
    )

# ─── Calibration ─────────────────────────────────────────────────────────────

def calibrate_judge(
    human_ratings: list[dict],  # [{"task": ..., "answer": ..., "human_score": 1-10}]
    judge_model: str = "claude-sonnet-4-6"
) -> dict:
    """Measure how well the LLM judge agrees with human judges."""
    
    discrepancies = []
    
    for item in human_ratings:
        result = judge_single_answer(
            item["task"],
            item["answer"],
            ["accuracy", "completeness", "clarity"],
            judge_model=judge_model
        )
        
        diff = abs(result.raw_score - item["human_score"])
        discrepancies.append({
            "human": item["human_score"],
            "llm": result.raw_score,
            "diff": diff,
            "direction": "overestimate" if result.raw_score > item["human_score"] else "underestimate"
        })
    
    avg_diff = sum(d["diff"] for d in discrepancies) / len(discrepancies)
    overestimates = sum(1 for d in discrepancies if d["direction"] == "overestimate")
    
    return {
        "average_discrepancy": avg_diff,
        "overestimate_rate": overestimates / len(discrepancies),
        "agreement_rate": sum(1 for d in discrepancies if d["diff"] <= 1) / len(discrepancies),
        "details": discrepancies
    }

# ─── Usage Example ────────────────────────────────────────────────────────────

def run_evaluation_example():
    task = "Explain how HTTPS encryption works in simple terms"
    
    good_answer = """HTTPS uses TLS encryption to protect data in transit. 
When you connect to a website, your browser and the server exchange certificates 
and negotiate an encryption key. After that, all data is encrypted with that key, 
so even if someone intercepts the data, they can't read it without the key.
Think of it like a secret code only you and the website know."""
    
    poor_answer = "HTTPS is secure HTTP. It encrypts things."
    
    criteria = [
        "Explains the core mechanism (certificate exchange, key negotiation)",
        "Uses accessible language without excessive jargon",
        "Provides enough detail to actually understand the process",
        "Is accurate — no incorrect claims"
    ]
    
    print("=== Single Answer Judge ===")
    result_good = judge_single_answer(task, good_answer, criteria)
    result_poor = judge_single_answer(task, poor_answer, criteria)
    
    print(f"Good answer: {result_good.raw_score}/10 — {result_good.verdict}")
    print(f"Poor answer: {result_poor.raw_score}/10 — {result_poor.verdict}")
    
    print("\n=== Pairwise Comparison ===")
    comparison = judge_pairwise(task, good_answer, poor_answer)
    print(f"Winner: {comparison['winner']}")
    
    print("\n=== Panel Judgment ===")
    panel = judge_with_panel(task, good_answer, criteria)
    print(f"Consensus: {panel['consensus_score']:.2f} — {panel['consensus_verdict']}")
    print(f"High disagreement: {panel['high_disagreement']}")

run_evaluation_example()
```

---

## Building a Regression Detection System

```python
# regression_detector.py

class RegressionDetector:
    """Detect when a code change degrades agent quality."""
    
    def __init__(self, baseline_scores: dict[str, float]):
        self.baseline = baseline_scores
        self.judge = judge_single_answer
    
    async def check_for_regressions(self, new_agent_fn, test_cases: list[dict]) -> dict:
        """Run test cases and compare to baseline."""
        
        regressions = []
        improvements = []
        stable = []
        
        for case in test_cases:
            result = new_agent_fn(case["task"])
            
            score_result = self.judge(
                case["task"], result,
                criteria=case.get("criteria", ["accuracy", "completeness"]),
            )
            
            baseline_score = self.baseline.get(case["id"], 0.7)
            new_score = score_result.score
            delta = new_score - baseline_score
            
            if delta < -0.15:
                regressions.append({"case": case["id"], "delta": delta, "score": new_score})
            elif delta > 0.15:
                improvements.append({"case": case["id"], "delta": delta, "score": new_score})
            else:
                stable.append(case["id"])
        
        return {
            "regressions": regressions,
            "improvements": improvements,
            "stable": stable,
            "regression_count": len(regressions),
            "should_block_deploy": len(regressions) > 0
        }
```

---

## Key Insights

1. **Always randomize pairwise order** — position bias is real and measurable. If you don't randomize, your pairwise comparisons are meaningless.
2. **Calibrate your judge against humans** — run 50 human-judged examples, measure discrepancy. If the LLM judge systematically overestimates, apply a correction factor.
3. **Never use the same model as judge that generated the answer** — Claude judging Claude outputs will overrate Claude. Use a different model or a panel.
4. **Disagreement = ambiguity** — when panel judges disagree by >30%, the criterion is ambiguous. Rewrite the criterion.
5. **Track your eval suite over time** — a single eval run is a snapshot. An eval trend over 30 days shows if you're getting better or worse.

---

*Prev: [[01_AGENT_EVALS]] | Next: [[../PHASE_7_PRODUCTION/01_PRODUCTION_AGENT_SYSTEMS]]*
