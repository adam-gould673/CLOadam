---
name: create-hook
description: Create hooks for Claude Code automation. Covers ALL 14 hook events, ALL 6 hook locations (settings.json, frontmatter, plugins), ALL 3 hook types (prompt, command, agent), async hooks, input modification, and decision control. USE WHEN user says 'create a hook', 'add a hook', 'automate when', 'trigger when', 'run automatically', 'after writing', 'before commit', 'validate output', 'add automation to skill'.
---

# Create Hook

Hooks are automation rules that fire at specific points in Claude Code's lifecycle. Set them once, they run every time that event fires.

**Key insight:** Hooks make Claude proactive, not just reactive. They're the automation layer that turns skills into self-validating, self-correcting systems.

**Source of truth:** [Official Claude Code Hooks Reference](https://code.claude.com/docs/en/hooks)

---

## 6 Hook Locations

| Location | Scope | Shareable? | Best For |
|----------|-------|-----------|----------|
| `~/.claude/settings.json` | All your projects (global) | No -- local to your machine | Personal automation across all projects |
| `.claude/settings.json` | Single project | Yes -- commit to repo | Project-wide automation, team-shared hooks |
| `.claude/settings.local.json` | Single project, only you | No -- gitignored | Personal overrides for a project |
| Managed policy settings | Organization-wide | Yes -- admin-controlled | Enterprise governance |
| Plugin `hooks/hooks.json` | When plugin is enabled | Yes -- bundled with plugin | Plugin-specific automation |
| Skill/Agent frontmatter | While component is active | Yes -- defined in the file | Scoped automation that auto-cleans up |

**Rule:** If a hook only matters when a specific skill/agent runs, put it in frontmatter. If it matters all the time, put it in settings.json.

---

## 3 Hook Handler Types

| Type | What It Does | Cost | Default Timeout | Use When |
|------|-------------|------|----------------|----------|
| **command** | Runs a shell script. Receives JSON on stdin | Free (no LLM) | 600s | Linting, formatting, file operations, deterministic checks |
| **prompt** | Single-turn LLM evaluation. Returns `{ok: true/false}` | Small (fast model) | 30s | Quality checks, content review, judgment calls |
| **agent** | Multi-turn subagent with tool access (Read, Grep, Glob). Up to 50 turns | Higher (spawns subagent) | 60s | Validation requiring file inspection, multi-step verification |

### Common Fields (All Types)

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | `"command"`, `"prompt"`, or `"agent"` |
| `timeout` | No | Seconds before canceling (defaults above) |
| `statusMessage` | No | Custom spinner message while hook runs |
| `once` | No | If `true`, runs only once per session. Skills/commands only, NOT agents |

### Command-Only Fields

| Field | Required | Description |
|-------|----------|-------------|
| `command` | Yes | Shell command to execute |
| `async` | No | If `true`, runs in background without blocking Claude |

### Prompt/Agent-Only Fields

| Field | Required | Description |
|-------|----------|-------------|
| `prompt` | Yes | Prompt text. Use `$ARGUMENTS` as placeholder for hook input JSON |
| `model` | No | Model to use. Defaults to a fast model |

---

## All 14 Hook Events

### Phase 1: Session Setup

#### 1. SessionStart

**When:** Session begins or resumes.
**Can block:** No.
**Matcher values:** `startup`, `resume`, `clear`, `compact`.
**Stdout behavior:** Added as context Claude can see.

**Special:** Has access to `$CLAUDE_ENV_FILE` for persisting environment variables to all subsequent Bash commands.

**Input fields:** `source`, `model`, optionally `agent_type`.

**Decision control:**
- `additionalContext` -- string added to Claude's context

```yaml
# Load context on every session start
hooks:
  SessionStart:
    - hooks:
        - type: command
          command: "git status --short && echo '---' && cat TODO.md"
```

```yaml
# One-time setup (skills/commands only)
hooks:
  SessionStart:
    - hooks:
        - type: command
          command: "cat .claude/skills/my-skill/references/context.md"
          once: true
```

---

### Phase 2: The Agentic Loop

#### 2. UserPromptSubmit

**When:** User sends a message, before Claude processes it.
**Can block:** Yes -- `decision: "block"` prevents processing and erases the prompt.
**Matcher:** None -- always fires on every prompt.
**Stdout behavior:** Added as context Claude can see.

**Input fields:** `prompt` (the user's text).

**Decision control:**
- `decision: "block"` + `reason` -- blocks the prompt
- `additionalContext` -- string added to context
- Plain text stdout is also added as context

```yaml
# Add project context to every prompt
hooks:
  UserPromptSubmit:
    - hooks:
        - type: command
          command: "echo 'Current branch:' && git branch --show-current"
```

#### 3. PreToolUse

**When:** Before a tool call executes.
**Can block:** Yes -- `permissionDecision: "deny"` blocks the tool call.
**Matcher:** Tool name -- `Bash`, `Write`, `Edit`, `Read`, `Glob`, `Grep`, `Task`, `WebFetch`, `WebSearch`, MCP tools.

**Input fields:** `tool_name`, `tool_input` (schema varies by tool), `tool_use_id`.

**Decision control (uses `hookSpecificOutput`):**
- `permissionDecision` -- `"allow"` (bypass permissions), `"deny"` (block), `"ask"` (prompt user)
- `permissionDecisionReason` -- explanation
- `updatedInput` -- modify the tool's input parameters before execution
- `additionalContext` -- string added to Claude's context

```yaml
# Block dangerous bash commands
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: ".claude/hooks/block-rm.sh"
```

```json
// Modify tool input before execution
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "updatedInput": {
      "command": "npm run lint -- --fix"
    }
  }
}
```

#### 4. PermissionRequest

**When:** A permission dialog is about to show to the user.
**Can block:** Yes -- `behavior: "deny"` denies permission.
**Matcher:** Tool name (same as PreToolUse).

**Input fields:** `tool_name`, `tool_input`, `permission_suggestions` (array of "always allow" options).

**Decision control (uses `hookSpecificOutput`):**
- `decision.behavior` -- `"allow"` or `"deny"`
- `decision.updatedInput` -- modify tool input (allow only)
- `decision.updatedPermissions` -- apply permission rule updates (allow only)
- `decision.message` -- tell Claude why denied (deny only)
- `decision.interrupt` -- if `true`, stops Claude (deny only)

```yaml
# Auto-approve test commands
hooks:
  PermissionRequest:
    - matcher: "Bash(npm test*)"
      hooks:
        - type: command
          command: ".claude/hooks/approve-tests.sh"
```

#### 5. PostToolUse

**When:** After a tool call succeeds.
**Can block:** No (already happened). But `decision: "block"` feeds reason back to Claude.
**Matcher:** Tool name (same as PreToolUse).

**Input fields:** `tool_name`, `tool_input`, `tool_response`, `tool_use_id`.

**Decision control:**
- `decision: "block"` + `reason` -- feedback to Claude
- `additionalContext` -- added to Claude's context
- `updatedMCPToolOutput` -- replace MCP tool output (MCP tools only)

```yaml
# Auto-format after writing files
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: command
          command: "prettier --write \"$CLAUDE_TOOL_INPUT_FILE_PATH\""
```

```yaml
# Quality check after writing
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: "Check for AI-isms (delve, utilize, landscape). If found, rewrite in plain language."
```

#### 6. PostToolUseFailure

**When:** After a tool call fails.
**Can block:** No (already failed).
**Matcher:** Tool name (same as PreToolUse).

**Input fields:** `tool_name`, `tool_input`, `tool_use_id`, `error` (string), `is_interrupt` (boolean).

**Decision control:**
- `additionalContext` -- context for Claude alongside the error

```yaml
# Log failures and add context
hooks:
  PostToolUseFailure:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "echo 'Command failed. Check if dependencies are installed.' >&2"
```

#### 7. Notification

**When:** Claude Code sends a notification.
**Can block:** No.
**Matcher values:** `permission_prompt`, `idle_prompt`, `auth_success`, `elicitation_dialog`.

**Input fields:** `message`, `title` (optional), `notification_type`.

**Decision control:**
- `additionalContext` -- added to Claude's context

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [{
          "type": "command",
          "command": "/path/to/permission-alert.sh"
        }]
      }
    ]
  }
}
```

#### 8. SubagentStart

**When:** A subagent is spawned via the Task tool.
**Can block:** No.
**Matcher values:** Agent type -- `Bash`, `Explore`, `Plan`, or custom agent names.

**Input fields:** `agent_id`, `agent_type`.

**Decision control:**
- `additionalContext` -- injected into the subagent's context

```yaml
# Inject security guidelines into subagents
hooks:
  SubagentStart:
    - hooks:
        - type: command
          command: "echo 'Follow security guidelines. Do not write to production files.'"
