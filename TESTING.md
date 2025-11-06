# Pattern #8: Conditional Retry - Testing Guide

**Pattern:** Conditional Retry (Condition Node + Loop)
**Version:** 1.0
**Last Updated:** 2025-11-05
**Repository:** https://github.com/snedea/afv2-pattern-08-retry

---

## 🎯 Overview

This guide provides comprehensive test cases for the **Conditional Retry** pattern, which demonstrates:
- **Condition Node** for deterministic threshold checks (no LLM cost)
- **Condition Agent** for intelligent retry decision-making (Haiku model for cost optimization)
- Loop-back edge for retry iterations
- Max retry limit enforcement (prevents infinite loops)
- Dual terminal paths (Success vs Fail Direct Reply nodes)

---

## 🏗️ Pattern Architecture

**Flow:** Start → Generator → Validator → Condition Node (score check) → [PASS → Success Agent → Direct Reply | RETRY → Retry Controller → loop back to Generator | FAIL → Fail Agent → Direct Reply]

**Key Components:**
- **Generator Agent:** Creates output based on requirements
- **Validator Agent:** Scores output quality (0.0-1.0 scale)
- **Condition Node:** Deterministic check (score ≥ 0.85 → PASS, else → RETRY/FAIL)
- **Retry Controller (Condition Agent):** Decides retry strategy or fail (uses Haiku model)
- **Success Agent:** Formats successful output
- **Fail Agent:** Formats failure message with retry history
- **2x Direct Reply:** Terminal nodes for success and failure paths

**Nodes:** 11 total (1 Start, 4 Agents, 1 Condition Node, 1 Condition Agent, 2 Direct Reply, 3 Sticky Notes)
**Edges:** 9 connections (1 animated loop-back)

---

## 📋 Test Case Matrix

| Test ID | Scenario | Expected Path | Retries | Duration |
|---------|----------|---------------|---------|----------|
| TC-8.1 | High-quality input (pass first try) | PASS → Success | 0 | ~20-30s |
| TC-8.2 | Medium-quality input (retry then pass) | RETRY → PASS | 1-2 | ~40-60s |
| TC-8.3 | Low-quality input (max retries fail) | RETRY → FAIL | 3 | ~60-90s |

---

## 🧪 Test Case Details

### Test Case TC-8.1: Pass First Try (High Quality)

**Objective:** Validate Condition Node routes to SUCCESS path when score ≥ 0.85

#### Prerequisites
- ✅ Flowise instance running
- ✅ Pattern imported: `08-conditional-retry.json`
- ✅ Anthropic API key configured for all agents
- ✅ Models verified:
  - Generator/Validator/Success/Fail: `claude-sonnet-4-5-20250929`
  - Retry Controller: `claude-3-5-haiku-20241022` (cost optimization)

#### Import Steps
1. Open Flowise UI → **Agentflows** → **Add New**
2. Click **"Load Agentflow"**
3. Select `08-conditional-retry.json`
4. Verify 11 nodes load correctly:
   - 1 Start node
   - 4 Agent nodes: Generator, Validator, Success Handler, Failure Handler
   - 1 Condition Node: "Status Check" (orange)
   - 1 Condition Agent: "Retry Controller" (pink)
   - 2 Direct Reply nodes: Success and Fail terminals
   - 3 Sticky Notes
5. **Verify Direct Reply connections** (previously orphaned):
   - Success Handler → Direct Reply (Success) edge visible ✅
   - Failure Handler → Direct Reply (Fail) edge visible ✅
6. Click **"Save Agentflow"**

#### Configuration

**Condition Node (Status Check):**
- **Scenario 0 (PASS):**
  - Variable: `{{ $flow.state.validation.score }}`
  - Operator: `larger` (≥)
  - Value: `0.85`
  - Type: `number`

**Retry Controller:**
- Model: `claude-3-5-haiku-20241022` (90% cheaper than Sonnet)
- Temperature: 0.1 (deterministic retry logic)

#### Test Input
```
Generate a professional email to a client apologizing for a delayed shipment and offering a 10% discount.
```

