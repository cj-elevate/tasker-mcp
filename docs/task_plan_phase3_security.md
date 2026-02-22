---
type: plan
phase: Phase 3
project: tasker-mcp
status: complete
created: 2026-01-13
updated: 2026-01-13
---

# Phase 3: Tasker Profile Hardening

## Mission

Fix the HIGH-priority auth bypass vulnerability in the Tasker profile (`dist/mcp_server.prj.xml`) and harden the overall HTTP request handling.

## Security Issue

**Current Vulnerable Code (OR logic):**
```xml
<ConditionList sr="if">
    <bool0>Or</bool0>
    <Condition sr="c0" ve="3">
        <lhs>%tasker_api_key</lhs>
        <op>0</op>
        <rhs>\%tasker_api_key</rhs>
    </Condition>
    <Condition sr="c1" ve="3">
        <lhs>%http_request_headers()</lhs>
        <op>5</op>
        <rhs>%tasker_api_key</rhs>
    </Condition>
</ConditionList>
```

**Problem:** OR allows bypass - if API key is set (even wrong) OR if headers contain it anywhere.

## Solution (Codex-Reviewed)

Implement fail-closed authentication with exact token matching:

```
Step 1: If %tasker_api_key !Set OR %tasker_api_key ~ ^\\s*$ → Return 401
Step 2: Extract Bearer token from Authorization header (regex)
Step 3: If extracted_token != %tasker_api_key → Return 401
Step 4: Allow request
```

## Implementation Plan

### 3.1 Exact Tasker Action Sequence

**Prerequisites:** Edit the HTTP Request trigger task in `mcp_server.prj.xml`

| Order | Tasker Action | Type | Parameters | Notes |
|-------|---------------|------|------------|-------|
| 1 | If → Variable Set | Condition | `%tasker_api_key !Set OR %tasker_api_key ~ ^\\s*$` | Fail-closed: no key or empty/whitespace |
| 2 | HTTP Response | Action | Code: 401, Body: `{"error":"Unauthorized","message":"API key not configured"}`, Headers: `Content-Type: application/json` | Must check "End Task" after response |
| 3 | End If | - | - | - |
| 4 | Variable Search Replace | Action | Input: `%http_request_headers()`, Search: `(?im)^authorization:\\s*bearer\\s+([^\\r\\n]+)`, Replace: `$1`, Store: `%extracted_token` | Case-insensitive, multiline regex |
| 5 | If → Variable Set | Condition | `%extracted_token == %http_request_headers()` | Regex didn't match (token unchanged) |
| 6 | HTTP Response | Action | Code: 401, Body: `{"error":"Unauthorized","message":"Missing or invalid Authorization header"}`, Headers: `Content-Type: application/json` | Check "End Task" |
| 7 | End If | - | - | - |
| 8 | Variable Trim | Action | `%extracted_token` | Remove leading/trailing whitespace |
| 9 | If → Variable Set | Condition | `%extracted_token ~ ^\\s*$` | Empty after trim (Bearer with no token) |
| 10 | HTTP Response | Action | Code: 401, Body: `{"error":"Unauthorized","message":"Empty token"}`, Headers: `Content-Type: application/json` | Check "End Task" |
| 11 | End If | - | - | - |
| 12 | If → Variable Set | Condition | `%extracted_token != %tasker_api_key` | Wrong token |
| 13 | HTTP Response | Action | Code: 401, Body: `{"error":"Unauthorized","message":"Invalid API key"}`, Headers: `Content-Type: application/json` | Check "End Task" |
| 14 | End If | - | - | - |
| 15 | ... | Original task logic | - | Allow: process request normally |

**Critical Implementation Notes:**
- All HTTP Response actions MUST have "End Task" checked
- All 401 responses MUST include `Content-Type: application/json` header
- Regex uses `(?im)` flags: case-insensitive, multiline (line anchors work)
- Step 5 checks if regex failed by comparing token to original headers

### 3.2 Response Standardization

Add proper HTTP responses:

| Scenario | Code | Body |
|----------|------|------|
| No API key | 401 | `{"error": "Unauthorized", "message": "API key not configured"}` |
| Invalid header | 401 | `{"error": "Unauthorized", "message": "Missing or invalid Authorization header"}` |
| Wrong token | 401 | `{"error": "Unauthorized", "message": "Invalid API key"}` |
| Success | 200 | Task result JSON |

### 3.3 Additional Hardening (Optional)

