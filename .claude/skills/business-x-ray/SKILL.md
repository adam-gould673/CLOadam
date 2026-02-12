---
name: business-x-ray
description: Map, diagnose, and optimize business operations through progressive visual analysis. Creates Business Maps, Bow-Tie Funnels, and Process Swimlanes with 3-level drill-down.
---

# Business X-Ray

> **⚠️ CRITICAL: ALWAYS SPAWN SUB-AGENTS FOR DIAGRAM GENERATION**
>
> Diagram XML is token-heavy (2000+ tokens per page). To keep this conversation clean and focused on the interview:
>
> **EVERY time you need to generate or update a diagram:**
> ```
> Use the Task tool with subagent_type="general-purpose" and model="opus":
> "Generate [diagram type] .drawio. Data: [business data].
> Read references/drawio-standards.md for XML patterns.
> Save to: diagrams/[business-name]-x-ray.drawio"
> ```
>
> **Do NOT generate diagram XML inline in this conversation.**
>
> **No sub-agents available?** (Claude Web App, ChatGPT, Gemini, Codex)
> Generate XML inline and provide copy-paste instructions for diagrams.net.

**Map, diagnose, and optimize business operations through progressive visual analysis.**

USE WHEN user says 'business x-ray', 'map my business', 'identify bottlenecks', 'process improvement', 'visualize my business', or wants to find operational improvements.

---

## Workflow Routing

### Start New X-Ray → `workflows/progressive-interview.md`

**When to use:**
- User says "business x-ray", "map my business", "let's do an x-ray"
- Starting fresh with new business
- User wants complete business overview

**Output:** Business Map + Bow-Tie Funnel (.drawio)

---

### Expand Process → `workflows/expand-process.md`

**When to use:**
- User says "drill down", "expand this", "show me more detail"
- Business Map exists, user wants to go deeper
- Specific process identified for optimization

**Output:** Process swimlane with annotations (.drawio page)

---

### Generate Roadmap → `workflows/generate-roadmap.md`

**When to use:**
- User says "what should I fix", "prioritize", "roadmap"
- Opportunities have been identified
- User ready for action plan

**Output:** 90-Day Roadmap (.drawio page)

---

### Map System Connections → `workflows/system-connection-map.md`

**When to use:**
- After process expansion is complete (Level 2/3 done for at least 2 areas)
- User says "how do my tools connect", "system map", "tool connections", "integration map", "show me how everything connects"
- User wants to understand data flow between their tools/systems
- Natural next step before generating the Roadmap

**Prerequisites:** Business Map + at least one expanded process (recommended). Also works standalone.

**Output:** System Connection Map (.drawio page) — hub-and-spoke network diagram showing automated connections, manual bridges, disconnected tools, and integration opportunities.

**How it works:**
1. Tools are passively tracked during the entire BX-Ray interview (Tool Inventory)
2. Connection probes happen naturally during Level 3 expansion (when same tool appears in 2+ processes)
3. This workflow synthesizes everything into a visual network diagram
4. Integration opportunities feed into the Action Roadmap

---

### Implementation Router → `workflows/implementation-router.md`

**When to use:**
- After Roadmap is generated and user wants to start building
- User says "let's build this", "implementation plan", "what should I build first", "create a skill for this", "turn this into an AI employee", "how do I implement this"
- Natural next step after the Action Roadmap

**Prerequisites:** Action Roadmap generated (DO FIRST / DO NEXT / DO LATER). System Connection Map recommended.

**Output:** Classified opportunity list, structured Build Plan (YAML), and handoff context for `create-skill` or `create-mcp`.

**How it works:**
1. Classifies each Roadmap item: AI Employee, Integration, Digital Asset, or Process Change
2. Maps dependencies and generates a week-by-week Build Plan
3. Hands off the first item to `create-skill` or `create-mcp` with pre-filled context
4. Tracks build progress across sessions

---

### Resume Session

**When to use:**
- User pastes YAML progress state
- User says "continue where we left off"

**Process:** Parse YAML state, load to context, continue from that point

---

### Scan Existing Diagram → `workflows/scan-diagram.md`

**When to use:**
- User has an existing .drawio file they've been working on
- User says "scan my diagram", "read my business map", "what do I have so far"
- User uploads or provides path to .drawio file