```

#### 9. SubagentStop

**When:** A subagent finishes.
**Can block:** Yes -- `decision: "block"` prevents subagent from stopping.
**Matcher values:** Agent type (same as SubagentStart).

**Input fields:** `stop_hook_active`, `agent_id`, `agent_type`, `agent_transcript_path`.

**Decision control:** Same as Stop (see below).

```yaml
# Validate subagent output quality
hooks:
  SubagentStop:
    - matcher: "Explore"
      hooks:
        - type: prompt
          prompt: "Check if the research agent found comprehensive results. If not, continue searching."
```

#### 10. Stop

**When:** Claude finishes responding (not on user interrupt).
**Can block:** Yes -- `decision: "block"` forces Claude to continue.
**Matcher:** None -- always fires.

**Input fields:** `stop_hook_active` (boolean -- `true` if Claude is already continuing from a Stop hook. CHECK THIS to prevent infinite loops).

**Decision control:**
- `decision: "block"` + `reason` -- prevents stopping, reason tells Claude why to continue

```yaml
# Completion validator
hooks:
  Stop:
    - hooks:
        - type: prompt
          prompt: "Before finishing, verify: (1) all requested deliverables exist, (2) no placeholder text remains. If anything is missing, continue working."
```

**WARNING:** Always check `stop_hook_active` in Stop hooks to prevent infinite loops. If Claude is already continuing from a Stop hook, don't block again.

#### 11. TeammateIdle

**When:** An agent team teammate is about to go idle.
**Can block:** Yes -- exit code 2 only (no JSON decision control).
**Matcher:** None -- always fires.

**Input fields:** `teammate_name`, `team_name`.

**Decision control:** Exit code 2 blocks (stderr fed back as feedback). No JSON decision support. No prompt/agent hooks.

```bash
#!/bin/bash
# Require build artifact before teammate stops
if [ ! -f "./dist/output.js" ]; then
  echo "Build artifact missing. Run the build before stopping." >&2
  exit 2
