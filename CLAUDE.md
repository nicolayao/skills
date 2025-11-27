# CLAUDE.md - AI Assistant Guide for anthropics/skills Repository

## Repository Overview

This repository contains **Anthropic's example skills** demonstrating Claude's skills system. Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks.

**Repository Purpose:**
- Showcase what's possible with Claude's skills system
- Provide reference implementations for skill development
- Include production document skills (docx, pdf, pptx, xlsx) as source-available examples
- Serve as a Claude Code Plugin marketplace

**License:**
- Example skills: Apache 2.0 (open source)
- Document skills: Source-available (see individual LICENSE.txt files)

**Current Status:** Active reference repository with production-grade examples

---

## Codebase Structure

```
skills/
├── .claude-plugin/
│   └── marketplace.json          # Claude Code marketplace configuration
├── agent_skills_spec.md          # Official Agent Skills specification (v1.0)
├── README.md                     # User-facing documentation
├── THIRD_PARTY_NOTICES.md        # Third-party attribution
│
├── template-skill/               # Minimal skill template
│
├── Example Skills (Open Source - Apache 2.0)
├── skill-creator/                # Meta-skill for creating new skills
│   ├── SKILL.md
│   └── scripts/
│       ├── init_skill.py         # Initialize new skill from template
│       ├── package_skill.py      # Package & validate skill for distribution
│       └── quick_validate.py     # Validation utilities
│
├── mcp-builder/                  # Guide for creating MCP servers
│   ├── SKILL.md
│   ├── reference/                # MCP best practices & implementation guides
│   └── scripts/
│
├── webapp-testing/               # Playwright-based web app testing
│   ├── SKILL.md
│   └── scripts/
│       └── with_server.py        # Server lifecycle management
│
├── algorithmic-art/              # p5.js generative art creation
├── artifacts-builder/            # Build claude.ai HTML artifacts
├── brand-guidelines/             # Anthropic brand styling
├── canvas-design/                # Visual design in PNG/PDF
├── internal-comms/               # Internal communications writing
├── slack-gif-creator/            # Animated GIF creation
├── theme-factory/                # Artifact styling themes
│
└── Document Skills (Source-Available)
    └── document-skills/
        ├── docx/                 # Word document manipulation
        ├── pdf/                  # PDF manipulation toolkit
        ├── pptx/                 # PowerPoint creation & editing
        └── xlsx/                 # Excel spreadsheet operations
        # Each contains: SKILL.md, scripts/, references/, ooxml/
```

---

## Skills System Architecture

### What Are Skills?

Skills are **modular, self-contained packages** that extend Claude's capabilities by providing:
1. **Specialized workflows** - Multi-step procedures for specific domains
2. **Tool integrations** - Instructions for working with file formats or APIs
3. **Domain expertise** - Company-specific knowledge, schemas, business logic
4. **Bundled resources** - Scripts, references, and assets for complex tasks

### Progressive Disclosure Design

Skills use a three-level loading system to manage context efficiently:

1. **Metadata (name + description)** - Always in context (~100 words)
2. **SKILL.md body** - When skill triggers (<5k words recommended)
3. **Bundled resources** - As needed by Claude (unlimited)

---

## Skill Anatomy

Every skill follows the **Agent Skills Spec v1.0** (see `agent_skills_spec.md:1`):

### Required Structure

```
skill-name/
└── SKILL.md (required)
    ├── YAML frontmatter (required)
    │   ├── name: (required) - Lowercase hyphen-case, must match directory
    │   ├── description: (required) - When and how to use this skill
    │   ├── license: (optional) - License information
    │   ├── allowed-tools: (optional) - Pre-approved tools (Claude Code only)
    │   └── metadata: (optional) - String key-value pairs
    └── Markdown body (required) - Instructions, guidelines, examples
```

### Optional Resources

```
skill-name/
├── scripts/          # Executable code (Python/Bash/etc.)
│                     # For deterministic reliability or repeated operations
│                     # May be executed without loading into context
│
├── references/       # Documentation to load as needed
│                     # Database schemas, API docs, policies, workflows
│                     # Keeps SKILL.md lean, loaded only when Claude needs it
│
└── assets/           # Files used in output (not loaded into context)
                      # Templates, images, icons, fonts, boilerplate code
```

---

## Development Workflows

### Creating a New Skill

**ALWAYS use the initialization script:**

```bash
cd skill-creator/scripts
./init_skill.py <skill-name> --path <output-directory>

# Example:
./init_skill.py my-api-helper --path ../../
```

**What it generates:**
- Skill directory with proper naming
- SKILL.md template with YAML frontmatter
- Example resource directories (scripts/, references/, assets/)
- TODO placeholders for customization

### Skill Development Process

Follow this sequence (see `skill-creator/SKILL.md:87-210`):

1. **Understanding with Concrete Examples** (Step 1)
   - Gather real usage examples
   - Understand functionality requirements
   - Identify trigger patterns

2. **Planning Reusable Contents** (Step 2)
   - Analyze each example workflow
   - Identify scripts, references, assets needed
   - List reusable resources to include

