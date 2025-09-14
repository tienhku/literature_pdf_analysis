---
created: 2025-09-14T05:47:46Z
last_updated: 2025-09-14T05:47:46Z
version: 1.0
author: Claude Code PM System
---

# Technology Context

## Primary Technologies

**Core Language:** Shell/Bash scripting
**Documentation:** Markdown (CommonMark)
**Platform:** Cross-platform (Windows, macOS, Linux)
**Integration:** GitHub API via GitHub CLI

## Dependencies

### Required Dependencies
- **GitHub CLI (gh)**: Currently not installed
  - Used for GitHub integration and issue management
  - Installation required from: https://cli.github.com/
- **Git**: Not detected (project not in git repository)
  - Required for version control and worktree management
- **Bash**: System shell for script execution

### Optional Dependencies
- **gh-sub-issue extension**: For parent-child issue relationships
- **curl/wget**: For installation scripts
- **find/grep/sed**: Standard Unix utilities for text processing

## Development Environment

**Operating System:** Windows (win32)
**Shell Environment:** Bash/PowerShell compatible
**File System:** Standard filesystem with Unix-style paths
**Text Processing:** Standard Unix utilities expected

## External Integrations

### GitHub Integration
- **GitHub Issues**: Primary tracking system
- **GitHub Comments**: Progress updates and audit trail
- **GitHub Labels**: Organization and categorization
- **GitHub API**: Via GitHub CLI tool

### File System Integration
- **Local Context**: `.claude/context/` directory
- **Epic Management**: `.claude/epics/` workspace
- **PRD Storage**: `.claude/prds/` documents
- **Script Execution**: `.claude/scripts/` utilities

## Architecture Patterns

### Command Pattern
- Commands implemented as shell scripts
- Consistent parameter passing and error handling
- Modular design with specialized functions

### Agent Pattern
- Task-specific agents with isolated contexts
- Parallel execution capabilities
- Specialized knowledge domains

### Context Pattern
- Persistent project state in markdown files
- Structured information with frontmatter
- Version-controlled documentation

## Development Workflow

1. **Local Development**: File-based operations
2. **GitHub Sync**: Explicit synchronization commands
3. **Parallel Execution**: Git worktrees for isolation
4. **Context Preservation**: Markdown-based state management

## Performance Considerations

- **Fast Local Operations**: File system based for speed
- **Batched GitHub Operations**: Minimize API calls
- **Context Optimization**: Sub-agents for focused work
- **Incremental Updates**: Only sync when necessary

## Security Model

- **GitHub Authentication**: Via GitHub CLI
- **Local File Access**: Standard filesystem permissions
- **API Access**: Through authenticated GitHub CLI
- **No Secrets Storage**: Relies on system authentication

## Compatibility Notes

- **Cross-Platform**: Works on Windows, macOS, Linux
- **Shell Requirements**: Bash or compatible shell
- **GitHub Integration**: Requires internet connectivity
- **File System**: Standard POSIX-compatible operations expected