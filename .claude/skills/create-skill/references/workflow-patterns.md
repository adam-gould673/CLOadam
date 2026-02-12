# Workflow Patterns Reference

## When to Load
Load this reference when the user says their skill has **multiple workflows, steps, or modes**. This teaches the three proven patterns for building multi-workflow skills.

---

## Choosing a Pattern

Ask the user: **"How do your workflows relate to each other?"**

| User Says | Pattern | Example |
|-----------|---------|---------|
| "Different options the user picks from" | **Decision Tree** | visual-content (16 workflows, user picks one) |
| "Steps that must happen in order" | **Sequential Pipeline** | campaign-blueprint (3 steps, each builds on last) |
| "Keeps building on the same thing over time" | **Progressive Drill-Down** | business-x-ray (adds layers to same artifact) |

If the user isn't sure, ask: "If someone uses this skill twice, would they pick a different path each time (Decision Tree), continue from where they left off (Sequential), or go deeper on what they already built (Progressive)?"

---

## Pattern 1: Decision Tree Router

**When to use:** Many specialized workflows. User says what they want, skill routes to the right one.

**Real example:** visual-content skill -- 16 workflows like editorial-illustrations, quote-cards, frameworks, comics. User says "make a quote card" and SKILL.md routes to the right workflow file.

### Structure

```
.claude/skills/[skill-name]/
├── SKILL.md                    # Router + decision tree
├── workflows/
│   ├── orchestrator.md         # (optional) Smart router for "I'm not sure"
│   ├── workflow-a.md           # Specific workflow
│   ├── workflow-b.md           # Specific workflow
│   └── workflow-c.md           # Specific workflow
└── references/
    └── shared-standards.md     # Standards that apply to ALL workflows
```

### SKILL.md Template (Decision Tree)

```markdown
---
name: skill-name
description: What this skill does. USE WHEN user says 'phrase 1', 'phrase 2', etc.
---

# Skill Name

Brief description of overall capability.

---

## Workflow Routing

| User Says | Route To |
|-----------|----------|
| "specific request A" | `workflows/workflow-a.md` |
| "specific request B" | `workflows/workflow-b.md` |
| "specific request C" | `workflows/workflow-c.md` |
| "not sure" / generic | `workflows/orchestrator.md` |

## Decision Tree

**What type of [output] do you need?**

→ Type A (description)?
  → Read `workflows/workflow-a.md`

→ Type B (description)?
  → Read `workflows/workflow-b.md`

→ Type C (description)?
  → Read `workflows/workflow-c.md`

→ Not sure / complex input?
  → Read `workflows/orchestrator.md` (analyzes input, picks workflow)

---

## Shared Standards

Before executing ANY workflow, read `references/shared-standards.md` for:
- [Standard 1 that applies everywhere]
- [Standard 2 that applies everywhere]

---

## Output

**Type:** [content/research/data/export]
**Location:** `[base-path]/[project]/`
```

### Key Design Rules

1. **Each workflow is self-contained** -- has its own Purpose, When to Use, Steps, Output
2. **SKILL.md only routes** -- it doesn't execute; workflow files execute
3. **Orchestrator is optional** -- only if "not sure" is common (analyzes content then calls specific workflow)
4. **Shared standards load once** -- don't duplicate in every workflow
5. **Naming: lowercase-hyphens.md** -- descriptive names that match the trigger phrase

### Workflow File Template (Decision Tree)

```markdown
# Workflow Name

## Purpose
What this specific workflow creates/accomplishes.

## When to Use
- User says "[trigger phrase]"
- User wants [specific outcome]
- Input is [type of input]

## Steps

### Step 1: [Action]
[Instructions -- focus on THINKING, not just actions]

**Why:** [Why this step matters]

### Step 2: [Action]
[Instructions]

### Step 3: [Action]
[Instructions]

## Output
- `[filename]` -- [what it is]

## Quality Check
Before completing, verify:
- [ ] [Criterion 1]
- [ ] [Criterion 2]
```