3. **Initializing the Skill** (Step 3)
   - Run `init_skill.py`
   - Review generated structure

4. **Editing the Skill** (Step 4)
   - Implement scripts, references, assets first
   - Update SKILL.md with instructions
   - Use imperative/infinitive form (not second person)
   - Delete unused example files

5. **Packaging & Validation** (Step 5)
   - Run packaging script (auto-validates)
   - Fix any validation errors
   - Distribute .zip file

6. **Iteration** (Step 6)
   - Test on real tasks
   - Update based on performance
   - Re-package and distribute

### Packaging & Validation

```bash
cd skill-creator/scripts
./package_skill.py <path/to/skill-folder> [output-directory]

# Example:
./package_skill.py ../../my-skill ./dist
```

**Automatic validation checks:**
- YAML frontmatter format & required fields
- Skill naming conventions & directory structure
- Description completeness & quality
- File organization & resource references

---

## Key Conventions for AI Assistants

### Writing Style

**REQUIRED:** Use **imperative/infinitive form** throughout SKILL.md
- ✅ "To accomplish X, do Y"
- ✅ "Run the script with --help"
- ❌ "You should do X"
- ❌ "If you need to do X"

**Goal:** Objective, instructional language for AI consumption

### Metadata Quality

The `name` and `description` determine when Claude uses the skill:

**Name:**
- Lowercase Unicode alphanumeric + hyphen only
- Must match directory name exactly
- Use hyphen-case: `my-skill-name`

**Description:**
- Use third-person: "This skill should be used when..."
- Be specific about WHEN to use it
- Include scenarios, file types, or tasks that trigger it
- Complete and informative

### Progressive Information Architecture

**Avoid duplication:** Information should live in either SKILL.md OR references/, not both.

**SKILL.md should contain:**
- Essential procedural instructions
- Workflow guidance and decision trees
- Quick reference to bundled resources
- When to use which scripts/assets

**References files should contain:**
- Detailed API documentation
- Database schemas
- Company policies
- Complex examples
- For files >10k words, include grep patterns in SKILL.md

### Bundled Resource Guidelines

**Scripts (`scripts/`):**
- When code is repeatedly rewritten
- When deterministic reliability needed
- Token efficient, may execute without reading
- Still may need patching for environments

**References (`references/`):**
- Loaded into context as needed
- Keeps SKILL.md lean
- Examples: schemas, API docs, policies
- Best practice: Include search hints in SKILL.md

**Assets (`assets/`):**
- NOT loaded into context
- Used in final output
- Examples: templates, images, fonts, boilerplate
- Enable Claude to use files without reading them

### Black-Box Script Usage

**Pattern seen in webapp-testing skill:**
```markdown
**Always run scripts with `--help` first** to see usage.
DO NOT read the source until necessary. These scripts
can be very large and pollute your context window.
They exist to be called directly as black-box scripts.
```

**Why:** Preserves context window, maintains efficiency

---

## Document Skills (Production Reference)

**Location:** `document-skills/` subdirectory

**Status:** Point-in-time snapshots, source-available, not actively maintained

**Purpose:** Reference examples showing how Anthropic develops complex production skills

### Included Skills

1. **docx** - Word document manipulation
   - Tracked changes, comments, formatting preservation
   - Text extraction and analysis

2. **pdf** - Comprehensive PDF toolkit
   - Text/table extraction, creation, merging/splitting
   - Form handling

3. **pptx** - PowerPoint operations
   - Layouts, templates, charts
   - Automated slide generation

4. **xlsx** - Excel spreadsheet operations
   - Formulas, formatting, data analysis
   - Visualization

### Key Patterns in Document Skills

**Complex structure:**
```
document-skills/<format>/
├── SKILL.md              # Main instructions
├── LICENSE.txt           # Source-available license
├── scripts/              # Python utilities
├── references/           # Detailed documentation
└── ooxml/                # Format-specific internals
    └── scripts/          # Pack/unpack/validate utilities
```

**Common utilities:**
- `pack.py` / `unpack.py` - Handle binary format conversion
- `validate.py` - Validate document structure
- Extensive reference documentation in `references/`

---

## Claude Code Plugin System

### Marketplace Configuration

**File:** `.claude-plugin/marketplace.json`

**Structure:**
```json
{
  "name": "anthropic-agent-skills",
  "owner": { "name": "...", "email": "..." },
  "metadata": { "description": "...", "version": "1.0.0" },
  "plugins": [
    {
      "name": "document-skills",
      "description": "...",
      "source": "./",
      "strict": false,
      "skills": ["./document-skills/xlsx", "./document-skills/docx", ...]
    },
    {
      "name": "example-skills",
      "description": "...",
      "source": "./",
      "strict": false,
      "skills": ["./skill-creator", "./mcp-builder", ...]
    }
  ]
}
```

### Installing as Marketplace