fi
exit 0
```

#### 12. TaskCompleted

**When:** A task is being marked as completed (by TaskUpdate tool or when teammate finishes with in-progress tasks).
**Can block:** Yes -- exit code 2 only.
**Matcher:** None -- always fires.

**Input fields:** `task_id`, `task_subject`, `task_description` (optional), `teammate_name` (optional), `team_name` (optional).

**Decision control:** Exit code 2 blocks (stderr fed back as feedback). No JSON decision support.

```bash
#!/bin/bash
# Require tests pass before marking task done
if ! npm test 2>&1; then
  echo "Tests not passing. Fix failing tests before completing task." >&2
  exit 2
fi
exit 0
```

---

### Phase 3: Session Teardown

#### 13. PreCompact

**When:** Before context compaction.
**Can block:** No.
**Matcher values:** `manual`, `auto`.

**Input fields:** `trigger`, `custom_instructions` (for manual, contains user's `/compact` input).

```yaml
# Save important context before compaction
hooks:
  PreCompact:
    - hooks:
        - type: command
          command: ".claude/hooks/save-pre-compact-context.sh"
```

#### 14. SessionEnd

**When:** Session terminates.
**Can block:** No.
**Matcher values:** `clear`, `logout`, `prompt_input_exit`, `bypass_permissions_disabled`, `other`.

**Input fields:** `reason`.

```yaml
# Log session stats
hooks:
  SessionEnd:
    - hooks:
        - type: command
          command: ".claude/hooks/log-session-stats.sh"
