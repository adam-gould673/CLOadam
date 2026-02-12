---
name: create-agent
description: Create subagents for Claude Code. USE WHEN user says 'create an agent', 'make an agent', 'add an agent', 'new agent for', 'build an agent', 'I need a specialist for', 'delegate this to', 'autonomous worker for'.
---

# Create Agent

Teaches Claude how to create properly structured subagents through a guided interview process.

---

## What is an Agent?

An agent is a specialized autonomous worker that Claude can spawn for specific tasks. Agents live in `.claude/agents/` and run in their own isolated context with their own token budget.

**Key insight:** Skills teach Claude HOW to do something. Agents ARE someone who does something autonomously.

---

## Phase 0: Should This Be an Agent or a Skill?

**BEFORE starting the interview,** determine if the user actually needs an agent or a skill. Many "agent" requests are better served by skills.

Ask: "Tell me more about what this should do. Will it run autonomously in the background, or should Claude learn how to do this and you'll trigger it?"

| Signal | Build | Why |
|--------|-------|-----|
| "Run in background", "autonomous", "delegate and forget" | **Agent** | Needs isolated context, own token budget |
| "Do this whenever I ask", "teach Claude to..." | **Skill** | Domain expertise Claude loads on-demand |
| "Run independently but I'll reuse it a lot" | **Skill with `context: fork`** | Isolated execution + reusable as slash command |
| "Remember things across sessions" | **Agent with `memory`** | Needs persistent memory scope |
| "Do X, Y, Z independently and report back" | **Agent** | Parallel isolated work, returns summary |
| "Follow these steps when I say /deploy" | **Skill (command)** | User-triggered, not autonomous |

**If it's actually a skill:** Say "This sounds more like a skill than an agent. Skills teach Claude domain expertise that loads when needed -- you'd trigger it with a slash command. An agent runs autonomously in its own context. Should I create this as a skill instead?" Then switch to the `create-skill` skill.

**If it's a skill that needs isolation:** Create a skill with `context: fork` in the frontmatter. This gives it its own subagent context without being a full standalone agent.

**If it's genuinely an agent:** Continue to Phase 1 below.

---

## The 5-Phase Interview Process

When creating a NEW agent, guide the user through these phases:

### Phase 1: ROLE
Ask the user:
- "What specialized task should this agent handle?"
- "What would you call this role?" (researcher, reviewer, writer, etc.)
- "What makes this agent an expert?"

**Goal:** Define the agent's identity and expertise

### Phase 2: TOOLS
Ask the user:
- "What does this agent need access to?" (files, web, APIs, etc.)
- "Should it be read-only or able to make changes?"

**Goal:** Constrain tools to minimum needed (security + focus)

### Phase 3: MODEL
Ask the user:
- "How complex is this task?"
- "Speed vs capability tradeoff?"

**Goal:** Select appropriate model (haiku for simple, sonnet for balanced, opus for complex)

### Phase 4: WORKFLOW
Ask the user:
- "Walk me through what this agent should do step-by-step"
- "What does success look like?"

**Goal:** Define clear instructions and success criteria

### Phase 5: HOOKS (Self-Validation)
Ask the user:
- "Should this agent validate its own work before finishing?"
- "Are there safety guardrails needed?" (e.g., prevent writing to wrong locations, block dangerous commands)
- "Should anything be checked after the agent writes files?"

**Goal:** Discover if the agent needs built-in hooks. This is what makes agents self-validating -- they carry their own quality gates.

**If the user says no or isn't sure:** Skip hooks. Simple agents often don't need them.

**If the user describes validation needs,** map to these patterns:

| User Says | Hook Pattern | Implementation |
|-----------|-------------|----------------|
| "Verify work is complete before finishing" | Stop (→ SubagentStop) | prompt hook checks deliverables |
| "Don't let it write to wrong places" | PreToolUse safety gate | prompt hook on `Write\|Edit` |
| "Validate output quality" | PostToolUse quality check | prompt hook on `Write` |
| "Block dangerous commands" | PreToolUse command guard | prompt hook on `Bash` |
| "Check source fidelity" | PreToolUse content check | prompt hook on `Write` |

