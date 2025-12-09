# Awesome Claude Code - AI Assistant Instructions

This document contains everything you need to know to work with the Awesome Claude Code repository. Upload this file to Claude web/desktop for context.

---

## Quick Reference

| Item | Value |
|------|-------|
| **Repository** | `anthropics/awesome-claude-code` |
| **Purpose** | Curated list of Claude Code resources (slash-commands, CLAUDE.md files, hooks, tools) |
| **Python** | 3.11+ |
| **License** | MIT |
| **Source of Truth** | `THE_RESOURCES_TABLE.csv` |

---

## Architecture: CSV-First Design

```
THE_RESOURCES_TABLE.csv  →  generate_readme.py  →  README.md
         ↑                        ↑
    Single source            templates/
    of truth              (categories.yaml,
                          README.template.md)
```

**Critical Rule**: Never edit `README.md` directly. Always modify the CSV or templates, then run `make generate`.

---

## Directory Structure

```
awesome-claude-code/
├── THE_RESOURCES_TABLE.csv      # 📊 ALL resources (160+) - EDIT THIS
├── README.md                    # 🚫 AUTO-GENERATED - DO NOT EDIT
├── Makefile                     # 🔧 Development commands
├── pyproject.toml               # 📦 Python config & ruff settings
├── CONTRIBUTING.md              # 📝 User contribution guide
├── HOW_IT_WORKS.md              # 📖 Technical documentation
│
├── scripts/                     # 🐍 Automation (24 Python files)
│   ├── generate_readme.py       #    Renders CSV → README
│   ├── validate_links.py        #    URL validation + GitHub API
│   ├── parse_issue_form.py      #    Parses GitHub issue forms
│   ├── create_resource_pr.py    #    Creates PRs from approvals
│   ├── sort_resources.py        #    Sorts CSV by category/name
│   ├── add_resource.py          #    Interactive resource addition
│   ├── add_category.py          #    Category management
│   ├── category_utils.py        #    Category loading utilities
│   └── generate_resource_id.py  #    Unique ID generation
│
├── templates/                   # 📄 README generation
│   ├── README.template.md       #    Main structure template
│   ├── categories.yaml          #    Category definitions (10 categories)
│   ├── resource-overrides.yaml  #    Manual field overrides
│   └── announcements.yaml       #    Announcements content
│
├── resources/                   # 📁 Sample resources (examples only)
│   ├── slash-commands/          #    25+ command examples
│   └── claude.md-files/         #    24+ CLAUDE.md examples
│
├── tests/                       # 🧪 pytest test suite
│   ├── test_generate_readme.py
│   ├── test_sort_resources.py
│   ├── test_category_utils.py
│   └── test_add_resource.py
│
└── .github/
    ├── workflows/               # ⚙️ CI/CD (6 workflows)
    └── ISSUE_TEMPLATE/          #    Submission forms
```

---

## Essential Commands

```bash
# Help
make help              # Show all commands

# Resource Management
make add_resource      # Interactive resource addition
make add-category      # Add new category
make submit            # One-command submission workflow

# Validation & Generation
make validate          # Validate ALL links in CSV
make validate-single URL=<url>  # Validate single URL
make generate          # Sort CSV + regenerate README
make sort              # Sort resources only

# Code Quality
make format            # Auto-format with ruff
make format-check      # Check formatting only
make test              # Run pytest suite

# Setup
make install           # Install dependencies
make clean             # Remove generated files
```

---

## CSV Structure: THE_RESOURCES_TABLE.csv

| Column | Required | Description |
|--------|----------|-------------|
| `ID` | Yes | Unique ID: `{prefix}-{8-char-sha256}` |
| `Display Name` | Yes | Resource name |
| `Category` | Yes | Main category (must match categories.yaml) |
| `Sub-Category` | No | Optional subcategory |
| `Primary Link` | Yes | Main URL |
| `Secondary Link` | No | Additional URL |
| `Author Name` | Yes | Creator name |
| `Author Link` | Yes | Creator profile URL |
| `Active` | Yes | `TRUE` or `FALSE` |
| `Date Added` | Yes | ISO date (YYYY-MM-DD) |
| `Last Modified` | Auto | From GitHub API |
| `Last Checked` | Auto | Validation timestamp |
| `License` | Recommended | SPDX identifier (MIT, Apache-2.0, etc.) |
| `Description` | Yes | Brief description |
| `Removed From Origin` | No | Tracks deleted resources |

---

## Resource ID Prefixes

| Category | Prefix | Example |
|----------|--------|---------|
| Agent Skills | `skill` | `skill-1fc653a0` |
| Workflows & Knowledge Guides | `wf` | `wf-a2b3c4d5` |
| Tooling | `tool` | `tool-e6f7g8h9` |
| Status Lines | `status` | `status-i0j1k2l3` |
| Hooks | `hook` | `hook-m4n5o6p7` |
| Output Styles | `output` | `output-q8r9s0t1` |
| Slash-Commands | `cmd` | `cmd-f7a3d829` |
| CLAUDE.md Files | `claude` | `claude-u2v3w4x5` |
| Alternative Clients | `client` | `client-y6z7a8b9` |
| Official Documentation | `doc` | `doc-c0d1e2f3` |

