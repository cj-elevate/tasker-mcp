# Phase 6: Phone Setup & End-to-End Testing

## Overview

Enable full LLM control over Tasker automations via hybrid HTTP + XML import architecture. Claude Code (or any LLM via MCP) can both execute existing Tasker tasks and create new ones programmatically over Tailscale.

## Architecture Decision (Team Deep Consensus)

**Hybrid HTTP + XML Import Architecture**

```
Claude Code → tasker-mcp → Tailscale → Tasker HTTP
                                              ├─→ /run_task    → Execute 23 tools
                                              └─→ /create_task → Import XML for new tasks
```

**Key Finding:** Tasker has NO native "create task" HTTP API. Solution: XML import triggered by HTTP endpoint.

---

## Task List (One at a Time, Team Review After Each)

### Task 6.1: Generate Tasker XML for `/create_task` Endpoint

**Status:** PENDING

**Description:** Create a complete, importable Tasker XML file containing the `LLM Create Task` profile and linked task. This XML will be imported on the phone to enable programmatic task creation.

**Output File:** `D:\servers\tasker-mcp\dist\tasker_create_endpoint.xml`

**Requirements:**
- Profile: HTTP Request event on port 1821, path `/create_task`, method POST
- Linked Task: `LLM Create Handler` with 8 actions
- Action 1: Read request body → %body
- Action 2: Extract X-API-Token from headers
- Action 3: Validate token present → 401 if missing
- Action 4: Validate token matches %tasker_api_key → 401 if invalid
- Action 5: Parse JSON (task_name, task_xml, project)
- Action 6: Validate required fields → 400 if missing
- Action 7: Write XML to /sdcard/Tasker/import/
- Action 8: Trigger Tasker import via am broadcast
- Action 9: Return 200 with success JSON

**Acceptance Criteria:**
- [ ] XML is valid Tasker format (can be imported)
- [ ] Profile configured correctly (port 1821, POST /create_task)
- [ ] All 9 actions present in correct order
- [ ] Error responses return proper JSON (401, 400)
- [ ] Success response returns JSON with status/task name
- [ ] Uses %tasker_api_key for validation (project variable)

**Team Review Questions:**
1. Is the XML structure valid for Tasker 6.5.11?
2. Are all action codes correct for the Tasker version?
3. Is the security model (API token validation) sufficient?
4. Will the am broadcast import intent work on Android 15?
5. Any missing error cases or edge conditions?

---

### Task 6.2: Import and Test `/create_task` Endpoint on Phone

**Status:** BLOCKED (depends on Task 6.1)

**Description:** Import the XML from Task 6.1 into Tasker on the phone and verify the HTTP endpoint is working correctly.

**Actions Required:**
1. Copy `tasker_create_endpoint.xml` to phone
2. Import in Tasker (long-press Profiles tab → Import)
3. Enable the profile → Apply
4. Test with curl from computer:
   ```bash
   # Test without token (should return 401)
   curl -X POST http://100.98.193.61:1821/create_task \
     -H "Content-Type: application/json" \
     -d '{"task_name":"Test","task_xml":"<TaskerData>...</TaskerData>"}'

   # Test with valid token (should return 200)
   curl -X POST http://100.98.193.61:1821/create_task \
     -H "Content-Type: application/json" \
     -H "X-API-Token: tk_your_key" \
     -d '{"task_name":"Test","task_xml":"<TaskerData>...</TaskerData>"}'
   ```

**Acceptance Criteria:**
- [ ] Profile imports without errors
- [ ] Profile shows as enabled (green checkmark)
- [ ] HTTP server listening on port 1821
- [ ] Request without token returns 401
- [ ] Request with invalid token returns 401
- [ ] Request with valid token returns 200
- [ ] XML file created in /sdcard/Tasker/import/

**Team Review Questions:**
1. Did the import succeed on first try?
2. Are the error responses (401, 400) formatted correctly?
3. Is the XML file being written to the correct location?
4. Any unexpected behaviors or errors?

---

### Task 6.3: Add `createTaskerTask` Function to Go Code

**Status:** BLOCKED (depends on Task 6.2)

**Description:** Add the `createTaskerTask` function to `cmd/main.go` to handle task creation via HTTP POST to the `/create_task` endpoint.

**File to Modify:** `D:\servers\tasker-mcp\cmd\main.go`

