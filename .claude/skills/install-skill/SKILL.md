---
name: install-skill
description: Import and install skills from external sources into your workspace. USE WHEN user says 'install this skill', 'import a skill', 'add this skill pack', 'install from github', 'set up this skill', 'load skill from', 'bring in this skill'.
disable-model-invocation: true
---

# Install Skill

Import skills from external sources into your workspace. Handles GitHub repos, local folders, downloaded files, and skill packs.

---

## Source Detection

When the user says "install this skill," determine the source:

| User Provides | Source Type | Action |
|--------------|-------------|--------|
| GitHub URL | **Remote repo** | Clone/download and install |
| Local folder path | **Local source** | Copy from path |
| ZIP file path | **Archive** | Extract and install |
| "from another workspace" | **Cross-workspace** | Copy from other `.claude/skills/` |
| Folder with INSTALL.md | **Skill pack** | Follow INSTALL.md instructions |

---

## Installation Process

### Step 1: Detect Source Type

Read the source to understand what's being installed:

1. **Check for INSTALL.md** -- If present, this is a skill pack. Follow its instructions exactly.
2. **Check for SKILL.md** -- If present at root or in a subfolder, this is a standalone skill.
3. **Check for multiple SKILL.md files** -- If found in subdirectories, this is a multi-skill bundle.

### Step 2: Pre-Flight Check

Before installing, verify the target workspace is ready:

1. Confirm `.claude/CLAUDE.md` exists (this is a Claude Code workspace)
2. Check if a skill with the same name already exists at `.claude/skills/[name]/`
3. If conflict: ask the user "A skill named [name] already exists. Replace it, rename the new one, or cancel?"

### Step 3: Determine Install Location

| Scope | Path | When |
|-------|------|------|
| Project skill | `.claude/skills/[name]/` | Default -- available in this project |
| Personal skill | `~/.claude/skills/[name]/` | User says "install globally" or "all projects" |

Ask: "Install for this project only, or globally for all your projects?"

### Step 4: Copy Files

Copy all skill files to the target location, preserving directory structure:

```
Source:                          Target:
skill-name/                      .claude/skills/skill-name/
├── SKILL.md            →        ├── SKILL.md
├── workflows/          →        ├── workflows/
│   └── *.md            →        │   └── *.md
├── references/         →        ├── references/
│   └── *.md            →        │   └── *.md
└── scripts/            →        └── scripts/
    └── *.py            →            └── *.py
```

### Step 5: Handle Configuration

Check if the skill needs user-specific setup:

1. **Read SKILL.md frontmatter** -- Does it reference user-specific files (brand voice, API keys, config)?
2. **Check for placeholder references** -- Files with `[YOUR-...]` or `TODO` markers
3. **If setup needed:** Guide the user through creating/providing the files
4. **If no setup needed:** Skip to Step 6

### Step 6: Update Routing

Read the workspace's `CLAUDE.md` and add the new skill to the routing table:

1. Find the routing table (look for `| User wants to... | Load skill |` or similar)
2. Add a new row for the installed skill
3. Use the skill's `description` field to determine the routing phrase

If no routing table exists, add one:

```markdown
## Custom Skills

| User wants to... | Load skill |
|-----------------|------------|
| [skill purpose from description] | `[skill-name]` |
```

### Step 7: Verify Installation

Run these checks:

1. **Files exist:** All expected files are in the target location
2. **YAML valid:** SKILL.md frontmatter parses correctly
3. **Routing added:** CLAUDE.md includes the new skill entry
4. **Dependencies met:** Any required scripts have dependencies available
5. **Hooks valid:** If skill has frontmatter hooks, check YAML syntax is correct

### Step 8: Confirm to User

Tell the user what was installed and how to use it:

```
Installed: [skill-name]
Location: [install path]
Trigger: Say "[trigger phrases from description]"
Slash command: /[skill-name]

[If has workflows]: Available workflows: [list]
[If has hooks]: Built-in hooks: [describe what they do]
[If needs setup]: Setup needed: [what they need to configure]
```

---

## Source-Specific Instructions

### From GitHub

```bash
# Clone to temp location
git clone [URL] /tmp/skill-install

# Or download specific folder (if skill is in a subdirectory)
# Read the repo structure first to find the skill files
```

After cloning, check for:
- `INSTALL.md` at root (skill pack -- follow its instructions)
- `SKILL.md` at root or in subdirectories
- `README.md` for setup instructions

### From Local Folder

1. Read the source folder structure
2. Identify SKILL.md location
3. Copy preserving structure

### From ZIP Archive

1. Extract to a temp location
2. Find SKILL.md in the extracted contents
3. Copy from extracted location to target

### From Another Workspace

1. Ask: "What's the path to the other workspace?"
2. List skills in `[workspace]/.claude/skills/`
3. Let user pick which skill(s) to import
4. Copy preserving structure

---

## Skill Pack Format

Skill packs are the standard distribution format. They contain:

```
skill-pack/
├── README.md          # What this skill does, requirements
├── INSTALL.md         # Step-by-step install instructions (Claude follows these)
├── VERIFY.md          # Post-install verification checks
└── src/
    └── [skill-name]/  # The actual skill files
        ├── SKILL.md
        ├── workflows/
        ├── references/
        └── scripts/
```

**When INSTALL.md exists:** Follow it exactly. It may include:
- Pre-flight checks (workspace requirements)
- User-specific setup steps (brand voice, API keys)
- Custom routing instructions
- Post-install configuration

**When VERIFY.md exists:** Run it after installation to confirm everything works.

---

## Handling Hooks During Install

If the skill being installed has hooks in its YAML frontmatter:

1. **Read the hooks** -- Understand what they do
2. **Check for command hooks** -- Do they reference scripts? Are the scripts included?
3. **Check script paths** -- Command hooks may reference relative paths that need adjusting
4. **Inform the user** -- "This skill includes built-in hooks that [description]. They'll activate when you use the skill."

If hooks reference external scripts:
- Verify the scripts exist in the skill's `scripts/` directory
- Make scripts executable: `chmod +x` (macOS/Linux)
- Adjust paths if the install location differs from the original

---

## Multi-Skill Bundles

When a source contains multiple skills:

1. List all skills found with their descriptions
2. Ask: "Install all of these, or pick specific ones?"
3. Install each selected skill following the standard process
4. Update routing for ALL installed skills

---

## Rollback

If installation fails midway:

1. Remove any partially copied files
2. Revert CLAUDE.md routing changes
3. Tell the user what went wrong and how to retry

---

## Creation Checklist

After installing, verify:

- [ ] All files copied to correct location
- [ ] SKILL.md frontmatter is valid YAML
- [ ] Routing table updated in CLAUDE.md
- [ ] User-specific config completed (if needed)
- [ ] Scripts are executable (if any)
- [ ] Hooks reference valid paths (if any)
- [ ] Quick test passed (if VERIFY.md exists)

---

**Location:** `.claude/skills/install-skill/SKILL.md`
**Invoke:** `/install-skill [source-path-or-url]`
