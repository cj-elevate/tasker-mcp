# Tasker File-Watch Bridge Setup

## Overview

This method allows triggering Tasker tasks by writing commands to a file that Tasker watches. This is more reliable than XML import and works with Tasker's built-in event system.

## Architecture

```
Claude Code → tasker-mcp → HTTP POST → Tasker → Execute Task
                                              ↓
                                        File: /sdcard/Download/tasker_cmd.txt
```

## Tasker Setup

### 1. Create the Command File

On your phone, create an empty file:
- Path: `/sdcard/Download/tasker_cmd.txt`
- Content: Empty (or placeholder like "idle")

### 2. Create File Watcher Event

In Tasker:
1. **Profiles** tab → **+** → **Event** → **File** → **Modified**
2. Set:
   - Path: `/sdcard/Download/tasker_cmd.txt`
   - Clear: Checked (reset trigger after each file change)
3. **New Task** → Name: `MCP File Watch`

### 3. Create File Watch Task

In Tasker, edit the `MCP File Watch` task:

**Action 1: Read File**
- Type: **File** → **Read File**
- Path: `/sdcard/Download/tasker_cmd.txt`
- To Variable: `%cmd`

**Action 2: Check Content**
- Type: **Task** → **If**
- Condition: `%cmd ~ ?` (contains any text)

**Action 3: Run Named Task**
- Type: **Task** → **Run Task**
- Name: Use `%cmd` as the task name
- Parameter: (optional) Use `%par1`, `%par2` for parameters

**Action 4: Clear File**
- Type: **File** → **Write File**
- Path: `/sdcard/Download/tasker_cmd.txt`
- Text: Empty

**Action 5: End If**
- Type: **Task** → **End If**

### 4. Test the Setup

From your computer:
```bash
echo "Test Task" > /sdcard/Download/tasker_cmd.txt
```

The task named "Test Task" should execute on your phone.

## MCP Integration

The tasker-mcp server can trigger tasks via:

```bash
# Using the MCP tool
execute_tool("tasker.tasker_run_task", {
  "task": "MyTaskName",
  "param1": "value1",
  "param2": "value2"
})
```

Or via direct HTTP (if using SSE mode):
```bash
curl -X POST http://192.168.1.10:1821/run_task \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"task": "MyTaskName", "param1": "value1"}'
```

## Passing Parameters

To pass parameters to Tasker tasks:

### Option 1: JSON in File
Write JSON to the command file:
```json
{"task": "MyTask", "param1": "value1"}
```

Parse in Tasker using **Variables** → **Variable Split**.

### Option 2: Space-Separated
Format: `TaskName param1 param2`
Use **Variable Split** in Tasker with space as separator.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Task not executing | Check Tasker log for errors |
| File not updated | Verify path is correct and accessible |
| Multiple triggers | Enable "Clear" on File Modified event |
| Permission denied | Grant Tasker storage permissions |

## Security Notes

- **Tailscale Only**: The Tasker HTTP endpoint should only be accessible via Tailscale
- **API Key**: Always use the `--tasker-api-key` parameter
- **Localhost**: Never bind SSE server to `0.0.0.0`