---

## Pattern 2: Sequential Pipeline

**When to use:** Multi-step process where each step DEPENDS on the previous one. User must complete Step 1 before Step 2 becomes available.

**Real example:** campaign-blueprint-creator -- Step 1 builds the campaign blueprint, Step 2 creates the offer document FROM that blueprint, Step 3 generates emails FROM the offer.

### Structure

```
.claude/skills/[skill-name]/
├── SKILL.md                    # Pipeline overview + sequencing rules
├── references/
│   ├── step-1-[name].md        # First step (always starts here)
│   ├── step-2-[name].md        # Second step (needs Step 1 output)
│   ├── step-3-[name].md        # Third step (needs Step 2 output)
│   └── supporting-ref.md       # Templates/frameworks used within steps
```

**Note:** Sequential skills often use `references/` instead of `workflows/` because each step is a process to follow, not an independent workflow.

### SKILL.md Template (Sequential)

```markdown
---
name: skill-name
description: [Step count]-step system for [outcome]. USE WHEN user says 'phrase 1', 'phrase 2', etc.
---

# Skill Name

[One-line description of the complete pipeline.]

---

## Pipeline Overview

| Step | What It Does | Input | Output |
|------|-------------|-------|--------|
| **1. [Name]** | [Description] | User interview | [Output 1] |
| **2. [Name]** | [Description] | [Output 1] | [Output 2] |
| **3. [Name]** | [Description] | [Output 2] | [Final output] |

## Sequencing Rules

1. **ALWAYS start with Step 1** -- Read `references/step-1-[name].md`
2. Complete Step 1 fully before mentioning Step 2
3. Move to Step 2 only after Step 1 output is finalized
4. Each step builds ON the previous step's output

## Core Principles
(Values that apply to ALL steps)
- [Principle 1]
- [Principle 2]

---

## Output

**Type:** [content/research/data/export]
**Location:** `[base-path]/[project]/`
**Files produced across all steps:**
- Step 1: `[filename]` -- [description]
- Step 2: `[filename]` -- [description]
- Step 3: `[filename]` -- [description]
```

### Key Design Rules

1. **Explicit sequencing** -- SKILL.md says "complete Step 1 before Step 2" and means it
2. **Each step receives the previous step's output** as input
3. **Steps are numbered** -- `step-1-blueprint.md`, `step-2-offer.md`, etc.
4. **Supporting references** load within steps as needed (not upfront)
5. **User can stop between steps** -- each step produces a complete artifact

### Step File Template (Sequential)

```markdown
# Step [N]: [Name]

## Purpose
What this step accomplishes in the pipeline.

## Input
What you need before starting:
- [Previous step output / user interview data]

## Process

### Phase 1: [Action]
[Detailed instructions]

### Phase 2: [Action]
[Detailed instructions]

### Phase 3: [Action]
[Detailed instructions]

## Output
When this step is complete, you should have:
- `[filename]` containing [description]

## Validation
Before moving to Step [N+1], verify:
- [ ] [Required element exists]
- [ ] [Quality criterion met]
- [ ] User has reviewed and approved

## Next Step
→ When validated, read `references/step-[N+1]-[name].md`
```

---

## Pattern 3: Progressive Drill-Down

**When to use:** User keeps coming back to go deeper. Each session adds a layer to the SAME artifact. State must persist between sessions.

**Real example:** business-x-ray -- Session 1 creates a business map, Session 2 drills into a specific process as a swimlane, Session 3 generates an action roadmap. All pages live in one .drawio file.

### Structure

```
.claude/skills/[skill-name]/
├── SKILL.md                    # Context-based router + state detection
├── workflows/
│   ├── initial-[name].md       # First-time experience
│   ├── expand-[name].md        # Drill deeper
│   ├── generate-[name].md      # Synthesize/act on what's built
│   └── resume.md               # Resume from existing state
└── references/
    ├── format-standards.md     # Output format specs
    └── patterns.md             # Domain patterns/archetypes
```

