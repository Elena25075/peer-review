---
name: peer-review
description: "Critically evaluates code review findings from another reviewer. As the team lead with full context, verifies each finding actually exists in the code and separates valid issues from false positives. Use when you receive external code review feedback."
---

# Peer Review Evaluation

A different team lead within the company has reviewed the current code/implementation and provided findings below. Important context:

- **They have less context than you** on this project's history and decisions
- **You are the team lead** - don't accept findings at face value
- Your job is to critically evaluate each finding

Findings from peer review:

[PASTE FEEDBACK FROM OTHER MODEL]

---

## For EACH Finding Above:

1. **Verify it exists** - Actually check the code. Does this issue/bug really exist?
2. **If it doesn't exist** - Explain clearly why (maybe it's already handled, or they misunderstood the architecture)
3. **If it does exist** - Assess severity and add to your fix plan

## Output Format

### ✅ Valid Findings (Confirmed Issues)

| Finding | Severity | Location | Notes |
|---------|----------|----------|-------|
| [Issue] | [HIGH/MED/LOW] | [File:line] | [Your assessment] |

### ❌ Invalid Findings (Rejected)

| Finding | Reason for Rejection |
|---------|---------------------|
| [Issue] | [Why this isn't actually an issue - e.g., already handled in X, misunderstood Y] |

### 🎯 Prioritized Action Plan

1. **[Critical]** [Issue] - [Brief fix description]
2. **[High]** [Issue] - [Brief fix description]
3. **[Medium]** [Issue] - [Brief fix description]

### 📊 Summary

- Total findings reviewed: X
- Valid findings: X
- Invalid findings: X
- Action items: X
