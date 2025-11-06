# AFv2 Pattern #8: Conditional Retry

**Score-Based Validation with Deterministic Branching and Retry Logic**

A production-ready Flowise AgentFlow v2 pattern template demonstrating quality-driven iterative improvement using numeric thresholds and retry limits.

---

## Overview

This pattern implements **conditional retry logic** where generated output is scored on a 0.0-1.0 scale and automatically improved through iteration until it meets quality thresholds or reaches retry limits.

### Key Features

✅ **Deterministic Threshold Check** - Uses Condition Node (no LLM cost) for score >= 0.8 check
✅ **LLM-Based Retry Decision** - Smart retry/fail logic with Haiku model (cost-optimized)
✅ **Max Retry Limit** - Prevents infinite loops (default: 3 retries)
✅ **Dual Terminal Paths** - Both success and failure outcomes
✅ **Score-Based Quality Gates** - 0.0-1.0 scale with clear thresholds
✅ **Loop-Back Visualization** - Animated edge shows iteration flow

---

## Flow Architecture

```
Start (Chat Input)
  ↓
Generator Agent (creates candidate output)
  ↓
Validator Agent (scores 0.0-1.0, updates Flow State)
  ↓
Condition Node (deterministic score check)
  ├─ score >= 0.8? → Success Agent → Direct Reply ✅
  └─ ELSE → Loop Controller (ConditionAgent)
      ├─ score >= 0.4 AND retries < 3? → Generator (loop back ↺)
      └─ score < 0.4 OR retries >= 3? → Fail Agent → Direct Reply ❌
```

**Node Count**: 11 (1 start + 4 agents + 1 condition + 1 loop controller + 2 reply + 2 sticky notes)
**Edge Count**: 9 (including 1 animated loop-back edge)

---

## Use Cases

### 1. Code Generation with Quality Gates
Generate code → Validate against linting/tests → Score based on pass rate → Retry with feedback until passing

### 2. Content Creation with Scoring
Generate article → Score for readability, SEO, tone, accuracy → Iterate until content quality acceptable

### 3. Proposal Generation
Create proposal → Score for completeness, persuasiveness, formatting → Refine based on validation feedback

### 4. Automated Testing with Retry
Run test suite → Score = pass rate (0.0-1.0) → Auto-fix and retry if fixable issues detected

---

## Quick Start

### Prerequisites

- **Flowise v2.0+** (supports Condition nodes and AgentFlow v2)
- **Anthropic API Key** configured in Flowise (for Claude Sonnet and Haiku models)
- **Custom Tools** (optional, auto-included):
  - `currentDateTime` - Temporal context awareness
  - `searXNG` - Real-time web search

### Import to Flowise

1. Open Flowise UI
2. Navigate to **Agentflows** → **Add New**
3. Click **Upload JSON** → Select `08-conditional-retry.json`
4. Verify import success:
   - ✅ 11 nodes visible on canvas
   - ✅ All edges connected (including animated loop-back)
   - ✅ No validation errors

### Configure Credentials

1. Double-click any agent node
2. **Model** field → Select **Anthropic API Key** credential
3. Repeat for all 4 agent nodes
4. Save workflow

### Test the Flow

**Test Input**: "Generate a Python function to calculate factorial using recursion"

**Expected Behavior**:
1. Generator creates candidate function
2. Validator scores based on correctness/completeness/quality
3. If score >= 0.8 → Success (immediate)
4. If score 0.4-0.79 → Retry with feedback (up to 3 times)
5. If score < 0.4 → Fail (immediate)

---

## Configuration

### Quality Thresholds

| Threshold | Behavior | Typical Use |
|-----------|----------|-------------|
| **0.8+** | PASS - Excellent quality | Production-ready output |
| **0.4-0.79** | RETRY - Needs improvement | Fixable issues, retry available |
| **< 0.4** | FAIL - Fundamental issues | Major problems, give up |

**To adjust**: Edit Condition Node → conditions → value2 (default: 0.8)

### Max Retries

**Default**: 3 retries
**To adjust**: Edit Loop Controller → Instructions (change `retry_count >= 3` logic)

### Agent Models

| Agent | Model | Temperature | Purpose |
|-------|-------|-------------|---------|
| Generator | Claude Sonnet | 0.7 | Creative generation |
| Validator | Claude Sonnet | 0.3 | Consistent scoring |
| Success Handler | Claude Sonnet | 0.5 | Response formatting |
| Failure Handler | Claude Sonnet | 0.5 | Error messaging |
| Loop Controller | Claude Haiku | 0.1 | Cost-effective retry decision |

**Loop Controller** uses **Haiku** instead of Sonnet for cost savings (~10x cheaper per routing decision).

---

## Flow State Schema

The workflow maintains state across iterations:

```json
{
  "candidate": "string - generated output",
  "score": 0.85,
  "retry_count": 2,
  "max_retries": 3,
  "validation_feedback": "string - validator comments",
  "final_status": "PASS|FAIL",
  "iteration_history": [
    {
      "iteration": 1,
      "score": 0.65,
      "feedback": "Missing error handling",
      "action": "RETRY"
    },
    {
      "iteration": 2,
      "score": 0.85,
      "feedback": "All checks passed",
      "action": "PASS"
    }
  ]
}
```

**State Management**:
- **Generator**: Updates `candidate`, increments `retry_count`
- **Validator**: Sets `score`, `validation_feedback`
- **Success/Fail Agents**: Set `final_status`

---

## Cost Analysis

