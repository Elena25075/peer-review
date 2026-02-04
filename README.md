# Peer Review

Critically evaluates external code review findings as the team lead.

## Usage

```
/peer-review
```

Use when you receive code review feedback from another reviewer (human or AI) and want to validate the findings.

## What It Does

- Verifies each finding actually exists in the code
- Rejects false positives with clear explanations
- Confirms valid issues with severity assessment
- Creates prioritized action plan for real issues

## Why This Matters

External reviewers often have less context about:
- Project history and past decisions
- Architecture choices and their rationale
- Edge cases already handled elsewhere
- Intentional design patterns

This skill ensures you don't waste time "fixing" non-issues.

## Output

- ✅ Valid findings with severity and location
- ❌ Invalid findings with rejection reasons
- 🎯 Prioritized action plan
- 📊 Summary statistics

## Workflow

```
Get external review  →  /peer-review  →  Fix only confirmed issues
```