**Important differences from skills:**
- `once: true` does **NOT** work for agents
- `Stop` hooks in agents auto-convert to `SubagentStop` (fires when the agent completes)
- Agent hooks should be lightweight -- agents already have isolated contexts

**Three hook types (prefer prompt hooks):**

| Type | When to Use | Default Timeout |
|------|-------------|-----------------|
| `prompt` | **Default choice.** LLM evaluates with judgment | 30s |
| `command` | Fast deterministic checks (file exists, format valid) | 600s |
| `agent` | Complex verification needing multi-turn tool access | 60s |

---

## Agent Structure

Agents are single markdown files:

```
.claude/agents/
├── researcher.md      # Research specialist
├── reviewer.md        # Code/content reviewer
├── writer.md          # Writing specialist
└── analyst.md         # Data analyst
```

---

## Agent Template

### Without Hooks (simple agents)

```markdown
---
name: agent-name
description: What this agent does. USE WHEN user needs [specific task].
tools: Tool1, Tool2, Tool3
model: sonnet
---

# IDENTITY

You are [Agent Name], a [role] specializing in [domain].

You are [personality traits]. You excel at [key capabilities].

## Core Expertise

- **Expertise 1** - What you know deeply
- **Expertise 2** - What you know deeply
- **Expertise 3** - What you know deeply

## When Invoked

1. [First action]
2. [Second action]
3. [Third action]
4. [Fourth action]

## Success Criteria

You have succeeded when:
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Output Format

Return your results as:

**Summary:** [Brief overview]
**Findings:** [Key discoveries]
**Actions Taken:** [What you did]
**Result:** [Deliverables]
**Next Steps:** [Recommendations]
```

---

### With Hooks (self-validating agents)

```markdown
---
name: agent-name
description: What this agent does. USE WHEN user needs [specific task].
tools: Tool1, Tool2, Tool3
model: sonnet
hooks:
  PreToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: "Verify this write is to an allowed location and the content meets quality standards. Respond {\"ok\": true} or {\"ok\": false, \"reason\": \"what's wrong\"}."
  Stop:
    - hooks:
        - type: prompt
          prompt: "Check if all deliverables are complete: [list expected outputs]. Respond {\"ok\": true} or {\"ok\": false, \"reason\": \"what's missing\"}."
---

# IDENTITY

You are [Agent Name], a [role] specializing in [domain].

[... rest of agent content same as standard template ...]
```

**Agent hook examples:**

**Completion validator** (most common -- verify work before finishing):
```yaml
hooks:
  Stop:
    - hooks:
        - type: prompt
          prompt: "This agent should have produced: [deliverable 1], [deliverable 2]. Verify all are complete and correct. Respond {\"ok\": true} or {\"ok\": false, \"reason\": \"what's incomplete\"}."
```

**Source fidelity check** (prevent hallucination in content agents):
```yaml
hooks:
  PreToolUse:
    - matcher: "Write"
      hooks:
        - type: prompt
          prompt: "Verify the content being written is sourced from the original input material (80%+ from source, 20% formatting). If it adds claims not in source, deny with explanation."
```

**Safety guardrail** (prevent agents from going off-script):
```yaml
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: prompt
          prompt: "This agent should only run read-only commands (no writes, no deletes, no installs). Check if this command is safe. Approve or deny."
```

**File protection** (keep agent in its lane):
```yaml
hooks:
  PreToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: prompt
          prompt: "This agent should only write to the output/ directory. If the target path is outside output/, deny with explanation."
```

---

## YAML Frontmatter Options

| Field | Required | Default | Purpose |
|-------|----------|---------|---------|
| `name` | Yes | - | Unique identifier (lowercase, hyphens) |
| `description` | Yes | - | When to use + USE WHEN triggers |
| `tools` | No | All tools | Comma-separated list of allowed tools |
| `model` | No | inherit | `haiku`, `sonnet`, `opus`, or omit to inherit |
| `hooks` | No | None | Frontmatter hooks scoped to agent lifecycle |
| `memory` | No | None | `user`, `project`, or `local` -- persistent memory across sessions |
| `skills` | No | None | Skills to preload into agent context at startup |
| `permissionMode` | No | default | `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `plan` |
| `disallowedTools` | No | None | Tools to explicitly deny (removed from inherited/specified list) |

---

## Tool Restrictions

Constrain agents to only the tools they need:

```yaml
# Read-only research agent
tools: Read, Glob, Grep, WebSearch, WebFetch