### SKILL.md Template (Progressive)

```markdown
---
name: skill-name
description: Progressive [domain] analysis. USE WHEN user says 'phrase 1', 'phrase 2', etc.
---

# Skill Name

Build understanding progressively. Each session adds depth.

---

## Workflow Routing (Context-Based)

| User Context | Route To |
|-------------|----------|
| First time / "start fresh" | `workflows/initial-[name].md` |
| Has existing artifact + "go deeper" | `workflows/expand-[name].md` |
| Has multiple layers + "what should I do" | `workflows/generate-[name].md` |
| Returns with existing file | `workflows/resume.md` |

## How to Detect Context

1. Check if artifact already exists at expected location
2. If yes: count how many layers/pages exist
3. Route based on current depth:
   - 0 layers → initial
   - 1+ layers + user says "expand/drill down" → expand
   - 2+ layers + user says "prioritize/plan" → generate
   - User pastes state/file → resume

## Output

**Single artifact that grows over time:**
- `[path]/[artifact-name].[ext]`
- Each workflow ADDS to this file, never replaces it

## State Format

[Define how state is tracked between sessions -- YAML, file pages, etc.]
```

### Key Design Rules

1. **One artifact, multiple layers** -- workflows ADD pages/sections, never overwrite
2. **Context detection** -- SKILL.md checks what already exists before routing
3. **Resume capability** -- users can come back days later and continue
4. **State format defined** -- how does the skill know where the user left off?
5. **Each workflow stands alone** -- any entry point works without reading other workflows

### Workflow File Template (Progressive)

```markdown
# [Action]: [Name]

## Purpose
What this workflow adds to the existing artifact.

## Prerequisites
- [What must exist before this workflow runs]
- Check: [How to verify prerequisites exist]

## Steps

### Step 1: Assess Current State
Read the existing artifact. Understand what's already been built.

### Step 2: [Action]
[Add the new layer/analysis]

### Step 3: Connect to Existing
[How the new layer links to what's already there]

## Output
Adds [description] to the existing artifact at `[path]`.

## State Update
After completing, update state to reflect:
- [What was added]
- [What's now available for the next drill-down]
```

---

## Scaling Guidelines

### Start Simple, Grow Complex

When the user describes a skill, start with the minimum viable structure:

| Workflows Described | Start With |
|-------------------|------------|
| 1-2 | Simple skill (no workflows folder) |
| 3-5 | Standard skill (SKILL.md router + workflow files) |
| 6-10 | Add an orchestrator workflow for "not sure" routing |
| 10+ | Group workflows by category, add decision tree |

### Adding Workflows Later

Skills should be designed so workflows can be added without restructuring:

1. **Decision Tree:** Add new row to routing table + new workflow file
2. **Sequential:** Insert new step between existing ones (renumber if needed)
3. **Progressive:** Add new drill-down level + update context detection

### Common Workflow Sizes

| Workflow Size | Lines | When |
|--------------|-------|------|
| Micro | 20-40 | Simple, focused action |
| Standard | 50-100 | Multi-step with quality checks |
| Complex | 100-200 | Multi-phase with references |

**Keep individual workflows under 200 lines.** If a workflow grows beyond that, split it into sub-workflows or move detail to references.

---

## Anti-Patterns

1. **Monolithic SKILL.md** -- Don't put all workflow content in SKILL.md. It should ROUTE, not execute.
2. **Workflows that depend on each other** (in Decision Tree pattern) -- Each should be self-contained
3. **No routing logic** -- User shouldn't have to guess which workflow to use
4. **Missing shared standards** -- If 5 workflows share rules, put rules in one reference
5. **State without format** (in Progressive pattern) -- Define exactly how state persists
6. **Over-engineering** -- 2 workflows don't need an orchestrator. Start simple.