| Enhancement | Priority | Description |
|-------------|----------|-------------|
| IP whitelist | MEDIUM | Only allow from Tailscale IPs (100.x.x.x) |
| Rate limiting | LOW | Track failed attempts, lock after 5 failures |
| Stealth 404 | LOW | Return 404 instead of 401 (security via obscurity) |

### 3.4 Testing Checklist (Codex-Expanded)

**Basic Auth Tests:**
- [ ] Test with no API key set → 401 "API key not configured"
- [ ] Test with empty API key → 401 "API key not configured"
- [ ] Test with whitespace-only key → 401 "API key not configured"
- [ ] Test without Authorization header → 401 "Missing or invalid Authorization header"
- [ ] Test with correct token → 200 success

**Bearer Format Tests:**
- [ ] Test with "Bearer" prefix (valid) → 200
- [ ] Test without "Bearer" prefix → 401 "Missing or invalid Authorization header"
- [ ] Test with "bearer" lowercase → 200 (case-insensitive)
- [ ] Test with "BEARER" uppercase → 200 (case-insensitive)
- [ ] Test with "Authorization:" header (lowercase) → 200 (case-insensitive)

**Whitespace Edge Cases:**
- [ ] Test with `Bearer    ` (extra spaces after Bearer) → 200 (regex handles)
- [ ] Test with `  Bearer token` (leading spaces) → 200 (regex handles)
- [ ] Test with `Bearer` (no token) → 401 "Empty token"
- [ ] Test with `Bearer   ` (Bearer + whitespace only) → 401 "Empty token"

**Invalid Token Tests:**
- [ ] Test with wrong token → 401 "Invalid API key"
- [ ] Test with token substring (partial match) → 401 "Invalid API key"
- [ ] Test with token from different source → 401 "Invalid API key"

**Header Edge Cases:**
- [ ] Test with `authorization: Bearer token` in other headers → Should not match (must be at line start)
- [ ] Test with multiple Authorization headers → Should take first match
- [ ] Test with oversized header value (>1KB) → Should handle gracefully

**Integration Tests:**
- [ ] Test via curl from Windows
- [ ] Test via MCP proxy
- [ ] Test from Tailscale IP (100.x.x.x)
- [ ] Test with actual Tasker task execution after auth

## Files to Modify

| File | Changes |
|------|---------|
| `dist/mcp_server.prj.xml` | Fix auth condition in HTTP Request trigger task |
| `dist/mcp_server.prj.xml` | Add standardized error responses |
| `docs/testing_phase3.md` | Create test results document |

## Commands for Testing

```bash
# Test 1: No API key (should fail)
curl -X POST http://192.168.1.10:1821/run_task -H "Content-Type: application/json" -d '{"name": "test"}'

# Test 2: Valid Bearer token (should succeed if key matches)
curl -X POST http://192.168.1.10:1821/run_task \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer tk_abc123..." \
  -d '{"name": "MCP Flash Text", "arguments": {"text": "Hello"}}'

# Test 3: Missing Bearer prefix (should fail)
curl -X POST http://192.168.1.10:1821/run_task \
  -H "Content-Type: application/json" \
  -H "Authorization: tk_abc123..." \
  -d '{"name": "test"}'
```

## Dependencies

- Phone must be reachable (192.168.1.10:1821 via Tailscale)
- Tasker app installed with profile imported
- `MCP generate_api_key` task run to get initial API key

## Success Criteria

1. Auth bypass vulnerability eliminated
2. All test cases pass
3. Error responses return proper JSON
4. TROUBLESHOOTING.md updated with auth setup notes
5. Ready for Phase 4 (Integration with master-mcp-proxy)

## Notes

- **Codex Round 1:** Initial auth fix recommendation - fail-closed, regex extraction, exact match
- **Codex Round 2:** Review of plan - added explicit Tasker action sequence, expanded test cases, edge cases for empty tokens
- **Gemini:** Brainstormed 12 security enhancements - implemented core fail-closed, optional IP whitelist/rate limiting noted
- Original source: `D:\servers\tasker-mcp-eval\` (read-only reference)

**Key Security Decisions:**
- Regex `(?im)^authorization:\s*bearer\s+([^\r\n]+)` for case-insensitive header matching
- Fail-closed: unset or empty API key returns 401 immediately
- All 401 responses include `Content-Type: application/json` header
- HTTP Response actions must check "End Task" to prevent fallthrough

## Next Phase

Phase 4: Integration with master-mcp-proxy
- Add tasker-mcp as backend
- Create "tasker" scope
- Test end-to-end from Claude Code