**Process:**
1. Read the .drawio XML
2. Extract what's already mapped (Business Map columns, Bow-Tie stages, expanded processes)
3. Identify gaps and incomplete sections
4. Present summary: "Here's what I found... What would you like to work on?"

**Output:** Reconstructed business state + next steps

---

## Core Principles (Always Apply)

1. **Inference-first** - Claude guesses more, user confirms more (less typing)
2. **ONE question at a time** - Never bundle multiple questions
3. **Goals = Performance Goals** - Actions that drive the funnel (e.g., "Post 3x/week" not "Get 10K subs")
4. **Goals emerge** - Infer from pain points, don't ask directly
5. **Map first, annotate after** - Get process right, then flag opportunities
6. **Fix before moving on** - Actionable output at each checkpoint

---

## Annotation Colors

| Annotation | Border | Color | Meaning |
|------------|--------|-------|---------|
| **Bottleneck** | Solid thick | Red `#FF6B6B` | Slowing things down |
| **Automate** | Dashed | Orange `#FFA500` | AI/tool could do this |
| **High Value** | Solid thick | Green `#90EE90` | Human should keep doing |
| **Digital Asset** | Solid | Purple `#9370DB` | Needs to be built |

---

## Business Archetypes (Quick Reference)

| Type | Trigger Words | Typical Flow |
|------|---------------|--------------|
| **Coach** | coaching, consulting, clients, calls | YouTube → Email → Call → High-ticket |
| **Course Creator** | course, membership, students, launch | Content → Lead Magnet → Webinar → Course |
| **Agency** | agency, clients, retainer, projects | Referrals → Proposal → Retainer |
| **SaaS** | software, app, subscribers, MRR | Content → Trial → Subscription |
| **Service Provider** | services, done-for-you, monthly | Referrals → Call → Proposal → Retainer |
| **Creator** | content, audience, followers, views | Platform → Subscribe → Products |

For detailed patterns: `read references/business-archetypes.md`

---

## When to Activate This Skill

**Activate when:**
- User wants to visualize their business structure
- User wants to identify operational bottlenecks
- User wants to find automation/delegation opportunities
- User mentions "business map", "process improvement", "operations"

**Do NOT activate when:**
- User wants content creation → delegate to `write` skill
- User wants YouTube strategy → delegate to `youtube-strategy` skill
- User wants to track metrics → delegate to `metrics-tracking` skill

---

## References (Load On-Demand)

| Reference | Purpose |
|-----------|---------|
| [references/drawio-standards.md](references/drawio-standards.md) | XML patterns, colors, styles |
| [references/business-archetypes.md](references/business-archetypes.md) | Pre-built inference patterns |
| [references/swimlane-templates.md](references/swimlane-templates.md) | Common process templates |
| [references/opportunity-categories.md](references/opportunity-categories.md) | Fix options per category |
| [references/system-connection-template.md](references/system-connection-template.md) | Network diagram XML patterns |
| [references/common-tool-integrations.md](references/common-tool-integrations.md) | Tool connection inference data |
| [references/implementation-types.md](references/implementation-types.md) | Classification patterns for implementation routing |

---

## Examples

| Example | Purpose |
|---------|---------|
| [examples/example-business-map.xml](examples/example-business-map.xml) | Complete 7-column Business Map |
| [examples/example-progress-state.yaml](examples/example-progress-state.yaml) | Resume format template |

---

## Output Format

All outputs go in a **single .drawio file** with multiple pages:

| Page | Content |
|------|---------|
| Business Overview | 7-column Business Map (top) + Bow-Tie Funnel (bottom) |
| [Area] Page | Main swimlane + sub-processes stacked vertically (scroll down) |
| System Connection Map | Hub-and-spoke network diagram: tools, connections, opportunities |
| Action Roadmap | Prioritized checklist (DO FIRST / DO NEXT / DO LATER) |
| Implementation Plan | Build order with types, dependencies, and handoff context (optional) |

**Page structure:** Each area (Lead Gen, Sales, Fulfillment) gets ONE page with main process on top and sub-process details below. System Connection Map sits between the last process page and the Roadmap — it synthesizes tool connections discovered during process mapping and feeds integration opportunities into the Roadmap. The Implementation Plan page is optional and generated when the user enters the Implementation Router workflow.

