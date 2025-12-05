# CLAUDE.md - AI Assistant Guide

This document provides essential context for AI assistants working with the Awesome Claude Code repository.

## Project Overview

**Awesome Claude Code** is a curated, community-driven list of resources for enhancing Claude Code workflows. It includes slash-commands, CLAUDE.md files, CLI tools, hooks, and other configurations that extend Claude Code's capabilities.

- **Repository**: `anthropics/awesome-claude-code`
- **Version**: 2.0.0
- **License**: MIT
- **Python**: 3.11+

## Architecture

### CSV-First Design

The repository uses a **single source of truth** architecture:

1. **`THE_RESOURCES_TABLE.csv`** - Central database of all 160+ resources
2. **`templates/`** - Templates and category definitions for README generation
3. **`README.md`** - Auto-generated from CSV + templates (never edit directly)

### Key Files

| File | Purpose |
|------|---------|
| `THE_RESOURCES_TABLE.csv` | All resources with metadata (ID, name, category, links, author, license, etc.) |
| `templates/categories.yaml` | Category definitions (10 categories with subcategories, icons, prefixes) |
| `templates/README.template.md` | Main template for README generation |
| `templates/resource-overrides.yaml` | Manual field overrides for specific resources |
| `templates/announcements.yaml` | Announcements displayed in README |
| `Makefile` | Task automation (13+ commands) |
| `pyproject.toml` | Python package configuration |

## Directory Structure

```
awesome-claude-code/
├── THE_RESOURCES_TABLE.csv      # Source of truth for all resources
├── README.md                    # Generated (DO NOT EDIT DIRECTLY)
├── Makefile                     # Development commands
├── pyproject.toml               # Python dependencies & ruff config
├── CONTRIBUTING.md              # User contribution guide
├── HOW_IT_WORKS.md              # Technical documentation
├── scripts/                     # Automation scripts (24 Python files)
│   ├── generate_readme.py       # Generates README from CSV+templates
│   ├── validate_links.py        # URL validation with GitHub API
│   ├── parse_issue_form.py      # Parses GitHub issue submissions
│   ├── create_resource_pr.py    # Creates PRs from approved submissions
│   ├── sort_resources.py        # Sorts CSV by category/name
│   ├── add_resource.py          # Interactive resource addition
│   ├── add_category.py          # Add new categories
│   └── ...
├── templates/                   # README generation templates
├── resources/                   # Sample resources (examples only)
│   ├── slash-commands/          # 25+ slash command examples
│   ├── claude.md-files/         # 24+ CLAUDE.md examples
│   └── ...
├── tests/                       # pytest test suite
└── .github/
    ├── workflows/               # CI/CD automation (6 workflows)
    └── ISSUE_TEMPLATE/          # Issue submission forms
```

## Development Workflows

### Essential Make Commands

```bash
make help           # Show all available commands

# Resource Management
make add_resource   # Interactive resource addition
make add-category   # Add a new category
make submit         # One-command submission workflow

# Validation & Generation
make validate       # Validate all links in CSV
make validate-single URL=<url>  # Validate a single URL
make generate       # Sort CSV + regenerate README
make sort           # Sort resources by category/name

# Code Quality
make format         # Auto-format Python code with ruff
make format-check   # Check formatting without fixing
make test           # Run pytest suite

# Other
make install        # Install dependencies
make clean          # Remove generated files
```

### Workflow: Adding a Resource Locally

1. Run `make add_resource` (interactive mode)
2. Or directly edit `THE_RESOURCES_TABLE.csv`
3. Run `make generate` to regenerate README
4. Run `make test` to verify

### Workflow: Regenerating README

```bash
make generate  # Sorts CSV first, then generates README
```

Never edit `README.md` directly - always modify the CSV or templates.

## CSV Structure

The `THE_RESOURCES_TABLE.csv` has these columns:

| Column | Description | Required |
|--------|-------------|----------|
| ID | Unique identifier (e.g., `cmd-f7a3d829`) | Yes |
| Display Name | Resource name | Yes |
| Category | Main category name | Yes |
| Sub-Category | Optional subcategory | No |
| Primary Link | Main URL | Yes |
| Secondary Link | Additional URL | No |
| Author Name | Creator name | Yes |
| Author Link | Creator profile URL | Yes |
| Active | `TRUE` or `FALSE` | Yes |
| Date Added | ISO date | Yes |
| Last Modified | From GitHub API | Auto |
| Last Checked | Validation timestamp | Auto |
| License | SPDX identifier | Recommended |
| Description | Brief description | Yes |
| Removed From Origin | For tracking deletions | No |

### Resource ID Format

IDs follow the pattern `{prefix}-{8-char-sha256}`:

| Category | Prefix |
|----------|--------|
| Agent Skills | `skill` |
| Workflows & Knowledge Guides | `wf` |
| Tooling | `tool` |
| Status Lines | `status` |
| Hooks | `hook` |
| Output Styles | `output` |
| Slash-Commands | `cmd` |
| CLAUDE.md Files | `claude` |
| Alternative Clients | `client` |
| Official Documentation | `doc` |