**Code to Add:**
```go
// createTaskerTask sends an HTTP POST to create a new Tasker task via XML import
func createTaskerTask(ctx context.Context, taskName string, taskXML string, project string) (string, error) {
    if ctx == nil {
        var cancel context.CancelFunc
        ctx, cancel = context.WithTimeout(context.Background(), 30*time.Second)
        defer cancel()
    }

    payload := map[string]interface{}{
        "task_name": taskName,
        "task_xml":  taskXML,
        "project":   project,
    }
    jsonData, err := json.Marshal(payload)
    if err != nil {
        return "", err
    }

    taskerURL := fmt.Sprintf("http://%s:%s/create_task", taskerHost, taskerPort)
    req, err := http.NewRequestWithContext(ctx, "POST", taskerURL, bytes.NewBuffer(jsonData))
    if err != nil {
        return "", err
    }
    req.Header.Set("Content-Type", "application/json")
    if taskerApiKey != "" {
        req.Header.Set("X-API-Token", taskerApiKey)
    }

    client := &http.Client{}
    resp, err := client.Do(req)
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        bodyBytes, _ := io.ReadAll(resp.Body)
        return "", fmt.Errorf("HTTP error: %d, body: %s", resp.StatusCode, string(bodyBytes))
    }

    bodyBytes, err := io.ReadAll(resp.Body)
    if err != nil {
        return "", err
    }
    return string(bodyBytes), nil
}
```

**Location:** Add after `runTaskerTask` function (around line 137)

**Acceptance Criteria:**
- [ ] Function compiles without errors
- [ ] Follows same pattern as `runTaskerTask`
- [ ] Uses X-API-Token header (not Bearer)
- [ ] 30 second timeout
- [ ] Returns full response body on success
- [ ] Returns detailed error on failure

**Team Review Questions:**
1. Is the code consistent with existing `runTaskerTask` function?
2. Is the X-API-Token header the right choice (vs Bearer)?
3. Error handling sufficient?
4. Any potential race conditions or edge cases?

---

### Task 6.4: Create Tool Handler for `tasker_create_task`

**Status:** BLOCKED (depends on Task 6.3)

**Description:** Create a tool handler function that wraps `createTaskerTask` and integrates with the MCP server framework.

**File to Modify:** `D:\servers\tasker-mcp\cmd\main.go`

**Code to Add:**
```go
// createTaskToolHandler returns a tool handler function for creating Tasker tasks
func createTaskToolHandler() server.ToolHandlerFunc {
	return func(ctx context.Context, request mcp.CallToolRequest) (*mcp.CallToolResult, error) {
		args := request.Params.Arguments
		if args == nil {
			return mcp.NewToolResultError("Arguments must be provided"), nil
		}

		// Extract required arguments
		taskName, ok := args["task_name"].(string)
		if !ok || taskName == "" {
			return mcp.NewToolResultError("task_name is required and must be a string"), nil
		}

		taskXML, ok := args["task_xml"].(string)
		if !ok || taskXML == "" {
			return mcp.NewToolResultError("task_xml is required and must be a string"), nil
		}

		// Extract optional project argument
		project := "mcp-server" // default
		if p, ok := args["project"].(string); ok && p != "" {
			project = p
		}

		// Log the tool call
		log.Printf("Creating Tasker task: %s in project: %s", taskName, project)

		// Execute the task creation
		result, err := createTaskerTask(ctx, taskName, taskXML, project)
		if err != nil {
			return nil, err
		}

		// Return the result
		return mcp.NewToolResultText(result), nil
	}
}
```

**Location:** Add after `genericToolHandler` function (around line 84)

**Acceptance Criteria:**
- [ ] Function follows MCP tool handler pattern
- [ ] Validates required arguments (task_name, task_xml)
- [ ] Sets default project value
- [ ] Logs tool calls for debugging
- [ ] Returns proper MCP result format

**Team Review Questions:**
1. Argument validation complete?
2. Error messages clear and actionable?
3. Logging sufficient for debugging?
4. Consistent with `genericToolHandler` pattern?

---

### Task 6.5: Register `tasker_create_task` Tool in MCP Server

**Status:** BLOCKED (depends on Task 6.4)

**Description:** Register the new tool in the MCP server initialization so it's discoverable and callable via the proxy.

**File to Modify:** `D:\servers\tasker-mcp\cmd\main.go`