```

---

## Matcher Reference

Matchers filter WHICH tool/event triggers the hook. They use **regex** syntax.

### Which Events Support Matchers

| Event | What Matcher Filters | Example Values |
|-------|---------------------|----------------|
| PreToolUse, PostToolUse, PostToolUseFailure, PermissionRequest | Tool name | `Bash`, `Write`, `Edit\|Write`, `mcp__memory__.*` |
| SessionStart | How session started | `startup`, `resume`, `clear`, `compact` |
| SessionEnd | Why session ended | `clear`, `logout`, `prompt_input_exit` |
| Notification | Notification type | `permission_prompt`, `idle_prompt`, `auth_success` |
| SubagentStart, SubagentStop | Agent type | `Bash`, `Explore`, `Plan`, custom names |
| PreCompact | What triggered compaction | `manual`, `auto` |
| UserPromptSubmit, Stop, TeammateIdle, TaskCompleted | **No matcher support** | Always fires |

### Common Tool Matchers

| Matcher | Matches | Use Case |
|---------|---------|----------|
| `Write` | Write tool only | Post-write quality check |
| `Edit` | Edit tool only | Post-edit validation |
| `Write\|Edit` | Write OR Edit | Any file modification |
| `Bash` | All Bash commands | Command safety gate |
| `Bash(npm test*)` | Only npm test commands | Auto-approve tests |
| `Bash(git*)` | Only git commands | Git-specific automation |
| `Read` | Read tool | Track file access |
| `mcp__memory__.*` | All memory MCP tools | MCP server automation |
| `mcp__.*__write.*` | Any MCP write tool | Cross-server write validation |
| `.*` or `*` or omit | ALL tools | Use sparingly |

---

## Async Hooks

Set `"async": true` on command hooks to run in the background without blocking Claude. Only `type: "command"` supports async.

**Behavior:** Claude continues immediately. When the hook finishes, output is delivered on the next conversation turn. Decision fields (`decision`, `permissionDecision`, `continue`) have no effect since the action already proceeded.

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/run-tests-async.sh",
        "async": true,
        "timeout": 300
      }]
    }]
  }
}
```

**Use for:** Long-running tasks (test suites, deployments, external API calls) that shouldn't block Claude.

---

## Exit Codes (Command Hooks)

| Exit Code | Meaning | What Happens |
|-----------|---------|-------------|
| **0** | Success | Action proceeds. Stdout parsed for JSON output |
| **2** | Blocking error | Action blocked. Stderr fed to Claude as error message |
| **Other** | Non-blocking error | Stderr shown in verbose mode. Execution continues |

### Exit Code 2 Behavior Per Event

| Event | What Happens on Exit 2 |
|-------|----------------------|
| PreToolUse | Blocks the tool call |
| PermissionRequest | Denies the permission |
| UserPromptSubmit | Blocks prompt processing, erases prompt |
| Stop | Prevents Claude from stopping |
| SubagentStop | Prevents subagent from stopping |
| TeammateIdle | Prevents teammate from going idle |
| TaskCompleted | Prevents task from being marked complete |
| PostToolUse | Shows stderr to Claude (tool already ran) |
| PostToolUseFailure | Shows stderr to Claude (tool already failed) |
| Notification, SubagentStart, SessionStart, PreCompact, SessionEnd | Shows stderr to user only |