---

## Categories (in order)

1. **Agent Skills** 🤖 - Model-controlled configurations for specialized tasks
2. **Workflows & Knowledge Guides** 🧠 - Tightly coupled resource sets
3. **Tooling** 🧰 - Applications built on Claude Code
   - IDE Integrations
   - Usage Monitors
   - Orchestrators
4. **Status Lines** 📊 - Status bar customizations
5. **Hooks** 🪝 - Lifecycle hook scripts
6. **Output Styles** 💬 - Output formatting (deprecated)
7. **Slash-Commands** 🔪 - Individual command files
   - Version Control & Git
   - Code Analysis & Testing
   - Context Loading & Priming
   - Documentation & Changelogs
   - CI / Deployment
   - Project & Task Management
   - Miscellaneous
8. **CLAUDE.md Files** 📂 - Project configuration files
   - Language-Specific
   - Domain-Specific
   - Project Scaffolding & MCP
9. **Alternative Clients** 📱 - Alternative UIs for Claude Code
10. **Official Documentation** 🏛️ - Anthropic resources

---

## Python Coding Standards

```python
# Formatter: Ruff (line length: 100)
# Linting rules: E, W, F, I, N, UP, B, C4, SIM
# Python: 3.11+

# Style
- snake_case for functions/variables
- PascalCase for classes
- Full type hints throughout
- Docstrings: module, class, and function level

# File organization
- Scripts → scripts/
- Templates → templates/
- Tests → tests/ (prefix: test_)
- Sample resources → resources/
```

---

## Common Workflows

### Adding a Resource Locally

```bash
# Option 1: Interactive
make add_resource

# Option 2: Direct CSV edit
# 1. Edit THE_RESOURCES_TABLE.csv
# 2. Generate ID: python scripts/generate_resource_id.py "Name" "URL"
# 3. Regenerate: make generate
# 4. Test: make test
```

### Adding a New Category

```bash
# Interactive
make add-category

# Or with arguments
make add-category ARGS='--name "My Category" --prefix mycat --icon "🎯"'
```

### Validating Resources

```bash
make validate                    # All links
make validate MAX_LINKS=50       # Limited
make validate-single URL=https://github.com/user/repo
```

---

## CI/CD Workflows (.github/workflows/)

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `validate-resource-submission.yml` | Issue created/edited | Validates submission form |
| `approve-resource-submission.yml` | Maintainer `/approve` | Creates PR automatically |
| `validate-links.yml` | Scheduled (daily) | Checks all URLs |
| `protect-labels.yml` | Label changes | Prevents unauthorized changes |
| `notify-on-merge.yml` | PR merged | Sends badge notifications |

---

## Pre-commit Hooks

The `.pre-commit-config.yaml` enforces:
- ✅ Ruff linting and formatting
- ✅ pytest test execution
- ✅ README regeneration verification
- ✅ Large file checks
- ✅ YAML/JSON validation

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `GITHUB_TOKEN` | GitHub API access (avoids rate limiting) |
| `AWESOME_CC_PAT_PUBLIC_REPO` | Creating notification issues |
| `CREATE_ISSUES` | Enable/disable notification system |

---

## DO NOT ❌

- Edit `README.md` directly (it's auto-generated)
- Skip `make generate` after CSV changes
- Add resources without proper ID generation
- Commit without running `make format` and `make test`
- Use marketing language in descriptions

## ALWAYS ✅

- Use `make generate` to update README
- Run `make test` before committing
- Follow CSV column order exactly
- Use SPDX license identifiers
- Keep descriptions concise and factual

---

## Troubleshooting

### README not updating
```bash
make generate  # Regenerates from CSV
```

### Tests failing
```bash
make format    # Fix formatting first
make test      # Then run tests
```

### Pre-commit hook blocking
```bash
make generate
git add README.md
```

### Validation failing
- Check URL returns HTTP 200
- Ensure GitHub repos are public
- Use override for special cases:
  ```yaml
  # templates/resource-overrides.yaml
  resource-id:
    skip_validation: true
  ```

---

## Template System

README generation uses these files in order:

1. `templates/README.template.md` - Main structure
2. `templates/categories.yaml` - Category definitions with order
3. `THE_RESOURCES_TABLE.csv` - Resource data
4. `templates/resource-overrides.yaml` - Field locks/overrides
5. `templates/announcements.yaml` - Announcements content

The `generate_readme.py` script combines these to produce `README.md`.

---

## Key Scripts Reference

| Script | Purpose |
|--------|---------|
| `generate_readme.py` | CSV + templates → README |
| `validate_links.py` | HTTP checks, GitHub API, license detection |
| `parse_issue_form.py` | Extract form data from issues |
| `create_resource_pr.py` | Create branches, commits, PRs |
| `sort_resources.py` | Sort CSV by category order |
| `add_resource.py` | Interactive resource addition |
| `add_category.py` | Category management |
| `category_utils.py` | Load/validate categories |
| `generate_resource_id.py` | Create unique `{prefix}-{hash}` IDs |

---

*This document is designed to be uploaded to Claude web/desktop to provide full context for working with the Awesome Claude Code repository.*
