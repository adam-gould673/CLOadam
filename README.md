# CLO Workspace

Your AI Employee infrastructure. Build AI systems that do real work in your business.

## What Is This?

A ready-to-use workspace for [Claude Code](https://claude.ai/code) that includes:

- **Business X-Ray** -- Map your entire business, identify bottlenecks, find where AI can take over
- **5 Meta-Skills** -- Claude knows how to create skills, agents, commands, hooks, and MCP connections
- **Skill Pack System** -- Install additional capabilities as plugins or cloned packs
- **Smart Defaults** -- Pre-configured settings, folder structure, and auto-update hook

## Quick Start

### 1. Clone This Repo

```bash
git clone https://github.com/YOUR-ORG/clo-workspace.git
```

### 2. Open in VS Code

Open the `clo-workspace` folder directly in VS Code. **Important:** Open THIS folder, not a parent folder.

### 3. Install Claude Code Extension

1. Press `Ctrl+Shift+X` (Windows) or `Cmd+Shift+X` (Mac)
2. Search for **"Claude Code"**
3. Click **Install**
4. Reload VS Code when prompted

### 4. Set Up MCP Connections (Optional)

Open `.mcp.json` and add your API keys, or tell Claude:

```
"Connect YouTube MCP"
```

### 5. Run Your Business X-Ray

```
"Run my Business X-Ray"
```

This maps your entire business operation and finds the best opportunities for AI.

### 6. Build Your First AI Employee

```
"Create a skill for [your specific task]"
```

## What's Included

```
clo-workspace/
├── CLAUDE.md                    # Project memory (Claude reads this first)
├── .mcp.json                    # MCP connections (gitignored)
├── .gitignore                   # Protects your API keys
│
├── .claude/
│   ├── settings.json            # Permissions + auto-update hook
│   └── skills/
│       ├── business-x-ray/      # Map your business + find AI opportunities
│       ├── create-skill/        # Build new skills
│       ├── create-agent/        # Build autonomous agents
│       ├── create-command/      # Build slash commands
│       ├── create-hook/         # Build automation hooks
│       └── create-mcp/         # Connect external tools
│
├── packs/                       # Drop skill packs here for installation
├── content/                     # Your content outputs
├── research/                    # Your research outputs
├── data/                        # Your data exports
└── diagrams/                    # Your Business X-Ray diagrams
```

## Installing Skill Packs

Want more capabilities? Install skill packs:

**As a plugin (managed + updatable):**
```
/plugin install skill-name@clo-marketplace
```

**As a clone (full ownership + customizable):**
Download the pack, drop it in `packs/`, tell Claude "install this skill."

## Requirements

- [VS Code](https://code.visualstudio.com/)
- [Claude Code Extension](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) (requires Claude Pro, Max, or Teams subscription)

## Learn More

- [Watch the Tutorial](https://youtube.com/@chiefleverageofficer)
- [Claude Code Docs](https://code.claude.com/docs/en/vs-code)

---

Built by [Rashid Khamis](https://the2hourclo.com) | Chief Leverage Officer