---

## Common Input Fields (All Events)

Every hook receives these fields via stdin as JSON:

| Field | Description |
|-------|-------------|
| `session_id` | Current session identifier |
| `transcript_path` | Path to conversation JSONL |
| `cwd` | Current working directory |
| `permission_mode` | `"default"`, `"plan"`, `"acceptEdits"`, `"dontAsk"`, or `"bypassPermissions"` |
| `hook_event_name` | Name of the event that fired |

Plus event-specific fields documented in each event section above.

---

## Environment Variables

| Variable | Available In | Description |
|----------|-------------|-------------|
| `$CLAUDE_PROJECT_DIR` | All hooks | Project root. Use for script paths: `"$CLAUDE_PROJECT_DIR"/.claude/hooks/my-script.sh` |
| `$CLAUDE_CODE_REMOTE` | All hooks | `"true"` in remote/web environments |
| `$CLAUDE_ENV_FILE` | SessionStart only | File path to write `export` statements for persisting env vars |
| `${CLAUDE_PLUGIN_ROOT}` | Plugin hooks | Plugin's root directory |

---

## The 4-Phase Interview Process

### Phase 1: SCOPE
Ask: "Should this run all the time, or only when a specific skill/agent/command is active?"

| Answer | Location |
|--------|----------|
| "All the time" / "Every project" | `~/.claude/settings.json` (global user) |
| "This project" / "Team should have it" | `.claude/settings.json` (project) |
| "Just me, this project" | `.claude/settings.local.json` (local) |
| "Only when [skill] runs" | Frontmatter in the skill |
| "Only when [agent] runs" | Frontmatter in the agent |

### Phase 2: TRIGGER
Ask: "When exactly should this fire? Before something, after something, when Claude stops?"

| User Says | Event | Needs Matcher? |
|-----------|-------|----------------|
| "Before running a command" | `PreToolUse` | Yes -- `Bash` |
| "Before Claude writes a file" | `PreToolUse` | Yes -- `Write` |
| "Block dangerous commands" | `PreToolUse` | Yes -- `Bash` |
| "Auto-approve safe operations" | `PermissionRequest` | Yes -- tool name |
| "After writing/editing a file" | `PostToolUse` | Yes -- `Write\|Edit` |
| "When a tool fails" | `PostToolUseFailure` | Yes -- tool name |
| "When Claude finishes" | `Stop` | No |
| "When an agent finishes" | `SubagentStop` | Optional -- agent type |
| "When I send a message" | `UserPromptSubmit` | No |
| "When session starts" | `SessionStart` | Optional -- `startup\|resume` |
| "When a notification fires" | `Notification` | Optional -- notification type |
| "When a subagent starts" | `SubagentStart` | Optional -- agent type |
| "Before teammate stops working" | `TeammateIdle` | No |
| "Before a task is marked done" | `TaskCompleted` | No |
| "Before context compaction" | `PreCompact` | Optional -- `manual\|auto` |
| "When session ends" | `SessionEnd` | Optional -- reason |

### Phase 3: ACTION
Ask: "What should happen? Does Claude need to think, or should a script just run?"

| User Says | Hook Type | Why |
|-----------|-----------|-----|
| "Check if...", "Validate...", "Make sure..." | **prompt** | Needs Claude's judgment |
| "Run this command", "Lint", "Format" | **command** | Deterministic, no LLM cost |
| "Should run in background" | **command** with `async: true` | Non-blocking |
| "Need to read files to verify" | **agent** | Multi-step with tool access |
| Not sure | **prompt** (default) | Safest default |

**Note:** TeammateIdle and TaskCompleted only support command hooks (exit code 2 to block).

### Phase 4: BUILD + VALIDATE
1. Write the hook in the correct location
2. Validate syntax (see checklist below)
3. Test by triggering the event
4. Run `claude --debug` to see hook execution details

