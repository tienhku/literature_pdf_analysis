---
created: 2025-09-14T05:47:46Z
last_updated: 2025-09-14T05:47:46Z
version: 1.0
author: Claude Code PM System
---

# Project Style Guide

## Coding Standards and Conventions

### File Naming Conventions

**Markdown Files**
- Use kebab-case for multi-word files: `project-structure.md`
- Descriptive names that clearly indicate content
- Consistent `.md` extension for all documentation
- UPPERCASE for main documentation: `README.md`, `COMMANDS.md`

**Shell Scripts**
- Use kebab-case with `.sh` extension: `pm-init.sh`
- Clear, action-oriented names: `epic-decompose.sh`
- Consistent command pattern: `[domain]-[action].sh`
- No spaces or special characters in filenames

**Directory Structure**
- Use kebab-case for directory names: `project-management`
- Organize by functional domain: `commands/pm/`, `agents/`, `context/`
- Consistent depth and hierarchy
- Clear separation between system and user content

### Code Organization Patterns

**Shell Script Structure**
```bash
#!/usr/bin/env bash
# File: script-name.sh
# Purpose: Brief description of what this script does
# Usage: ./script-name.sh [arguments]

set -euo pipefail  # Strict error handling

# Constants
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly CONFIG_DIR=".claude"

# Functions
function main() {
    # Main logic here
}

# Execute main function with all arguments
main "$@"
```

**Error Handling Standards**
- Use `set -euo pipefail` for strict error handling
- Validate inputs early and provide clear error messages
- Use consistent exit codes: 0 for success, 1 for general errors
- Include helpful usage information in error messages

**Function Naming**
- Use descriptive, action-oriented function names
- Use snake_case for shell functions: `parse_prd_file`
- Group related functions logically
- Include brief comments describing function purpose

### Documentation Standards

**Frontmatter Format**
```yaml
---
created: YYYY-MM-DDTHH:MM:SSZ
last_updated: YYYY-MM-DDTHH:MM:SSZ
version: X.Y
author: Claude Code PM System
---
```

**Markdown Structure**
- Use proper heading hierarchy (H1 → H2 → H3)
- Include table of contents for long documents
- Use consistent formatting for code blocks, lists, and tables
- Include examples and usage patterns where appropriate

**Command Documentation**
- Start with brief one-line description
- Include usage examples
- Document all parameters and options
- Provide expected output examples
- Include error conditions and troubleshooting

### Comment Style

**Shell Script Comments**
```bash
# Single-line comments for brief explanations
# Use consistent spacing after #

# Multi-line explanations should be formatted
# with consistent indentation and clear
# separation from surrounding code

# TODO: Specific actionable items with context
# FIXME: Known issues that need resolution
# HACK: Temporary solutions that need refactoring
```

**Markdown Comments**
```markdown
<!-- Use HTML comments for internal notes -->
<!-- that should not be visible in rendered output -->

<!-- TODO: Content that needs to be added -->
<!-- NOTE: Important information for maintainers -->
```

## Content Conventions

### Language and Tone

**Technical Writing**
- Use clear, concise language
- Avoid jargon except where necessary
- Define technical terms on first use
- Use active voice when possible
- Be specific and actionable in instructions

**User-Facing Documentation**
- Start with what the user wants to accomplish
- Provide context before diving into details
- Include practical examples and real-world scenarios
- Use consistent terminology throughout

**Command Descriptions**
- Use imperative mood: "Create a new PRD" not "Creates a new PRD"
- Be specific about what the command accomplishes
- Include expected outcomes and side effects
- Mention prerequisites and dependencies

### Formatting Patterns

**Code Examples**
```bash
# Always include comments explaining the example
/pm:prd-new feature-name
# This creates a new PRD file and starts the brainstorming process
```

**File Paths**
- Use forward slashes for consistency: `.claude/context/progress.md`
- Include full paths from project root when referencing files
- Use code formatting for file paths: `file.md`
- Be consistent in path representations

**Command References**
- Use code formatting for commands: `/pm:init`
- Include parameters in examples: `/pm:issue-start 1234`
- Show expected output when helpful
- Group related commands logically

### Quality Standards

**Documentation Quality**
- Every feature must have corresponding documentation
- Examples must be tested and verified
- Links must be validated and current
- Screenshots and diagrams should be up-to-date

**Code Quality**
- No magic numbers or hardcoded values without explanation
- Functions should have single, clear responsibilities
- Error messages should be helpful and actionable
- Include cleanup logic for temporary resources

**Consistency Requirements**
- Terminology must be consistent across all documentation
- Command patterns must follow established conventions
- File organization must match documented structure
- Version information must be maintained and current

## Project-Specific Patterns

### GitHub Integration Conventions

**Issue Labeling**
- Use consistent label prefixes: `epic:`, `task:`
- Include feature names in labels: `epic:memory-system`
- Maintain label taxonomy documented in project
- Use descriptive, searchable label names

**Comment Formatting**
- Use markdown formatting in GitHub comments
- Include context links where appropriate
- Maintain professional, technical tone
- Structure updates with clear sections

### Context Management

**Frontmatter Requirements**
- Always include creation and update timestamps
- Use ISO 8601 format for all dates: `2025-09-14T05:47:46Z`
- Include version information for tracking changes
- Maintain consistent author attribution

**Content Organization**
- Use hierarchical structure with clear sections
- Include cross-references to related documents
- Maintain up-to-date status information
- Use consistent formatting across all context files

### Agent Communication

**Progress Reporting**
- Use structured format for status updates
- Include specific accomplishments and next steps
- Reference relevant files and line numbers when applicable
- Maintain clear audit trail of decisions and changes

**Context Sharing**
- Provide sufficient context for other agents to understand
- Use specific references: `file.py:line_number`
- Include rationale for technical decisions
- Document assumptions and constraints clearly

This style guide ensures consistency across the entire Claude Code PM system while maintaining readability and professional quality standards.