**Code to Add:**
```go
// In NewMCPServer function, after loading tools from file, add:
// Register the task creation tool
createTaskTool := mcp.NewTool(
	"tasker_create_task",
	mcp.WithDescription("Create a new Tasker task/profile via XML import. Enables LLMs to programmatically create automations on Android."),
	mcp.WithString("task_name", mcp.Required(), mcp.Description("Name for the new Tasker task")),
	mcp.WithString("task_xml", mcp.Required(), mcp.Description("Tasker XML definition to import (full TaskerData XML or single Task element)")),
	mcp.WithString("project", mcp.Description("Target project name (default: mcp-server)")),
)
createTaskHandler := createTaskToolHandler()
mcpServer.AddTool(createTaskTool, createTaskHandler)
```

**Location:** In `NewMCPServer` function, after the existing tool registration loop (around line 226)

**Acceptance Criteria:**
- [ ] Tool is registered with correct name
- [ ] Description is clear and accurate
- [ ] All parameters defined (task_name, task_xml, project)
- [ ] Required parameters marked correctly
- [ ] Handler linked to `createTaskToolHandler`

**Team Review Questions:**
1. Tool name follows naming convention?
2. Parameter descriptions clear?
3. Required/optional set correctly?
4. Integration with existing code clean?

---

### Task 6.6: Update `toolDescriptions.json` with New Tool

**Status:** BLOCKED (depends on Task 6.5)

**Description:** Add the `tasker_create_task` tool definition to `dist/toolDescriptions.json` for tool discovery and indexing.

**File to Modify:** `D:\servers\tasker-mcp\dist\toolDescriptions.json`

**Entry to Add:**
```json
{
  "tasker_name": "MCP Create Task",
  "name": "tasker_create_task",
  "description": "Create a new Tasker task/profile via XML import. Enables LLMs to programmatically create automations on Android.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "task_name": {
        "type": "string",
        "description": "Name for the new Tasker task"
      },
      "task_xml": {
        "type": "string",
        "description": "Tasker XML definition to import (full TaskerData XML or single Task element)"
      },
      "project": {
        "type": "string",
        "description": "Target project name (default: mcp-server)"
      }
    },
    "required": ["task_name", "task_xml"]
  }
}
```

**Location:** Append to the end of the tools array

**Acceptance Criteria:**
- [ ] JSON is valid (can be parsed)
- [ ] Matches Go tool definition exactly
- [ ] Required fields match
- [ ] Descriptions are consistent
- [ ] Schema follows same format as other tools

**Team Review Questions:**
1. JSON syntax valid?
2. Schema matches tool registration in code?
3. Descriptions clear and helpful?
4. Any inconsistencies with existing tools?

---

### Task 6.7: Build Windows Binary

**Status:** BLOCKED (depends on Task 6.6)

**Description:** Compile the updated Go code into a Windows executable.

**Command:**
```bash
cd D:\servers\tasker-mcp\cmd
go build -o ..\bin\tasker-mcp.exe .
```

**Verification:**
```bash
# Check binary exists
ls -la D:\servers\tasker-mcp\bin\tasker-mcp.exe

# Check version/help
D:\servers\tasker-mcp\bin\tasker-mcp.exe --help
```

**Acceptance Criteria:**
- [ ] Binary compiles without errors
- [ ] Binary exists at expected path
- [ ] Binary is executable
- [ ] Help text displays correctly

**Team Review Questions:**
1. Did the build succeed?
2. Any compiler warnings?
3. Binary size reasonable?
4. Dependencies resolved correctly?

---

### Task 6.8: Restart Proxy and Verify Tool Registration

**Status:** BLOCKED (depends on Task 6.7)

**Description:** Restart the master-mcp-proxy to pick up the new binary and verify the new tool is registered.

**Actions:**
1. Restart master-mcp-proxy (PM2 or systemd)
2. Enable tasker scope: `enable_scopes(["tasker"])`
3. Search for new tool: `search_tools("create_task")`
4. Describe tool: `describe_tools(["tasker_create_task"])`

**Acceptance Criteria:**
- [ ] Proxy restarts without errors
- [ ] tasker scope enables successfully
- [ ] `tasker_create_task` appears in search results
- [ ] Tool description is correct
- [ ] Tool parameters match expected schema

**Team Review Questions:**
1. Did proxy restart cleanly?
2. Tool discovered without issues?
3. Scope system working correctly?
4. Any errors in proxy logs?

---

### Task 6.9: End-to-End Test - Execute Existing Task

**Status:** BLOCKED (depends on Task 6.8)

**Description:** Test that the existing 23 tools still work after our changes.

**Test Command (from Claude):**
```javascript
execute_tool("tasker_flash_text", {text: "E2E Test - Hello from Claude!"})
```