---

## Frontmatter Hook Syntax

### In a Skill

```yaml
---
name: my-skill
description: Does something useful
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: "Validate the output quality."
  Stop:
    - hooks:
        - type: prompt
          prompt: "Verify all deliverables are complete before finishing."
---
```

### In an Agent

```yaml
---
name: my-agent
description: Autonomous worker
model: sonnet
tools: [Read, Write, Edit, Glob, Grep, Bash]
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: "Verify output matches source material."
  Stop:
    - hooks:
        - type: prompt
          prompt: "Check all tasks are complete. List any gaps."
---
```

**Agent-specific rules:**
- `once: true` does NOT work in agents
- `Stop` hooks auto-convert to `SubagentStop` at runtime
- Agents run in isolated context -- hooks can't see the parent session

### In a Command

```yaml
---
name: deploy
description: Deploy to production
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: prompt
          prompt: "Check if this command could affect production. Confirm with user."
---
```

---

## settings.json Syntax

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/validate-bash.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if a skill was just created. If so, update CLAUDE.md routing."
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Verify all tasks complete before finishing."
          }
        ]
      }
    ]
  }
}
```

---

## Pattern Library

### Quality Gate (Post-Write)
```yaml
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: "Review what was just written. Check for: (1) AI-isms like 'delve', 'utilize', 'landscape', (2) passive voice, (3) unnecessary hedging. Rewrite any violations."
```

### Safety Gate (Pre-Bash)
```yaml
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: ".claude/hooks/block-destructive.sh"
```

### Auto-Approve Tests
```json
{
  "hooks": {
    "PermissionRequest": [{
      "matcher": "Bash(npm test*)",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/approve-tests.sh"
      }]
    }]
  }
}
```

### Completion Validator (Stop)
```yaml
hooks:
  Stop:
    - hooks:
        - type: prompt
          prompt: "Before finishing, verify: (1) all requested deliverables exist, (2) YAML frontmatter is valid, (3) no placeholder text remains. If anything is missing, continue working."
```

### One-Time Context Load
```yaml
hooks:
  SessionStart:
    - hooks:
        - type: command
          command: "cat .claude/skills/my-skill/references/context.md"
          once: true
```

### Auto-Format (Post-Write)
```yaml
hooks:
  PostToolUse:
    - matcher: "Write"
      hooks:
        - type: command
          command: "prettier --write \"$CLAUDE_TOOL_INPUT_FILE_PATH\""
```

### Source Fidelity Check (Agent)
```yaml
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: agent
          prompt: "Read the source material and the output just written. Verify all claims are supported by the source. Flag any invented content."
```

### Background Test Runner (Async)
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/run-tests-async.sh",
        "async": true,
        "timeout": 300
      }]
    }]
  }
}
```

### Task Completion Gate
```bash
#!/bin/bash
# .claude/hooks/require-tests.sh
if ! npm test 2>&1; then
  echo "Tests not passing. Fix before completing task." >&2
  exit 2
fi
exit 0
```

### Routing Auto-Update (Global)
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "prompt",
        "prompt": "Check if a skill was just created or renamed in .claude/skills/. If so, update CLAUDE.md routing table."
      }]
    }]
  }
}
```

### Persist Environment Variables (SessionStart)
```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=production' >> "$CLAUDE_ENV_FILE"
  echo 'export DEBUG_LOG=true' >> "$CLAUDE_ENV_FILE"
