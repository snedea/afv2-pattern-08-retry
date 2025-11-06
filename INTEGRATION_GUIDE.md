# Integration Guide: AFv2 Pattern #8 - Conditional Retry

**Complete guide for importing, configuring, and deploying the Conditional Retry pattern in Flowise**

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Import Process](#import-process)
3. [Configuration](#configuration)
4. [Testing & Validation](#testing--validation)
5. [Deployment](#deployment)
6. [Troubleshooting](#troubleshooting)
7. [Advanced Configuration](#advanced-configuration)

---

## Prerequisites

### System Requirements

**Flowise Version**: v2.0 or higher
- Supports Condition nodes (deterministic if/else)
- Supports AgentFlow v2 patterns
- Supports Flow State management

**API Keys Required**:
- **Anthropic API Key** (for Claude Sonnet and Haiku models)
  - Get key from: https://console.anthropic.com/
  - Recommended credit: $10+ for testing and production use

**Optional Tools** (auto-configured):
- `currentDateTime` - Built-in Flowise custom tool
- `searXNG` - External web search tool (https://s.llam.ai)

### Pre-Import Checklist

- [ ] Flowise v2.0+ installed and running
- [ ] Anthropic API key obtained
- [ ] Flowise UI accessible (default: http://localhost:3000)
- [ ] Browser supports JSON file upload (Chrome, Firefox, Safari, Edge)
- [ ] Workflow file downloaded: `08-conditional-retry.json`

---

## Import Process

### Step 1: Upload Workflow JSON

1. Open Flowise UI in your browser
2. Navigate to **Agentflows** tab (left sidebar)
3. Click **+ Add New** button (top right)
4. Click **Upload JSON** button
5. Select `08-conditional-retry.json` from your local filesystem
6. Wait for upload and parsing (5-10 seconds)

**Expected Result**:
- Canvas displays 11 nodes in organized layout
- All nodes have labels (Start, Generator, Validator, etc.)
- Edges connect nodes with arrows
- One edge is animated (loop-back from Loop Controller to Generator)

### Step 2: Verify Import Success

**Visual Check**:
- [ ] 11 nodes visible on canvas
- [ ] 9 edges (connections) between nodes
- [ ] Loop-back edge is animated (dashed/flowing arrow)
- [ ] No red error indicators on nodes
- [ ] Canvas layout is readable (nodes not overlapping)

**Node Check**:
```
✓ Start node (green)
✓ Generator agent (teal)
✓ Validator agent (teal)
✓ Score Threshold Check (orange - Condition Node)
✓ Retry Controller (pink - ConditionAgent)
✓ Success Handler agent (teal)
✓ Failure Handler agent (teal)
✓ Direct Reply (Success) - green
✓ Direct Reply (Fail) - red
✓ 2 Sticky notes (yellow)
```

**If Import Fails**:
- Error: "Invalid JSON format"
  → Check file is valid JSON, not corrupted
- Error: "Missing required fields"
  → Re-download `08-conditional-retry.json` from source
- Error: "Unsupported node type"
  → Upgrade Flowise to v2.0+

---

## Configuration

### Step 3: Configure API Credentials

**For EACH agent node** (4 agents total):

1. **Double-click** the agent node to open configuration
2. Locate **Model** dropdown (top field)
3. Click the **gear icon** next to Model dropdown
4. Select **Anthropic API Key** from credential list
   - If not listed: Click **Add New Credential** → **Anthropic API**
   - Enter API key
   - Name: "Anthropic API Key"
   - Click **Save**
5. Verify model is set to correct value:
   - **Generator**: claude-sonnet-4-5-20250929
   - **Validator**: claude-sonnet-4-5-20250929
   - **Success Handler**: claude-sonnet-4-5-20250929
   - **Failure Handler**: claude-sonnet-4-5-20250929
6. Click **Save** on agent configuration

**Repeat for**:
- [ ] Generator agent
- [ ] Validator agent
- [ ] Success Handler agent
- [ ] Failure Handler agent

**Configure Loop Controller**:

1. Double-click **Retry Controller** (ConditionAgent node)
2. Locate **Model** dropdown
3. Configure credential: **Anthropic API Key** (same as above)
4. Verify model: **claude-haiku-4-0** (cost-optimized model)
5. Click **Save**

### Step 4: Verify Custom Tools (Optional)

The workflow includes 2 standard tools auto-configured in all agents:

**Tool 1: currentDateTime**
- Purpose: Temporal context awareness
- Configuration: Auto-included, no setup needed

**Tool 2: searXNG**
- Purpose: Real-time web search
- API Base: https://s.llam.ai
- Configuration: Auto-included, no setup needed

**To verify tools**:
1. Double-click any agent
2. Scroll to **Tools** section
3. Verify 2 tools listed:
   - currentDateTime
   - searXNG
4. If missing: Tools will be created on first workflow execution

**Note**: These tools are optional. The workflow functions without them.

### Step 5: Save Workflow

1. Click **Save** button (top right of canvas)
2. Enter workflow name: "Conditional Retry Pattern"
3. Click **Confirm**
4. Verify save success (green notification)

---

## Testing & Validation

### Test 1: High Quality Input (Immediate Pass)

**Objective**: Verify PASS path and Success Agent response formatting

**Input**:
```
Generate a Python function to calculate factorial using recursion with proper error handling and type hints.
```

**Expected Behavior**:
1. Generator creates factorial function
2. Validator scores ~0.9 (high quality)
3. Condition Node: score >= 0.8 → **PASS**
4. Success Agent formats response
5. Direct Reply returns result

**Expected Output**:
```
═══════════════════════════════════════
✅ VALIDATION PASSED
═══════════════════════════════════════

Quality Score: 0.9/1.0 ⭐
Iterations: 1
Status: Approved for use

────────────────────────────────────────
FINAL OUTPUT:
────────────────────────────────────────

[factorial function code]

────────────────────────────────────────
VALIDATION SUMMARY:
────────────────────────────────────────

Excellent implementation. Meets all requirements...

Congratulations! The output meets quality standards.
```

**Verify**:
- [ ] Response received within 30 seconds
- [ ] Score displayed (0.8-1.0)
- [ ] Iterations = 1 (no retries)
- [ ] Status = "Approved for use"
- [ ] Factorial function present in output

---

### Test 2: Medium Quality Input (Retry Loop)

**Objective**: Verify RETRY loop and iterative improvement

**Input**:
```
Create a REST API endpoint for user registration.
```

**Expected Behavior**:
1. **Iteration 1**:
   - Generator creates basic endpoint
   - Validator scores ~0.65 (needs improvement)
   - Condition Node: ELSE → Loop Controller
   - Loop Controller: RETRY (score >= 0.4, retries < 3)
   - **Loop back** to Generator

2. **Iteration 2**:
   - Generator improves based on feedback
   - Validator scores ~0.82 (good quality)
   - Condition Node: score >= 0.8 → **PASS**
   - Success Agent formats response

**Expected Output**:
```
✅ VALIDATION PASSED
Quality Score: 0.82/1.0 ⭐
Iterations: 2
...
```

**Verify**:
- [ ] Response received within 60 seconds (2 iterations)
- [ ] Iterations = 2 (1 retry)
- [ ] Score improved from iteration 1 to 2
- [ ] Final score >= 0.8

**Visual Verification**:
- In Flowise UI, watch the animated loop-back edge activate during retry
- Flow State updates should be visible in execution logs

---

### Test 3: Low Quality Input (Max Retries)

**Objective**: Verify FAIL path and max retry enforcement

**Input**:
```
Build a machine learning system.
```
(Intentionally vague to trigger multiple retries and eventual failure)

**Expected Behavior**:
1. **Iteration 1**: Generate → Score ~0.5 → RETRY
2. **Iteration 2**: Generate → Score ~0.55 → RETRY
3. **Iteration 3**: Generate → Score ~0.6 → Loop Controller: **FAIL** (max retries)
4. Fail Agent formats error response
5. Direct Reply returns result

**Expected Output**:
```
═══════════════════════════════════════
❌ VALIDATION FAILED
═══════════════════════════════════════

Quality Score: 0.6/1.0 (Threshold: 0.40)
Iterations: 3/3 (max reached)
Status: Rejected

────────────────────────────────────────
FAILURE REASON:
────────────────────────────────────────

Maximum retry attempts (3) exhausted. Unable to improve quality to passing threshold.

────────────────────────────────────────
SUGGESTIONS FOR IMPROVEMENT:
────────────────────────────────────────

[specific improvement recommendations]

Please revise requirements or try a different approach.
```

**Verify**:
- [ ] Response received within 90 seconds (3 iterations)
- [ ] Iterations = 3 (max retries)
- [ ] Status = "Rejected"
- [ ] Failure reason explains max retries exhausted

---

### Test 4: Critical Failure (Immediate Fail)

**Objective**: Verify immediate FAIL for low-quality output

**Input**:
```
Generate code for [impossible/invalid request]
```

**Expected Behavior**:
1. Generator attempts to create output
2. Validator scores < 0.4 (fundamental issues)
3. Condition Node: ELSE → Loop Controller
4. Loop Controller: **FAIL** (score too low)
5. Fail Agent formats error response

**Expected Output**:
```
❌ VALIDATION FAILED
Quality Score: 0.2/1.0 (Threshold: 0.40)
Iterations: 1/3
Status: Rejected

────────────────────────────────────────
FAILURE REASON:
────────────────────────────────────────

Score below minimum threshold. The output has fundamental issues that require major revision.
```

**Verify**:
- [ ] Response received within 30 seconds (1 iteration)
- [ ] Iterations = 1 (no retries)
- [ ] Score < 0.4
- [ ] Failure reason explains score too low

---

## Deployment

### Production Checklist

Before deploying to production:

**Performance**:
- [ ] All 4 test cases executed successfully
- [ ] Average response time acceptable (< 60s for typical requests)
- [ ] Loop-back behavior verified (no infinite loops)
- [ ] Max retries enforced (stops at 3 iterations)

**Cost Management**:
- [ ] Anthropic API key has sufficient credits
- [ ] Cost per execution estimated (~$0.02-0.06)
- [ ] Usage alerts configured in Anthropic console

**Monitoring**:
- [ ] Flowise execution logs reviewed
- [ ] Flow State updates working correctly
- [ ] Error handling verified (both PASS and FAIL paths)

**Security**:
- [ ] API key stored securely (Flowise credentials, not hardcoded)
- [ ] No sensitive data in Flow State
- [ ] Rate limiting configured (if applicable)

### Deployment Options

**Option 1: Flowise Cloud**
1. Export workflow as JSON
2. Import to Flowise Cloud instance
3. Configure credentials in cloud environment
4. Test thoroughly before production use

**Option 2: Self-Hosted Flowise**
1. Ensure Flowise server is production-ready
2. Configure environment variables (API keys)
3. Set up monitoring and logging
4. Deploy workflow to production Flowise instance

**Option 3: API Endpoint**
1. Enable API endpoint in Flowise settings
2. Generate API key for workflow
3. Document API endpoint URL and authentication
4. Integrate with client applications

---

## Troubleshooting

### Common Issues

#### Issue 1: "Model not found" Error

**Symptom**: Agent execution fails with model error
**Cause**: Credential not configured or invalid
**Fix**:
1. Double-click agent node
2. Check Model dropdown has Anthropic credential selected
3. Test credential: Anthropic Console → API Keys → Check status
4. If key expired: Generate new key, update credential

#### Issue 2: Infinite Loop

**Symptom**: Workflow loops indefinitely, never stops
**Cause**: Loop Controller not checking retry limit
**Fix**:
1. Double-click **Retry Controller** node
2. Check **Instructions** field includes:
   ```
   retry_count >= 3 → Route 1 (FAIL)
   ```
3. Verify Flow State `retry_count` is incrementing
4. Check Generator agent has `agentUpdateState` configured

#### Issue 3: State Not Updating

**Symptom**: retry_count stays at 0, score doesn't change
**Cause**: State update configuration missing or incorrect
**Fix**:
1. Double-click **Generator** agent
2. Scroll to **Update State** section
3. Verify entry exists:
   - Key: `retry_count`
   - Value: `{{ $flow.state.retry_count + 1 }}`
4. Double-click **Validator** agent
5. Verify Update State entries:
   - Key: `score` → Value: `[calculated score]`
   - Key: `validation_feedback` → Value: `[feedback text]`

#### Issue 4: Always Routes to Same Path

**Symptom**: All inputs route to PASS or all route to FAIL
**Cause**: Threshold misconfigured or Validator not scoring correctly
**Fix**:
1. Double-click **Condition Node** (Score Threshold Check)
2. Check conditions → value2 = 0.8 (PASS threshold)
3. Double-click **Validator** agent
4. Review scoring instructions, ensure numeric output
5. Test with known inputs to calibrate thresholds

#### Issue 5: Tools Not Found

**Symptom**: Error: "Tool currentDateTime not found"
**Cause**: Custom tools not created in Flowise
**Fix**:
1. Navigate to **Tools** → **Custom Tools**
2. Create `currentDateTime` tool:
   - Name: currentDateTime
   - Type: JavaScript function
   - Code: `return { currentDateTime: new Date().toISOString() };`
3. Create `searxng-search` tool:
   - Name: searxng-search
   - Type: HTTP API
   - Base URL: https://s.llam.ai
   - Endpoint: /search
4. Re-test workflow

---

## Advanced Configuration

### Customizing Thresholds

**Change PASS threshold** (default: 0.8):

1. Double-click **Condition Node** (Score Threshold Check)
2. Edit conditions[0] → value2:
   - 0.8 (default) → More strict: 0.9, Less strict: 0.7
3. Save node
4. Test with known inputs to verify new threshold

**Change RETRY minimum** (default: 0.4):

1. Double-click **Loop Controller** node
2. Edit **Instructions** field
3. Find line: `score >= 0.4 (not terrible)`
4. Change 0.4 to desired minimum (e.g., 0.5 for stricter, 0.3 for more lenient)
5. Update routing rules accordingly
6. Save node

### Adjusting Max Retries

**Change max retries** (default: 3):

1. Double-click **Loop Controller** node
2. Edit **Instructions** field
3. Find: `retry_count >= 3`
4. Change to desired max (e.g., 5, 7, 10)
5. Update Flow State `max_retries` if initialized
6. Save node

**Warning**: Higher max retries = longer execution time and higher cost

### Custom Agent Personas

**Customize for your domain**:

**Example**: Code Quality Validator
1. Double-click **Validator** agent
2. Edit **Messages** → System message
3. Replace scoring criteria:
   ```
   SCORING CRITERIA (total 100 points = 1.0):
   1. Unit Test Coverage (40%): >=80% coverage required
   2. Linting Pass Rate (30%): Passes flake8, pylint
   3. Type Safety (20%): Type hints on all functions
   4. Documentation (10%): Docstrings present

   Return numeric score 0.0-1.0 and detailed feedback.
   ```
4. Save agent

**Example**: Content Quality Validator
```
SCORING CRITERIA:
1. Readability (40%): Flesch-Kincaid score >= 60
2. SEO (30%): Keywords present, meta descriptions
3. Accuracy (20%): Facts verified, sources cited
4. Tone (10%): Matches brand voice guidelines

Return numeric score 0.0-1.0.
```

### Adding Custom Tools

**To add domain-specific tools**:

1. Create tool in Flowise → Tools → Add Custom Tool
2. Configure tool (API, JavaScript function, etc.)
3. Double-click agent to add tool
4. Scroll to **Tools** section → Add tool from dropdown
5. Update agent **Messages** to instruct tool usage
6. Test workflow with new tool

---

## Best Practices

### Performance Optimization

1. **Use Haiku for Loop Controller**
   - Already configured in this pattern
   - Saves ~90% cost vs Sonnet for routing decisions

2. **Set Reasonable Max Retries**
   - Default: 3 retries (good balance)
   - For cost-sensitive: 2 retries
   - For quality-critical: 5 retries

3. **Optimize Threshold**
   - Too high (0.9+): Many retries, higher cost
   - Too low (0.6-): Low quality output
   - Recommended: 0.8 (good balance)

### Cost Management

**Estimated Costs** (Anthropic pricing as of 2025):
- Claude Sonnet: ~$0.015 per 1K input tokens, ~$0.075 per 1K output tokens
- Claude Haiku: ~$0.001 per 1K tokens

**Per-Execution**:
- Immediate PASS: ~$0.02 (2 agent calls)
- 1 Retry: ~$0.04 (4 agent calls + 1 loop decision)
- Max Retries: ~$0.06 (6 agent calls + 2 loop decisions)

**Monthly Estimates** (1000 executions):
- 50% immediate pass, 30% 1 retry, 20% max retries
- Average: ~$0.035 per execution
- Total: ~$35/month for 1000 executions

### Quality Tuning

**If too many failures**:
- Lower PASS threshold (0.8 → 0.7)
- Increase max retries (3 → 5)
- Improve Generator persona (more examples, clearer instructions)

**If quality too low**:
- Raise PASS threshold (0.8 → 0.9)
- Improve Validator scoring criteria
- Add domain-specific validation rules

---

## Support

**Pattern Version**: 1.0
**Flowise Compatibility**: v2.0+
**Last Updated**: 2025-01-13

For issues or questions:
1. Review [README.md](./README.md) for overview
2. Check [Troubleshooting](#troubleshooting) section
3. Refer to Context Foundry documentation

---

🤖 **Built with [Context Foundry](https://contextfoundry.dev)**