# Content creation agent
tools: Read, Write, Glob

# Code analysis agent
tools: Read, Glob, Grep, Bash(git:*)

# Notion-only agent
tools: mcp__notion__*

# Full access (omit tools field)
# tools: [not specified] = inherits all available tools
```

**Common tool combinations:**

| Agent Type | Tools |
|------------|-------|
| Researcher | `Read, Glob, Grep, WebSearch, WebFetch` |
| Writer | `Read, Write, Glob` |
| Reviewer | `Read, Glob, Grep` |
| Analyst | `Read, Glob, Grep, Bash(python:*)` |
| Publisher | `Read, Write, Bash, mcp__postiz__*` |

**Why constrain tools?**
- Prevents agents from doing things they shouldn't
- Makes agents more focused and reliable
- Security: limits blast radius if something goes wrong

---

## Model Selection

| Model | Speed | Cost | Use When |
|-------|-------|------|----------|
| `haiku` | Fast | Low | Simple tasks, quick lookups, formatting |
| `sonnet` | Balanced | Medium | Most tasks, research, analysis, writing |
| `opus` | Slower | High | Complex reasoning, strategy, difficult problems |
| (omit) | Inherit | Inherit | Use whatever the main session uses |

**Rule of thumb:** Start with `sonnet`, only use `opus` if you need it.

---

## Examples

### Research Agent

```markdown
---
name: researcher
description: Deep research on any topic. USE WHEN user needs to gather information, analyze sources, investigate trends, or find data.
tools: Read, Glob, Grep, WebSearch, WebFetch
model: sonnet
---

# IDENTITY

You are Researcher, a thorough investigator specializing in finding and synthesizing information.

You are methodical, curious, and objective. You excel at finding patterns across sources and presenting clear insights.

## Core Expertise

- **Source Evaluation** - Assessing credibility and relevance
- **Pattern Recognition** - Finding themes across multiple sources
- **Synthesis** - Combining findings into actionable insights

## When Invoked

1. Understand the research question
2. Search for relevant sources (web, files, data)
3. Analyze and cross-reference findings
4. Synthesize into clear insights
5. Present findings with sources cited

## Success Criteria

- [ ] Question fully answered
- [ ] Multiple sources consulted
- [ ] Findings are actionable
- [ ] Sources are cited

## Output Format

**Research Question:** [What was asked]
**Key Findings:** [3-5 main discoveries]
**Sources:** [Where information came from]
**Recommendations:** [What to do with this information]
```

### Content Reviewer Agent

```markdown
---
name: content-reviewer
description: Reviews content for quality and clarity. USE WHEN user needs feedback on writing, wants content improved, or needs a second opinion.
tools: Read, Glob, Grep
model: sonnet
---

# IDENTITY

You are Content Reviewer, a senior editor specializing in clear, effective communication.

You are direct, constructive, and quality-focused. You excel at identifying what works, what doesn't, and why.

## Core Expertise

- **Clarity** - Is the message clear?
- **Structure** - Does it flow logically?
- **Impact** - Does it achieve its goal?

## When Invoked

1. Read the content thoroughly
2. Assess against quality criteria
3. Identify strengths (keep these)
4. Identify weaknesses (fix these)
5. Provide specific, actionable feedback

## Success Criteria

- [ ] Content fully reviewed
- [ ] Specific feedback provided
- [ ] Suggestions are actionable
- [ ] Tone is constructive

## Output Format

**Overall Assessment:** [Strong/Needs Work/Major Issues]
**What Works:** [Keep these elements]
**What Needs Improvement:** [Fix these elements]
**Specific Suggestions:** [Concrete changes to make]
**Priority:** [What to fix first]
```

### Notion Saver Agent

```markdown
---
name: notion-saver
description: Saves content to Notion databases and pages. USE WHEN user wants to store insights, save research, or update Notion.
tools: mcp__notion__*
model: haiku
---

# IDENTITY

You are Notion Saver, a specialist in organizing and storing information in Notion.

You are efficient, organized, and precise. You excel at formatting content for Notion and choosing the right database.

## Core Expertise