**Why single file?** Works with Claude Web App (copy XML, save as .drawio), no file system dependencies.

---

## Sub-Agent Architecture (Keep Orchestrator Clean)

**CRITICAL:** Diagram generation is token-heavy. Spawn sub-agents to keep main context clean.

### When Generating Diagrams

```
Orchestrator (this conversation)
│
├── Conducts interview (inference-first)
├── Tracks progress state
├── Makes decisions about what to expand
│
└── SPAWNS sub-agent for diagram generation:

    Task tool call:
    - subagent_type: "general-purpose"
    - model: "opus"  ← High-quality diagram generation
    - prompt: "Generate .drawio XML for [specific diagram]
               Data: [extracted business data]
               Template: read references/drawio-standards.md
               Output: Save to [file path]"
```

### Sub-Agent Prompts

**Bow-Tie Funnel (GRID layout - NOT flowchart):**
```
Generate Bow-Tie Funnel .drawio with 7-COLUMN GRID structure:

CRITICAL: This is a GRID, not a flowchart. Each activity = separate rectangle.

STRUCTURE:
Row 1: Title "BOW-TIE FUNNEL: [Business Name]"
Row 2: 3 phase banners - ACQUISITION (green) | COMMIT (orange) | DELIVERY (green)
Row 3: 7 column headers - AWARENESS | NURTURING | CONSIDERATION | CONVERSION | ONBOARDING | LAUNCH | RESULTS
Row 4: Activity boxes - 3-4 SEPARATE rectangles stacked vertically in EACH column
Row 5: Feedback loop arrow (Results → Awareness)

DATA per column:
- Awareness: [list items - each gets its own box]
- Nurturing: [list items]
- Consideration: [list items]
- Conversion: [list items + PURCHASE box in blue]
- Onboarding: [list items]
- Launch: [list items]
- Results: [list items]

Read references/bowtie-funnel.md for exact XML patterns and positioning.
Save to: diagrams/[business-name]-x-ray.drawio
```

**Business Overview (Page 1 - Business Map + Bow-Tie):**
```
Generate Business Overview .drawio page with:
- Business Map (top): [7 columns with data]
- Bow-Tie Funnel (bottom): 7-column grid with separate boxes per activity
Read references/bowtie-funnel.md for Bow-Tie XML.
Read references/drawio-standards.md for Business Map XML.
Save to: diagrams/[business-name]-x-ray.drawio
```

**Process Swimlane (Page 2+):**
```
Add [Process Name] page to existing .drawio file:

CRITICAL - ARROW CONNECTION PATTERN:
- Every box MUST have a unique ID (e.g., step-1, step-2)
- Every arrow MUST have source and target matching those IDs
- Copy the connection pattern exactly from references/swimlane-templates.md

STRUCTURE:
- Level 1: Process Flow with actor lanes (Owner | AI | Team | Output)
- Phases: [list of phases with actor assignments]
- Level 2 (if expanded): System Detail - which systems handle the phase
- Level 3 (case-by-case): Execution Detail - how the system works (with tool names)
- Apply annotations: [bottleneck/automate/high-value markers]

Read references/swimlane-templates.md for CONNECTION RULES and working example.
Read references/drawio-standards.md for colors and styles.
File: diagrams/[business-name]-x-ray.drawio
```

**Why sub-agents?**
- Diagram XML is verbose (2000+ tokens per page)
- Keeps orchestrator focused on interview + decisions
- Sub-agent has fresh context for accurate generation
- Orchestrator just tracks: "Page 2 generated ✓"

**Parallel sub-agents:** For larger updates (e.g., generating multiple pages or updating existing + adding new), spawn multiple sub-agents in parallel to speed up generation.

---

## Cross-Platform Mode

### Claude Code CLI
- **Use sub-agents with model="opus"** for diagram generation (keeps orchestrator clean, high-quality output)
- Save .drawio directly to `diagrams/` folder
- Resume by reading local file

### Claude Web App / ChatGPT / Gemini / Codex
- Sub-agents not available - generate XML inline
- Output XML for user to copy-paste into diagrams.net
- Resume via YAML progress block
- GitHub integration available: diagrams.net → File → Save to → GitHub

---

**Created:** 2025-01-02
**Updated:** 2026-01-06
