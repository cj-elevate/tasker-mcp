---
type: doc
doc: troubleshooting
project: tasker-mcp
updated: 2026-01-13
---

# Troubleshooting

Issue log for tasker-mcp. Add entries as issues are discovered and fixed.

## Quick Reference

| Date | Issue | Status |
|------|-------|--------|
| 2026-01-13 | Auth bypass vulnerability (HIGH) | Fixed |

---

## 2026-01-13: Auth Bypass Vulnerability Fixed

**Status:** Fixed

**Symptoms:**
- Tasks executed BEFORE auth checks (wrong action ordering in XML)
- OR-based auth condition allowed requests when API key was merely set (even with wrong value)
- HTTP headers containing the key anywhere would pass auth

**Root Cause:**
The original `MCP perform_task` task (task403) had TWO issues:

1. **Action ordering:** Task execution (act10-act19) was positioned BEFORE auth checks (act2-act14) in the XML. Tasker executes actions in document order, so tasks ran before auth validation.

2. **Duplicate action IDs:** Actions act6, act7, act8, act10, act11, act12 appeared twice with different content, causing unpredictable behavior.

**Fix:**
1. Reordered all 42 actions in task 403:
   - act0-act1: Initialization (disabled debug task)
   - act2-act20: Auth checks (fail-closed with 401 responses)
   - act21+: Task execution (only runs if auth_check_passed = true)

2. Renumbered all actions to eliminate duplicates (act0-act41)

3. Auth validation now includes:
   - Check API key is set and non-empty → 401 if not
   - Extract Bearer token via regex `(?im)^authorization:\s*bearer\s+([^\r\n]+)`
   - Validate token matches exactly → 401 if not
   - Token length check (max 1024) → 401 if too long
   - Empty token check → 401 if empty after trim

All 401 responses include proper JSON with `Content-Type: application/json` header.

**Files Changed:**
- `dist/mcp_server.prj.xml` - Reordered and renumbered all actions in task 403
- `dist/mcp_server.prj.xml.backup` - Backup of original file created

**Verification:**
- XML structure validated: 213 actions, all tags properly closed, no duplicate IDs
- Auth checks (act2-act20) now execute BEFORE task execution (act21+)
- Test suite with 30+ test cases covers:
  - No API key, empty key, whitespace-only key
  - Missing/invalid Authorization header
  - Case variations (bearer/Bearer/BEARER)
  - Empty tokens, long tokens
  - Wrong tokens
  - Valid successful requests

---

## Common Issues

### Connection Refused to Tasker

**Symptoms:**
- Error: `connection refused` when calling any tool
- HTTP error 502 or timeout

**Causes:**
1. Tasker HTTP Server not running on phone
2. Wrong IP address (phone IP changed)
3. Firewall blocking connection
4. Not on same Tailscale network

**Fix:**
1. Open Tasker on phone, ensure `MCP Server` profile is active
2. Check phone's Tailscale IP: `tailscale ip -4`
3. Verify connectivity: `curl http://100.x.x.x:1821/`
4. Update `--tasker-host` with correct IP

---

### API Key Rejected

**Symptoms:**
- HTTP 401 or 403 from Tasker
- "Unauthorized" in error message

**Causes:**
1. API key not set in Tasker
2. Wrong API key passed to server
3. API key has been regenerated

**Fix:**
1. Run `MCP generate_api_key` task on phone
2. Copy new key to server config
3. Restart server with `--tasker-api-key tk_newkey`

---

### Tools Not Loading

**Symptoms:**
- Server starts but no tools available
- "Failed to load tools from file" error

**Causes:**
1. Wrong path to `toolDescriptions.json`
2. Invalid JSON in tool definitions
3. File permissions

**Fix:**
1. Verify path: `ls dist/toolDescriptions.json`
2. Validate JSON: `cat dist/toolDescriptions.json | jq .`
3. Check permissions: file should be readable

---

### SSE Connection Issues

**Symptoms:**
- SSE mode won't start
- "Address already in use" error

**Causes:**
1. Port 8000 already in use
2. Previous instance still running

**Fix:**
1. Change port: `--port 8001`
2. Kill previous process: `tasklist | findstr tasker-mcp`

---

## Adding Entries

When fixing an issue, add an entry in this format:

```markdown
## YYYY-MM-DD: Brief Issue Title

**Status:** Fixed | In Progress | Documented

**Symptoms:**
What the user sees/experiences

**Root Cause:**
Why it happens

**Fix:**
What was done (or needs to be done)

**Files Changed:**
- `path/to/file.go`

**Verification:**
How we confirmed it works
```