## Categories

Defined in `templates/categories.yaml`:

1. **Agent Skills** (skill) - Model-controlled configurations for specialized tasks
2. **Workflows & Knowledge Guides** (wf) - Tightly coupled resource sets
3. **Tooling** (tool) - Applications built on Claude Code
   - IDE Integrations, Usage Monitors, Orchestrators
4. **Status Lines** (status) - Status bar customizations
5. **Hooks** (hook) - Lifecycle hook scripts
6. **Output Styles** (output) - Output formatting (deprecated)
7. **Slash-Commands** (cmd) - Individual command files
   - Version Control & Git, Code Analysis & Testing, Context Loading & Priming, etc.
8. **CLAUDE.md Files** (claude) - Project configuration files
   - Language-Specific, Domain-Specific, Project Scaffolding & MCP
9. **Alternative Clients** (client) - Alternative UIs for Claude Code
10. **Official Documentation** (doc) - Anthropic resources

## Coding Conventions

### Python Style

- **Formatter**: Ruff (line length: 100)
- **Linting**: Ruff with rules: E, W, F, I, N, UP, B, C4, SIM
- **Python version**: 3.11+
- **Type hints**: Full annotations throughout
- **Naming**: snake_case for functions/variables, PascalCase for classes
- **Docstrings**: Module-level, class-level, function-level

### File Organization

- Scripts go in `scripts/`
- Templates go in `templates/`
- Tests go in `tests/` with `test_` prefix
- Sample resources go in `resources/`

### Pre-commit Hooks

The `.pre-commit-config.yaml` enforces:
- Ruff linting and formatting
- pytest test execution
- README regeneration verification
- Large file checks, YAML/JSON validation

## Testing

```bash
make test  # Run all tests
```

Tests are in `tests/`:
- `test_generate_readme.py` - Template rendering, TOC generation
- `test_sort_resources.py` - CSV sorting logic
- `test_category_utils.py` - Category validation
- `test_add_resource.py` - Resource addition
- `test_badge_notification_validation.py` - Badge notification

## CI/CD Workflows

Located in `.github/workflows/`:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `validate-resource-submission.yml` | Issue created/edited | Validates submission form data |
| `approve-resource-submission.yml` | Maintainer comment | Creates PR on `/approve` |
| `validate-links.yml` | Scheduled | Daily link validation |
| `protect-labels.yml` | Label changes | Prevents unauthorized label changes |
| `notify-on-merge.yml` | PR merged | Badge notifications to authors |

## Important Conventions

### DO NOT

- Edit `README.md` directly (it's auto-generated)
- Skip `make generate` after CSV changes
- Add resources without proper ID generation
- Commit without running `make format` and `make test`

### ALWAYS

- Use `make generate` to update README
- Run `make test` before committing
- Follow the CSV column order exactly
- Use SPDX license identifiers
- Keep descriptions concise and non-promotional

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `GITHUB_TOKEN` | GitHub API access (avoids rate limiting) |
| `AWESOME_CC_PAT_PUBLIC_REPO` | Creating notification issues |
| `CREATE_ISSUES` | Enable/disable notification system |

## Common Tasks

### Adding a New Category

```bash
make add-category  # Interactive mode
# OR
make add-category ARGS='--name "My Category" --prefix mycat --icon "🎯"'
```

This updates:
- `templates/categories.yaml`
- GitHub issue template dropdown
- Regenerates README

### Validating a Single URL

```bash
make validate-single URL=https://github.com/user/repo
```

### Bulk Link Validation

```bash
make validate                  # All links
make validate MAX_LINKS=50     # Limited to 50
make validate-github           # GitHub Actions mode (JSON output)
```

## File Reference

### Scripts (key ones)

| Script | Purpose |
|--------|---------|
| `generate_readme.py` | Renders CSV data using templates |
| `validate_links.py` | HTTP checks, GitHub API queries, license detection |
| `parse_issue_form.py` | Extracts form data from GitHub issues |
| `create_resource_pr.py` | Creates branches, commits, PRs |
| `sort_resources.py` | Sorts CSV by category order |
| `add_resource.py` | Interactive resource addition |
| `add_category.py` | Category management |
| `category_utils.py` | Category loading utilities |
| `generate_resource_id.py` | Unique ID generation |

### Template System

The README generation uses:
1. `templates/README.template.md` - Main structure
2. `templates/categories.yaml` - Category definitions with order
3. `templates/resource-overrides.yaml` - Field lock overrides
4. `templates/announcements.yaml` - Announcements content

## Troubleshooting

### README not updating
```bash
make generate  # Regenerates from CSV
```

### Tests failing
```bash
make format  # Fix formatting issues first
make test    # Then run tests
```

### Pre-commit hook blocking
The `check-readme-generated` hook ensures README matches CSV. Run:
```bash
make generate
git add README.md
```

### Validation failing
Check if URL returns HTTP 200. For GitHub repos, ensure they're public.
Use override in `templates/resource-overrides.yaml` for special cases:
```yaml
resource-id:
  skip_validation: true
```