```bash
# In Claude Code:
/plugin marketplace add anthropics/skills

# Browse and install:
# 1. Select "Browse and install plugins"
# 2. Select "anthropic-agent-skills"
# 3. Select "document-skills" or "example-skills"
# 4. Select "Install now"

# Direct install:
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

---

## Important Files Reference

### Specification & Documentation

- **`agent_skills_spec.md:1-56`** - Official Agent Skills Spec v1.0
- **`README.md:1-123`** - User-facing documentation
- **`skill-creator/SKILL.md:1-210`** - Comprehensive skill creation guide

### Templates & Scripts

- **`template-skill/SKILL.md`** - Minimal starting template
- **`skill-creator/scripts/init_skill.py`** - Initialize new skills
- **`skill-creator/scripts/package_skill.py`** - Package & validate skills
- **`skill-creator/scripts/quick_validate.py`** - Validation utilities

### Configuration

- **`.claude-plugin/marketplace.json`** - Plugin marketplace config
- **`.gitignore`** - Just `.DS_Store`

---

## Working with This Repository as an AI Assistant

### When Creating/Modifying Skills

1. **Always reference the spec:** `agent_skills_spec.md:1-56`
2. **Use the init script:** Don't create structure manually
3. **Follow the 6-step process:** See `skill-creator/SKILL.md:87-210`
4. **Validate before sharing:** Use `package_skill.py`

### When Analyzing Skills

1. **Read SKILL.md first:** Understand purpose and trigger conditions
2. **Check bundled resources:** scripts/, references/, assets/
3. **Note the architecture:** Which pattern does it follow?
   - Workflow-based (sequential)
   - Task-based (operations)
   - Reference/guidelines (standards)
   - Capabilities-based (integrated features)

### When Answering Questions

**About skill structure:**
- Reference: `agent_skills_spec.md:3-56`

**About creating skills:**
- Reference: `skill-creator/SKILL.md:7-210`

**About MCP servers:**
- Reference: `mcp-builder/SKILL.md:1-329`
- Load reference files as needed

**About document manipulation:**
- Reference appropriate skill in `document-skills/`
- Note: These are production examples, may be complex

### Context Window Management

**Be strategic about what you read:**
1. Start with SKILL.md (usually <5k words)
2. Load references/ only when needed
3. Use scripts as black-boxes (run with --help first)
4. Avoid reading large scripts unless customization required

**Progressive disclosure principle applies to YOU too:**
- Metadata → SKILL.md → Bundled resources
- Don't load everything upfront

---

## Common Patterns Observed

### Decision Trees

Many skills use decision trees for workflow routing:
```markdown
## Decision Tree: Choosing Your Approach

User task → Is it X?
    ├─ Yes → Do A
    │   ├─ Success → Do B
    │   └─ Fails → Do C
    └─ No → Do D
```

Example: `webapp-testing/SKILL.md:16-33`

### Helper Script Documentation

Pattern for efficient context usage:
```markdown
**Always run scripts with `--help` first** to see usage.
DO NOT read the source until absolutely necessary.
These scripts exist to be called directly as black-box scripts.
```

Example: `webapp-testing/SKILL.md:14`

### Reference File Organization

Large skills separate concerns:
- SKILL.md: Overview + workflow guidance
- references/: Detailed documentation
- scripts/: Executable utilities
- assets/: Output templates

Example: `mcp-builder/` structure

### Evaluation-Driven Development

MCP-builder emphasizes creating evaluations to test effectiveness:
- Phase 4 of development process
- 10 complex, realistic questions
- XML format with Q&A pairs
- Verifiable answers

Reference: `mcp-builder/SKILL.md:243-285`

---

## Git Workflow

**Current Branch:** `claude/claude-md-mihhcpyh1ipnpkut-01WcJAfq9gq7Sf5Q3P3nEpUY`

**Remote:** `http://local_proxy@127.0.0.1:56836/git/nicolayao/skills`

**When committing:**
1. Follow standard commit message format
2. Be descriptive about changes
3. Reference skill names when modifying specific skills

**Repository state:** Clean working directory, no pending changes

---

## Version History

**Agent Skills Spec:** v1.0 (2025-10-16) - Public Launch

**This CLAUDE.md:** Created 2025-11-27 - Initial comprehensive guide

---

## Quick Reference Card

### For Creating Skills
```bash
# Initialize
./skill-creator/scripts/init_skill.py <name> --path <dir>

# Develop (order matters)
1. Create scripts/references/assets
2. Update SKILL.md
3. Delete unused examples

# Package & validate
./skill-creator/scripts/package_skill.py <path/to/skill>
```

### For Using Skills in Claude Code
```bash
# Add marketplace
/plugin marketplace add anthropics/skills

# Install plugin
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills

# Use skill
"Use the PDF skill to extract text from file.pdf"
```

### Key Files to Remember
- **Spec:** `agent_skills_spec.md`
- **Guide:** `skill-creator/SKILL.md`
- **Template:** `template-skill/SKILL.md`
- **Config:** `.claude-plugin/marketplace.json`

---

*This guide was created by analyzing the complete repository structure, specifications, and existing skill implementations. It represents the current state as of 2025-11-27.*