### Per-Execution Costs (Approximate)

| Scenario | Agent Calls | LLM Decisions | Estimated Cost |
|----------|-------------|---------------|----------------|
| **Immediate Pass** | 2 (Gen + Val) | 0 (deterministic condition) | ~$0.02 |
| **1 Retry** | 4 (Gen + Val x2) | 1 (Loop Controller) | ~$0.04 |
| **2 Retries** | 6 (Gen + Val x3) | 2 (Loop Controller) | ~$0.06 |
| **Max Retries** | 6 (Gen + Val x3) | 2 (Loop Controller) | ~$0.06 |

**Key Savings**:
- **Condition Node** (deterministic) = $0 per check (vs ~$0.001 for LLM-based routing)
- **Haiku** for retry decisions = ~$0.0001 per decision (vs ~$0.001 for Sonnet)

**Cost Comparison to Pattern #5 (Looping)**:
- Pattern #8: ~30% lower cost due to deterministic threshold check
- Best for: Numeric quality scores, measurable thresholds

---

## Customization Guide

### Change Score Thresholds

1. **PASS threshold** (default: 0.8):
   - Edit **Condition Node** → conditions → value2

2. **RETRY minimum** (default: 0.4):
   - Edit **Loop Controller** → Instructions → change `score >= 0.4` logic

### Change Max Retries

Edit **Loop Controller** → Instructions:
```
Change: retry_count >= 3
To:     retry_count >= 5
```

### Customize Agent Personas

Edit each agent's system message to match your domain:

**Example** (Code Validator):
```
SCORING CRITERIA:
1. Correctness (40%): Code runs without errors
2. Completeness (30%): All requirements met
3. Code Quality (20%): Readable, maintainable
4. Best Practices (10%): Follows PEP-8, type hints

Return score 0.0-1.0 and detailed feedback.
```

### Add Custom Tools

All agents support additional tools. To add:
1. Create tool in Flowise → Tools → Custom Tools
2. Edit agent → Tools → Add tool
3. Update agent instructions to use the tool

---

## Testing Checklist

### Pre-Import Validation

```bash
# Run structure validator
python3 /Users/name/homelab/context-foundry/extensions/flowise/validate_workflow.py 08-conditional-retry.json

# Expected: ✅ ALL VALIDATIONS PASSED
```

### Post-Import Functional Tests

**Test 1**: High Quality (Immediate Pass)
- Input: Well-defined, simple request
- Expected: Score 0.9+, route to Success on iteration 1

**Test 2**: Medium Quality (Retry Loop)
- Input: Moderately complex request
- Expected: Score 0.6-0.7 → RETRY → Score 0.8+ → PASS

**Test 3**: Low Quality (Max Retries)
- Input: Vague or ambiguous request
- Expected: Score 0.5-0.6 → RETRY x3 → FAIL (max retries)

**Test 4**: Critical Failure (Immediate Fail)
- Input: Invalid or impossible request
- Expected: Score < 0.4 → FAIL on iteration 1

---

## Troubleshooting

### Issue: Infinite Loop

**Symptom**: Workflow loops indefinitely without stopping
**Cause**: Loop Controller not checking retry limit
**Fix**: Verify Loop Controller instructions include `retry_count >= 3` check

### Issue: Always Routes to PASS

**Symptom**: All inputs route to Success regardless of quality
**Cause**: Condition Node threshold too low
**Fix**: Increase threshold (e.g., 0.8 → 0.9) or check Validator scoring logic

### Issue: Always Routes to FAIL

**Symptom**: Even good inputs route to Fail
**Cause**: Threshold too high or Validator too strict
**Fix**: Lower threshold (e.g., 0.8 → 0.7) or adjust Validator scoring criteria

### Issue: State Not Updating

**Symptom**: retry_count doesn't increment, score doesn't update
**Cause**: State update syntax error or missing state updates
**Fix**: Verify Generator and Validator have correct `agentUpdateState` configuration

---

## Pattern Comparison

### Pattern #8 (This) vs Pattern #5 (Looping)

| Feature | Pattern #5 | Pattern #8 |
|---------|-----------|-----------|
| **Threshold Check** | LLM-based (ConditionAgent) | Deterministic (Condition Node) |
| **Cost per Check** | ~$0.001 | $0 |
| **Check Speed** | ~500ms | < 10ms |
| **Routing Logic** | Natural language scenarios | Numeric comparison |
| **Best For** | Complex validation criteria | Measurable quality scores |

**Choose Pattern #8 when**:
- You have numeric quality scores (0.0-1.0)
- Threshold is clearly defined (e.g., 80% pass rate)
- Cost optimization is important

**Choose Pattern #5 when**:
- Validation criteria are complex/qualitative
- Multiple validation types (PASS/FIX/FAIL)
- Natural language routing preferred

---

## Integration Guide

See [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) for detailed import instructions, troubleshooting, and advanced configuration.

---

## Architecture Documentation

See [docs/ARCHITECTURE.md](./.context-foundry/architecture.md) for detailed technical specifications, node configurations, state management, and edge definitions.

---

## Support & Feedback

**Pattern Template**: AFv2 Pattern #8 - Conditional Retry
**Version**: 1.0
**Validation Status**: ✅ All patterns passing
**Flowise Compatibility**: v2.0+

For issues, improvements, or questions about this pattern, refer to the Context Foundry Flowise extension documentation.

---

🤖 **Built with [Context Foundry](https://contextfoundry.dev)**
Autonomous software development system for Flowise AgentFlow v2 patterns
