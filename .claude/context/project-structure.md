---
created: 2025-09-14T05:47:46Z
last_updated: 2025-09-14T05:47:46Z
version: 1.0
author: Claude Code PM System
---

# Project Structure

## Directory Organization

```
pm5/
├── .claude/                    # Claude Code system files
│   ├── agents/                # Task-oriented agents
│   ├── commands/              # Command definitions
│   │   ├── context/           # Context management commands
│   │   ├── pm/                # Project management commands
│   │   └── testing/           # Testing commands
│   ├── context/               # Project-wide context files (this directory)
│   ├── epics/                 # PM's local workspace
│   ├── prds/                  # Product Requirements Documents
│   ├── rules/                 # Rule files and guidelines
│   ├── scripts/               # Utility scripts
│   │   └── pm/                # PM-specific scripts
│   ├── CLAUDE.md              # System instructions and rules
│   └── README.md              # Claude system documentation
├── install/                   # Installation scripts and resources
├── .gitignore                 # Git ignore patterns
├── AGENTS.md                  # Agent documentation
├── CLAUDE.md                  # Project-specific Claude instructions
├── COMMANDS.md                # Command reference documentation
├── LICENSE                    # MIT License
├── README.md                  # Main project documentation
└── screenshot.webp            # Project screenshot
```

## Key Directories

### `.claude/` - System Core
- **agents/**: Specialized agents for different tasks
- **commands/**: Command implementations organized by function
- **context/**: Persistent project context (this directory)
- **epics/**: Local workspace for epic management
- **prds/**: Product Requirements Documents storage
- **rules/**: System rules and conventions
- **scripts/**: Automation and utility scripts

### Root Level
- **install/**: Installation utilities and platform-specific scripts
- Documentation files (README, COMMANDS, AGENTS, etc.)
- Project assets and screenshots

## File Naming Patterns

### Context Files
- All context files use kebab-case: `project-structure.md`
- Descriptive names indicating content type
- `.md` extension for Markdown format

### Epic and Task Files
- Tasks start as `001.md`, `002.md` during decomposition
- After GitHub sync, renamed to `{issue-id}.md` (e.g., `1234.md`)
- Epic files named `epic.md`

### Documentation
- UPPERCASE for main documentation: `README.md`, `COMMANDS.md`
- Consistent `.md` extension throughout

## Module Organization

The system is organized into functional modules:

1. **Context Management** (`context/`): Project state and documentation
2. **Project Management** (`pm/`): Epic and task workflow
3. **Agent System** (`agents/`): Specialized task execution
4. **Command Interface** (`commands/`): User interaction layer
5. **Documentation**: Comprehensive guides and references

## Integration Points

- GitHub Issues for remote tracking
- Git worktrees for parallel development
- Local file system for rapid iteration
- Command-line interface for user interaction

This structure supports the core workflow: PRD → Epic → Tasks → GitHub → Implementation.