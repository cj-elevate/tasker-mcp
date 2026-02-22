# Task Plan: Phase 4 - Integration with master-mcp-proxy

## Problem Statement

tasker-mcp is a standalone Go MCP server for Android phone automation via Tasker. It needs to be integrated with master-mcp-proxy so Claude Code can access phone control tools through the unified proxy interface.

## Architecture Decision

**Transport:** STDIO (spawn Go binary)
- Simpler than SSE - proxy manages process lifecycle
- Avoids port conflicts
- Bearer token stays local (passed via CLI args)
- Recommended by both Codex and Gemini consultations

**Scope:** New `tasker` scope (separate from `android`)
- `android` scope = ADB low-level debugging tools
- `tasker` scope = High-level user actions (SMS, calls, camera)
- Separation allows granular access control

## Changes Required

### Step 1: Add tasker server to config.json

**File:** `D:\servers\master-mcp-server\config.json`
**Location:** `servers` array

```json
{
  "id": "tasker",
  "type": "local",
  "auth_strategy": "bypass_auth",
  "exposure": "indexed",
  "config": {
    "command": "D:/servers/tasker-mcp/bin/tasker-mcp.exe",
    "args": [
      "--tools",
      "D:/servers/tasker-mcp/dist/toolDescriptions.json",
      "--mode",
      "stdio",
      "--tasker-host",
      "192.168.1.10",
      "--tasker-api-key",
      "${TASKER_API_KEY}"
    ],
    "environment": {
      "TASKER_API_KEY": "tk_xxx"
    },
    "toolCallTimeoutMs": 60000
  },
  "hotTools": []
}
```

**Notes:**
- `exposure: indexed` - tools only available when tasker scope enabled
- `toolCallTimeoutMs: 60000` - 60s timeout for slow phone operations
- No hotTools - all phone tools require explicit scope enablement
- API key passed via environment variable (redacted in logs)

### Step 2: Add tasker scope definition

**File:** `D:\servers\master-mcp-server\config.json`
**Location:** `scopes` object

```json
"tasker": {
  "description": "Tasker phone automation - SMS, calls, camera, notifications, TTS, clipboard. Requires explicit enablement.",
  "aliases": ["phone"],
  "servers": ["tasker"]
}
```

### Step 3: Build tasker-mcp Windows binary

**Command:**
```bash
cd D:\servers\tasker-mcp\cmd
go build -o ../bin/tasker-mcp.exe .
```

**Verify:** Binary exists at `D:\servers\tasker-mcp\bin\tasker-mcp.exe`

### Step 4: Restart master-mcp-proxy

**Command:**
```bash
pm2 restart master-mcp-proxy
```

### Step 5: Test integration

**Test 1: Verify scope appears**
```
enable_scopes(["tasker"])
list_scopes()
```

**Test 2: Search for tasker tools**
```
search_tools(query="tasker")
```

**Test 3: Safe tool call (clipboard)**
```
execute_indexed_tool(tool="tasker.clipboard_get", arguments={})
```

## Rollback

If integration fails:
1. Remove `tasker` entry from `servers` array
2. Remove `tasker` entry from `scopes` object
3. Restart proxy: `pm2 restart master-mcp-proxy`

## Success Criteria

- [ ] tasker-mcp binary builds successfully
- [ ] Proxy starts without errors after config change
- [ ] `list_scopes()` shows tasker scope
- [ ] `enable_scopes(["tasker"])` succeeds
- [ ] `search_tools(query="tasker")` returns tasker tools
- [ ] Safe tool call (clipboard_get) works end-to-end

## Security Considerations

1. **Scope gating:** All tasker tools require explicit scope enablement
2. **No hotTools:** Sensitive tools (SMS, calls, camera) never auto-exposed
3. **Token isolation:** API key in environment, not hardcoded
4. **Network isolation:** Tasker reachable only via Tailscale
5. **Timeout:** 60s prevents hung requests

## References

- Team consultation: Codex + Gemini (2026-01-14)
- tasker-mcp CLAUDE.md: Architecture diagram, security requirements
- master-mcp-proxy scope-utils.ts: Scope enforcement logic
