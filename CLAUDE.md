# CLO Workspace

Your AI Employee infrastructure. Build AI systems that do real work in your business.

---

## IMPORTANT: Working Directory

**You MUST open THIS folder directly in VS Code.**

If you cloned this repo into a subfolder, make sure VS Code opens the folder containing this `CLAUDE.md` file at the root -- NOT a parent folder.

**Correct:** VS Code opens `clo-workspace/`
**Wrong:** VS Code opens a parent folder that contains `clo-workspace/`

If skills, MCPs, or agents aren't working, this is usually why.

---

## Skill Routing

| When you want to... | Load skill |
|---------------------|------------|
| Map your business, find bottlenecks | `business-x-ray` |
| Create campaigns, offers, landing pages, emails | `copywriter` |
| Write content with quality gates | `write` |
| Create a new skill | `create-skill` |
| Create a new slash command | `create-command` |
| Create a new agent | `create-agent` |
| Create a hook, add automation to a skill/agent | `create-hook` |
| Add or connect an MCP | `create-mcp` |
| Install a skill from GitHub/folder/ZIP | `install-skill` |

---

## Output Organization

**Principle:** Never dump files in root. Outputs go in logical folders.

| Output Type | Location | Example |
|-------------|----------|---------|
| Content | `content/[type]/[project]/` | `content/youtube/competitor-analysis/` |
| Research | `research/[topic]/` | `research/ai-tools/` |
| Data | `data/[source]/` | `data/youtube-api/` |
| Diagrams | `diagrams/` | `diagrams/my-business-x-ray.drawio` |
| Client work | `clients/[client-name]/` | `clients/acme-corp/` |

---

## Folder Structure

```
clo-workspace/
├── CLAUDE.md              # Project memory + rules (this file)
├── .mcp.json              # MCP server connections (gitignored -- has your API keys)
│
├── .claude/
│   ├── settings.json      # Permissions and hooks
│   ├── skills/            # Your skills (meta-skills + installed packs)
│   ├── commands/          # Your slash commands
│   ├── agents/            # Your subagents
│   └── hooks/             # Your automation hooks
│
├── clients/               # Client work and deliverables
├── content/               # Content outputs
├── research/              # Research outputs
├── data/                  # Data exports
└── diagrams/              # Business X-Ray and other diagrams
```

---

## Installing New Skills

Three ways to add new skills to your workspace:

**Install skill (recommended):** Say "install this skill" and provide a GitHub URL, folder path, or ZIP file. The `install-skill` meta-skill handles copying, routing, and verification.

**Plugin method (managed, updatable):**
```
/plugin install skill-name@clo-marketplace
```

**Manual method (full control):**
1. Clone or download the skill into `.claude/skills/`
2. Claude auto-detects it from the SKILL.md frontmatter
3. Add routing entry to this CLAUDE.md file

---

## MCP Servers

Your `.mcp.json` is gitignored (it contains API keys). To set up MCPs:

1. Open `.mcp.json`
2. Replace `YOUR_..._HERE` with your actual API keys
3. Reload VS Code (Ctrl+Shift+P -> "Reload Window")

Or just tell Claude: "Connect YouTube MCP" and the `create-mcp` skill walks you through it.

---

## Proactive Problem Solving with Hooks

Claude knows how to fix recurring problems permanently using **hooks** -- automation rules that fire at specific points in Claude's workflow. You don't need to configure hooks yourself. When you notice a problem happening repeatedly, tell Claude and it will create the right hook.

**Tell Claude the problem. Claude prescribes the fix.**

| You Say... | Claude Creates |
|-----------|---------------|
| "Output sounds robotic and generic" | Hook that checks every write for AI-isms and rewrites in your voice |
| "You said done but nothing was actually created" | Hook that verifies files exist before Claude finishes |
| "My agent keeps giving generic advice" | Hook that injects your Business X-Ray context into every agent |
| "You accidentally edited my shared skills" | Hook that blocks writes to protected skill folders |
| "You keep retrying the same broken command" | Hook that forces diagnosis before retrying |
| "I came back and you forgot everything" | Hooks that save context before compaction and log session recaps |
| "The permission dialogs are confusing" | Hook that auto-approves safe read-only operations |
| "Agent output quality is inconsistent" | Hook that validates agent output before returning it |

Claude has **14 hook events** covering safety, quality, context, agents, and memory. When you hit a problem, Claude picks the right one and creates it. Your workspace gets smarter over time.

To create a hook manually: say "create a hook" and the `create-hook` skill walks you through it.

---

## Getting Started

1. Open this folder in VS Code
2. Open Claude Code (Ctrl+L or the Claude icon)
3. Say "run my Business X-Ray" to map your business
4. Say "create a skill for [something]" to build your first AI Employee

---

**Built by** Rashid Khamis | Chief Leverage Officer