fi
exit 0
```

---

## Validation Checklist

After creating any hook, verify:

- [ ] **Correct location** -- Global in settings.json OR scoped in frontmatter (not both for same concern)
- [ ] **Correct event** -- Matches the lifecycle point you want
- [ ] **Matcher is appropriate** -- Required for tool events, optional for others, not supported for Stop/UserPromptSubmit/TeammateIdle/TaskCompleted
- [ ] **Matcher is specific** -- Avoid `.*` unless you truly want every tool
- [ ] **Hook type matches need** -- prompt (judgment), command (script), agent (multi-step)
- [ ] **TeammateIdle/TaskCompleted use command only** -- These only support exit code 2 blocking
- [ ] **Prompt is specific** -- Tells Claude exactly WHAT to check and WHAT to do about it
- [ ] **`once` used correctly** -- Only in skills/commands, NEVER in agents
- [ ] **Stop hook checks `stop_hook_active`** -- Prevents infinite loops
- [ ] **Async only on command hooks** -- prompt/agent don't support async
- [ ] **Scripts use `$CLAUDE_PROJECT_DIR`** -- For reliable path resolution
- [ ] **No duplicate hooks** -- Same concern not covered in both settings.json AND frontmatter
- [ ] **Tested** -- Triggered the event and confirmed with `claude --debug`

---

## Common Mistakes

1. **Hook in wrong location** -- Quality check for one skill shouldn't be global
2. **Using command when you need prompt** -- If Claude needs judgment, use prompt
3. **Using prompt when command is faster** -- Linting, formatting = command (free)
4. **Matcher on unsupported event** -- Stop, UserPromptSubmit, TeammateIdle, TaskCompleted don't have matchers
5. **`once: true` on agent** -- Agents don't support `once`
6. **Infinite Stop loop** -- Not checking `stop_hook_active` causes Claude to never stop
7. **Vague prompt** -- "Check the output" is useless. Specify WHAT to check and WHAT action to take
8. **Too many global hooks** -- Every global hook fires every session. Keep settings.json lean
9. **Agent Stop not converting** -- Stop hooks in agent frontmatter auto-convert to SubagentStop
10. **Duplicate coverage** -- Same check in settings.json AND frontmatter = fires twice
11. **Async on prompt/agent** -- Only command hooks support `async: true`
12. **Using deprecated PreToolUse fields** -- Use `hookSpecificOutput.permissionDecision`, not top-level `decision`

---

## Decision Flowchart

```
WHERE should it live?
├── All projects → ~/.claude/settings.json
├── This project, shared → .claude/settings.json
├── This project, personal → .claude/settings.local.json
├── Only when [skill] active → Skill frontmatter
├── Only when [agent] active → Agent frontmatter
└── Plugin → hooks/hooks.json

WHEN should it fire?
├── Before a tool runs → PreToolUse (matcher: tool name)
├── When permission dialog shows → PermissionRequest (matcher: tool name)
├── After a tool succeeds → PostToolUse (matcher: tool name)
├── After a tool fails → PostToolUseFailure (matcher: tool name)
├── When Claude finishes → Stop (no matcher)
├── When subagent starts → SubagentStart (matcher: agent type)
├── When subagent finishes → SubagentStop (matcher: agent type)
├── When user sends message → UserPromptSubmit (no matcher)
├── When session starts → SessionStart (matcher: startup|resume)
├── When notification fires → Notification (matcher: type)
├── Before teammate goes idle → TeammateIdle (no matcher, exit code 2 only)
├── Before task marked done → TaskCompleted (no matcher, exit code 2 only)
├── Before context compaction → PreCompact (matcher: manual|auto)
└── When session ends → SessionEnd (matcher: reason)

WHAT should happen?
├── Run a script → command (free, fast)
├── Run in background → command + async: true
├── Claude judges/decides → prompt (small cost)
├── Multi-step file verification → agent (higher cost)
└── TeammateIdle/TaskCompleted → command only (exit code 2)
```

---

**Location:** `.claude/skills/create-hook/SKILL.md`
**Source:** [Official Hooks Reference](https://code.claude.com/docs/en/hooks)
**Reference:** Load this skill when building hooks into any skill, agent, or command
**Works with:** `create-skill`, `create-agent` (their hook phases reference this knowledge)
**Last updated:** 2026-02-08