**Acceptance Criteria:**
- [ ] Tool executes without errors
- [ ] Tasker task runs on phone
- [ ] Text flashes on phone screen
- [ ] Response returns to Claude
- [ ] No errors in proxy logs

**Team Review Questions:**
1. Did the task execute successfully?
2. Response time acceptable?
3. Any errors or warnings?
4. Phone showed expected output?

---

### Task 6.10: End-to-End Test - Create New Task

**Status:** BLOCKED (depends on Task 6.9)

**Description:** Test creating a new Tasker task programmatically via the new tool.

**Test Command (from Claude):**
```javascript
execute_tool("tasker_create_task", {
  task_name: "E2E Test Task",
  project: "mcp-server",
  task_xml: `<TaskerData sr="">
    <Task sr="task9999">
      <cdate>1700000000000</cdate>
      <edate>1700000000000</edate>
      <id>9999</id>
      <nme>E2E Test Task</nme>
      <pri>100</pri>
      <Action sr="act0" ve="7">
        <code>547</code>
        <Str sr="arg0">E2E Test Successful!</Str>
        <Int sr="arg1" val="0"/>
      </Action>
    </Task>
  </TaskerData>`
})
```

**Verification:**
1. Check response for success status
2. Open Tasker on phone
3. Look for "E2E Test Task" in tasks list
4. Run the task manually
5. Verify it flashes "E2E Test Successful!"

**Acceptance Criteria:**
- [ ] Tool returns success response
- [ ] Response includes task name
- [ ] Task appears in Tasker
- [ ] Task executes correctly
- [ ] Expected output on phone
- [ ] No errors in any logs

**Team Review Questions:**
1. Was the task created successfully?
2. Did it appear in Tasker UI?
3. Did it execute correctly when run?
4. Response format correct?
5. Any unexpected behaviors?

---

### Task 6.11: Update STATUS.md and HANDOFF.md

**Status:** BLOCKED (depends on Task 6.10)

**Description:** Mark Phase 6 as complete in documentation.

**Files to Update:**
- `STATUS.md` - Check Phase 6 box, add completion notes
- `HANDOFF.md` - Update status to complete, add final summary

**Acceptance Criteria:**
- [ ] All 6 sub-tasks checked in STATUS.md
- [ ] Phase 6 marked complete
- [ ] HANDOFF.md updated with completion summary
- [ ] Success criteria all met
- [ ] Next steps documented (if any)

**Team Review Questions:**
1. All tasks documented?
2. Status accurate?
3. Ready for handoff?
4. Any follow-up work needed?

---

## Testing Checklist (Final)

- [ ] Task 6.1: XML generated and valid
- [ ] Task 6.2: Endpoint working on phone
- [ ] Task 6.3: Go function compiles
- [ ] Task 6.4: Tool handler created
- [ ] Task 6.5: Tool registered
- [ ] Task 6.6: JSON updated
- [ ] Task 6.7: Binary built
- [ ] Task 6.8: Proxy updated
- [ ] Task 6.9: Existing tools work
- [ ] Task 6.10: New task creation works
- [ ] Task 6.11: Docs updated

---

## Success Criteria

Phase 6 is complete when:
- [ ] Claude Code can execute any of the 23 Tasker tools
- [ ] Claude Code can create new Tasker tasks programmatically
- [ ] All communication over Tailscale (no raw IP exposure)
- [ ] API key authentication enforced on both endpoints
- [ ] Error handling returns proper JSON responses
- [ ] All 11 tasks completed and reviewed

---

## Timeline Estimate

| Task | Time | Review Time |
|------|------|-------------|
| 6.1: Generate XML | 15 min | 10 min |
| 6.2: Import & Test | 10 min | 5 min |
| 6.3: Add Go Function | 10 min | 10 min |
| 6.4: Create Handler | 10 min | 10 min |
| 6.5: Register Tool | 5 min | 5 min |
| 6.6: Update JSON | 5 min | 5 min |
| 6.7: Build Binary | 5 min | 5 min |
| 6.8: Restart Proxy | 5 min | 5 min |
| 6.9: Test Execute | 5 min | 5 min |
| 6.10: Test Create | 10 min | 10 min |
| 6.11: Update Docs | 10 min | 5 min |
| **Total** | **~90 min** | **~75 min** |

---

## References

- Team consultation results (Gemini, Perplexity, Opus, Codex)
- Tasker 6.5.11 documentation
- mcp_server.prj.xml (full profile with 23 tools)
- Android 15 compatibility notes