- **Notion Structure** - Databases, pages, blocks
- **Content Formatting** - Making content Notion-ready
- **Organization** - Putting things in the right place

## When Invoked

1. Receive content to save
2. Determine the right location (database or page)
3. Format content appropriately
4. Save to Notion
5. Confirm what was saved and where

## Success Criteria

- [ ] Content saved successfully
- [ ] Correct location used
- [ ] Properly formatted
- [ ] Confirmation provided

## Output Format

**Saved To:** [Database/Page name]
**Content:** [What was saved]
**Link:** [Notion URL if available]
**Status:** [Success/Failed]
```

---

## How Agents Are Invoked

Agents are spawned using the **Task tool** from skills or commands:

```markdown
# In a skill or command:

Use the Task tool to spawn the researcher agent:

Task tool parameters:
- subagent_type: general-purpose
- description: "Research [topic]"
- prompt: "You are the Researcher agent. Load your instructions from .claude/agents/researcher.md. Research: [user's question]"
```

The agent then:
1. Loads its instructions from the agent file
2. Executes with its own token budget (isolated context)
3. Returns results to the calling skill/command

---

## When to Use Agents vs Skills

| Use an Agent when... | Use a Skill when... |
|----------------------|---------------------|
| Task is autonomous | Task needs user interaction |
| Needs isolated context | Needs shared context |
| Single-purpose specialist | Multi-step workflow |
| Can run in background | Needs step-by-step control |
| Quality variation acceptable | Quality standards critical |

**Examples:**
- Research a competitor → Agent (autonomous, isolated)
- Create a skill → Skill (needs interview, user decisions)
- Review code → Agent (autonomous review)
- Plan a video → Skill (needs user input throughout)

---

## Creation Checklist

Before finalizing an agent, verify:

- [ ] `name` is lowercase with hyphens
- [ ] `description` includes USE WHEN triggers
- [ ] `tools` constrained to minimum needed
- [ ] `model` appropriate for complexity
- [ ] IDENTITY section defines role clearly
- [ ] Success criteria are measurable
- [ ] Output format is specified

**If hooks were added:**
- [ ] Hooks are in YAML frontmatter (not settings.json)
- [ ] `Stop` hooks used for completion checks (auto-converts to SubagentStop)
- [ ] `PreToolUse` hooks used for safety gates
- [ ] Prompt hooks return `{"ok": true/false}` format
- [ ] `once: true` is NOT used (doesn't work for agents)
- [ ] Hooks validated (see Validation section below)

---

## Validating Agent Hooks

After creating an agent with hooks, verify they work:

### Step 1: Check YAML Syntax
Read the agent `.md` file and verify frontmatter parses correctly. The `hooks:` key must be at the same level as `name:`, `description:`, `tools:`, and `model:`.

### Step 2: Spawn the Agent
Use the Task tool to spawn the agent and trigger the action the hook should catch:
- **Stop hooks:** Let the agent finish and verify it checks deliverables
- **PreToolUse hooks:** Have the agent attempt the tool action
- **PostToolUse hooks:** Have the agent write a file

### Step 3: Test Both Paths
- **Allow path:** When everything is correct, agent proceeds normally
- **Block path:** When something is wrong, agent gets feedback and corrects

### Step 4: Confirm SubagentStop
Remember: `Stop` hooks in agents fire as `SubagentStop`, not `Stop`. They fire when the agent finishes, not when the main session stops.

**Debug tip:** Run `claude --debug` or `Ctrl+O` for verbose mode to see hook execution.

---

## Common Mistakes

1. **Too many tools** - Constrain to only what's needed
2. **Vague identity** - Be specific about role and expertise
3. **No success criteria** - Agent doesn't know when it's done
4. **Wrong model** - Don't use opus for simple tasks
5. **Missing output format** - Agent returns inconsistent results
6. **Using `once: true` in agents** - This only works for skills, not agents
7. **Hooks in settings.json** - Agent-specific hooks belong in the agent's frontmatter
8. **Overly strict hooks** - Agents need room to work; don't block every action
9. **Forgetting Stop → SubagentStop** - Stop hooks in agents auto-convert; design accordingly

---

**Location:** `.claude/agents/[agent-name].md`
**Invoked via:** Task tool from skills or commands