#### Expected Output

**Generator Output:**
```
Subject: Apology for Delayed Shipment - 10% Discount Included

Dear [Client Name],

I sincerely apologize for the delay in shipping your recent order #[ORDER_ID].
We understand how frustrating this must be, and we take full responsibility.

To make this right, we're offering you a 10% discount on your current order,
which will be automatically applied. Your shipment is now scheduled to arrive
by [DATE].

Thank you for your patience and continued trust in our service.

Best regards,
[Your Name]
Customer Service Team
```

**Validator Output:**
```json
{
  "score": 0.92,
  "reasoning": "Professional tone, clear apology, specific compensation, includes timeline. Exceeds quality threshold."
}
```

**Condition Node Decision:**
- Input: `score = 0.92`
- Check: `0.92 >= 0.85` → **TRUE**
- Route: Scenario 0 (PASS)

**Success Agent Output:**
```
✅ Validation Successful

Your professional email has been generated and validated.

Quality Score: 0.92 / 1.00
Status: PASS (first attempt)
Retries: 0

[Email content formatted for delivery]
```

#### Validation Checklist
- [ ] Generator creates well-formatted email (professional tone, apology, discount, timeline)
- [ ] Validator scores ≥ 0.85 (e.g., 0.88, 0.92, 0.95)
- [ ] Condition Node routes to Scenario 0 (PASS) - orange edge lights up
- [ ] Success Agent executes (not Retry Controller)
- [ ] Direct Reply (Success) fires - displays green success message
- [ ] Retry count = 0 (no loops)
- [ ] No loop-back edge triggered (Generator doesn't run twice)
- [ ] Execution time < 30 seconds
- [ ] Workflow terminates cleanly (no orphaned nodes)

#### Common Issues & Debugging

**Issue:** Condition Node always takes ELSE path despite high score

**Root Cause:** Condition expression syntax error

**Fix:**
1. Click Condition Node ("Status Check")
2. Check Scenario 0 condition:
   - Variable: `{{ $flow.state.validation.score }}`
   - Operator: `larger` (not "equal")
   - Value: `0.85` (number type, not string)
3. Verify Validator agent sets state: `validation.score = 0.92`

---

**Issue:** Direct Reply (Success) node appears orphaned (no edge)

**Root Cause:** Missing `targetHandle` in edge definition (FIXED in v1.1)

**Fix:**
- Re-import latest `08-conditional-retry.json` from repo
- Edge should show: Success Handler → Direct Reply (Success) with "complete" label

---

### Test Case TC-8.2: Retry Success (Medium Quality)

**Objective:** Validate loop-back retry mechanism improves output over iterations

#### Test Input
```
Write a quick email saying the shipment is late.
```

#### Expected Output - Iteration 1

**Generator Output (Attempt 1):**
```
Hi, your order is late. Sorry.
```

**Validator Output:**
```json
{
  "score": 0.60,
  "reasoning": "Too brief, unprofessional tone, no details, no compensation offer."
}
```

**Condition Node Decision:**
- Input: `score = 0.60`
- Check: `0.60 >= 0.85` → **FALSE**
- Route: Scenario 1 (ELSE → RETRY/FAIL check)

**Retry Controller Decision:**
```json
{
  "action": "RETRY",
  "retry_count": 1,
  "feedback": "Add professional tone, include apology details, offer specific compensation, provide timeline",
  "strategy": "Enhance content with missing elements"
}
```

**Loop-back edge fires:** Retry Controller → Generator (animated edge visible)

#### Expected Output - Iteration 2

**Generator Output (Attempt 2):**
```
Subject: Apology for Shipment Delay

Dear Valued Customer,

We sincerely apologize for the delay in your recent shipment. We understand
this is inconvenient and are working to resolve it immediately.

As compensation, we're offering a 10% discount on your order. Your package
will arrive by Friday.

Thank you for your patience.

Best regards,
Customer Service
```

**Validator Output:**
```json
{
  "score": 0.88,
  "reasoning": "Professional tone, clear apology, compensation offered, timeline provided. Meets quality threshold."
}
```

**Condition Node Decision:**
- Input: `score = 0.88`
- Check: `0.88 >= 0.85` → **TRUE**
- Route: Scenario 0 (PASS)

**Success Agent Output:**
```
✅ Validation Successful (after improvement)

Quality Score: 0.88 / 1.00
Status: PASS
Retries: 1

Improvement: 0.60 → 0.88 (+0.28)

Retry History:
- Attempt 1 (0.60): Too brief, unprofessional
- Attempt 2 (0.88): Enhanced with professional tone, details, compensation

[Final email content]
```

#### Validation Checklist
- [ ] Generator runs **2 times** (attempt 1 + retry)
- [ ] Validator scores improve: Attempt 1 (0.55-0.70) → Attempt 2 (0.85-0.95)
- [ ] Loop-back edge triggers exactly **1 time** (animated edge visible during retry)
- [ ] Retry Controller provides specific feedback (not generic)
- [ ] Retry counter increments: 0 → 1
- [ ] Second attempt incorporates feedback
- [ ] Success path eventually reached (not stuck in retry loop)
- [ ] Direct Reply (Success) fires after retry succeeds
- [ ] Execution time 40-60 seconds (2 generations)
- [ ] Retry history included in final output

---

### Test Case TC-8.3: Max Retries Failure (Low Quality)

**Objective:** Validate max retry limit prevents infinite loops

#### Test Input
```
email late
```

**Note:** Intentionally minimal/ambiguous input to force multiple retries

#### Expected Output - Iteration 1

**Generator:** `"Order delayed, sorry."`
**Validator:** Score = 0.40 (too brief)
**Retry Controller:** RETRY (attempt 1/3)

#### Expected Output - Iteration 2

**Generator:** `"Your shipment is delayed. We apologize."`
**Validator:** Score = 0.55 (still insufficient detail)
**Retry Controller:** RETRY (attempt 2/3)

#### Expected Output - Iteration 3

**Generator:** `"Dear Customer, we apologize for delay. Order coming soon."`
**Validator:** Score = 0.70 (better but still < 0.85)
**Retry Controller:** **FAIL** (attempt 3/3, max retries exhausted)

**Condition Agent Routes to Fail Path:**
```json
{
  "action": "FAIL",
  "retry_count": 3,
  "reason": "Maximum retries exhausted (3/3). Unable to achieve quality threshold 0.85.",
  "final_score": 0.70
}
```

**Fail Agent Output:**
```
❌ Validation Failed After Max Retries

Final Quality Score: 0.70 / 1.00 (threshold: 0.85)
Status: FAIL
Retries: 3 (maximum exhausted)

Retry History:
1. Attempt 1 (0.40): Too brief, no professionalism
   → Feedback: Add formal tone, details, compensation
2. Attempt 2 (0.55): Some improvement, still lacking specifics
   → Feedback: Include timeline, enhance apology
3. Attempt 3 (0.70): Better but insufficient detail
   → Max retries reached

Recommendation: Provide more detailed input requirements or manually refine the output.
```

**Direct Reply (Fail) fires** - workflow terminates on failure path

#### Validation Checklist
- [ ] Generator runs exactly **4 times** (initial + 3 retries, NOT MORE)
- [ ] Retry loop executes 3 times (not 2, not 4, not infinite)
- [ ] Retry counter increments correctly: 0 → 1 → 2 → 3
- [ ] After 3rd retry, Retry Controller routes to FAIL (not retry again)
- [ ] Fail Agent executes (not Success Agent)
- [ ] Direct Reply (Fail) fires - displays red error message
- [ ] Retry history shows all 3 attempts with scores and feedback
- [ ] Execution time 60-90 seconds (4 generations)
- [ ] Workflow terminates cleanly (no infinite loop)
- [ ] **CRITICAL:** NO 4th retry attempt (max 3 enforced)

#### Critical Validation: Infinite Loop Prevention

**This is the most important test for Pattern #8!**

**Failure Condition:** If Generator runs more than 4 times, the pattern has an infinite loop bug.

**Check Execution Log:**
```
✅ Expected:
Generator (Attempt 1) → Score 0.40
Generator (Retry 1)   → Score 0.55
Generator (Retry 2)   → Score 0.70
Generator (Retry 3)   → Score 0.70
[STOP - Max retries]

❌ FAIL:
Generator (Attempt 1) → Score 0.40
Generator (Retry 1)   → Score 0.55
Generator (Retry 2)   → Score 0.70
Generator (Retry 3)   → Score 0.70
Generator (Retry 4)   → [SHOULD NOT HAPPEN]
```

**If infinite loop detected:**
1. Check Retry Controller logic includes: `if retry_count >= 3, return FAIL`
2. Verify Condition Agent has 2 output scenarios: 0 (RETRY) and 1 (FAIL)
3. Check loop-back edge only triggers on scenario 0

---

## 🔍 Advanced Testing Scenarios

### Scenario A: Retry with Score Regression

**Input:** Medium quality that gets worse on retry

**Expected:** System should detect regression and possibly fail faster

### Scenario B: Alternating Scores

**Input:** Scores oscillate (0.70 → 0.80 → 0.75 → 0.82)

**Expected:** Eventually passes or fails after 3 retries

### Scenario C: Cost Analysis

**Objective:** Validate Haiku model usage reduces costs

**Calculation:**
- Sonnet cost: ~$3 per 1M input tokens
- Haiku cost: ~$0.25 per 1M input tokens (90% savings)
- Retry Controller uses Haiku → ~10x cheaper retry decisions

---

## 📊 Test Execution Report Template

```markdown
## Pattern #8 Test Execution Report

**Date:** 2025-11-05
**Tester:** [Your Name]
**Flowise Version:** [e.g., v2.1.0]

### Test Results

| Test Case | Status | Retries | Final Score | Duration | Notes |
|-----------|--------|---------|-------------|----------|-------|
| TC-8.1: Pass first try | ✅ PASS | 0 | 0.91 | 24s | Success path immediately |
| TC-8.2: Retry success | ✅ PASS | 2 | 0.87 | 52s | Improved 0.60 → 0.87 |
| TC-8.3: Max retries fail | ✅ PASS | 3 | 0.72 | 78s | Correctly failed after 3 retries |

### Critical Validation
- [ ] ✅ No infinite loops detected
- [ ] ✅ Max 3 retries enforced
- [ ] ✅ Direct Reply nodes properly connected
- [ ] ✅ Both success and failure paths tested

### Issues Found
- None

### Overall Assessment
✅ **PASS** - Pattern ready for production use
```

---

## 🎯 Success Criteria

Mark testing complete when:
- [ ] TC-8.1 (Pass first try) passes
- [ ] TC-8.2 (Retry success) passes
- [ ] TC-8.3 (Max retries fail) passes
- [ ] **CRITICAL:** No infinite loops (max 4 Generator executions)
- [ ] Both Direct Reply nodes properly connected (not orphaned)
- [ ] Loop-back edge triggers correctly
- [ ] Retry counter increments and max enforced

---

## 🐛 Known Issues

**FIXED in v1.1:**
- ✅ Direct Reply nodes orphaned (missing targetHandle) - **RESOLVED**

**Current Issues:**
- None

Report issues at: https://github.com/snedea/afv2-pattern-08-retry/issues

---

## 📚 Additional Resources

- **Pattern README:** `README.md` in this repository
- **Integration Guide:** `INTEGRATION_GUIDE.md`
- **Full Test Suite:** [Context Foundry TESTING_GUIDE.md](https://github.com/context-foundry/context-foundry/blob/main/extensions/flowise/templates/afv2-patterns/TESTING_GUIDE.md)
- **Flowise Condition Node Docs:** https://docs.flowiseai.com/using-flowise/agentflowv2#condition-node

---

**Version History:**
- **1.1** (2025-11-05): Fixed orphaned Direct Reply nodes, added targetHandle
- **1.0** (2025-11-05): Initial test suite with 3 test cases
