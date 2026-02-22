---
type: doc
doc: testing
project: tasker-mcp
phase: Phase 3
updated: 2026-01-13
---

# Phase 3: Testing - Auth Fix Verification

## Status

**Implementation:** Complete - Auth bypass vulnerability fixed
**Action ordering:** Fixed - Auth checks (act2-act20) now execute BEFORE task execution (act21+)
**XML structure:** Verified - No duplicate action IDs, all tags properly closed

## Fix Summary

The original Tasker XML had actions in wrong order:
- **BEFORE:** Task execution (act10-act19) ran BEFORE auth checks (act2-act14)
- **AFTER:** Auth checks (act2-act20) run FIRST, task execution (act21+) only after auth passes

## Test Environment

- **Phone:** Samsung S24 Ultra
- **Tasker Host:** 192.168.1.10 (Tailscale IP)
- **Tasker Port:** 1821
- **API Key:** Generated via `MCP generate_api_key` task

## Test Commands

```bash
# Set your API key
export TASKER_API_KEY="tk_your_generated_key_here"
export TASKER_HOST="192.168.1.10"

# Test 1: No Authorization header (should fail)
curl -X POST http://${TASKER_HOST}:1821/run_task \
  -H "Content-Type: application/json" \
  -d '{"name": "test"}'

# Test 2: Valid Bearer token (should succeed)
curl -X POST http://${TASKER_HOST}:1821/run_task \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${TASKER_API_KEY}" \
  -d '{"name": "MCP Flash Text", "arguments": {"text": "Hello World"}}'

# Test 3: Missing Bearer prefix (should fail)
curl -X POST http://${TASKER_HOST}:1821/run_task \
  -H "Content-Type: application/json" \
  -H "Authorization: ${TASKER_API_KEY}" \
  -d '{"name": "test"}'

# Test 4: Wrong token (should fail)
curl -X POST http://${TASKER_HOST}:1821/run_task \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer wrong_token_12345" \
  -d '{"name": "test"}'
```

## Test Cases

### Basic Auth Tests

| Test | Request | Expected Result |
|------|---------|-----------------|
| No API key set | No Authorization header | 401 "API key not configured" |
| Empty API key | No Authorization header | 401 "API key not configured" |
| Valid Bearer token | `Authorization: Bearer tk_...` | 200 success |
| Wrong token | `Authorization: Bearer wrong` | 401 "Invalid API key" |

### Bearer Format Tests

| Test | Header Format | Expected |
|------|---------------|----------|
| Valid Bearer | `Bearer token` | 200 |
| Lowercase bearer | `bearer token` | 200 (case-insensitive) |
| Uppercase BEARER | `BEARER token` | 200 (case-insensitive) |
| No Bearer prefix | `token` | 401 "Missing or invalid Authorization header" |

### Edge Cases

| Test | Scenario | Expected |
|------|----------|----------|
| Empty token | `Bearer ` (just Bearer) | 401 "Empty token" |
| Whitespace token | `Bearer    ` | 401 "Empty token" |
| Long token | Token > 1024 chars | 401 "Token too long" |
| Multiple headers | Two Authorization headers | 401 "Multiple Authorization headers not allowed" |

## Verification Steps

1. **Import the updated profile** to Tasker on phone
2. **Generate API key:** Run task `MCP generate_api_key`
3. **Enable HTTP Server:** Ensure "MCP Server" profile is active
4. **Run tests:** Execute test commands above
5. **Verify responses:** Check that 401 errors are returned BEFORE any task execution

## Success Criteria

- [ ] All 401 errors return proper JSON with `Content-Type: application/json`
- [ ] Task execution (code 130) only occurs after valid auth
- [ ] Invalid tokens return 401 without executing tasks
- [ ] Missing/empty tokens return appropriate 401 errors
- [ ] Valid Bearer tokens execute tasks successfully

## Files Modified

- `dist/mcp_server.prj.xml` - Reordered task 403 actions
  - Actions act2-act20: Auth checks (fail-closed)
  - Actions act21+: Task execution (only after auth passes)

## Next Phase

Phase 4: Integration with master-mcp-proxy
- Add tasker-mcp as backend
- Create "tasker" scope
- Test end-to-end from Claude Code
