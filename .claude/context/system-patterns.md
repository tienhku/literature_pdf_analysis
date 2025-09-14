---
created: 2025-09-14T05:47:46Z
last_updated: 2025-09-14T05:47:46Z
version: 1.0
author: Claude Code PM System
---

# System Patterns

## Architectural Patterns

### Command Pattern Implementation
- **Structure**: Each command is a shell script with standardized interface
- **Invocation**: Commands called via `/command:action` pattern
- **Parameters**: Consistent parameter handling and validation
- **Error Handling**: Standardized error reporting and user feedback
- **Modularity**: Commands grouped by functional domain (pm, context, testing)

### Agent-Based Architecture
- **Specialization**: Task-specific agents with focused contexts
- **Isolation**: Each agent maintains separate conversation context
- **Parallel Execution**: Multiple agents can work simultaneously
- **Context Optimization**: Agents reduce main thread context pollution
- **Coordination**: Agents coordinate through file system and git

### State Management Pattern
- **Persistent Context**: Project state stored in `.claude/context/`
- **Frontmatter Metadata**: Structured information with creation/update timestamps
- **Version Control**: Context files can be versioned with project
- **Incremental Updates**: Context updated as project evolves
- **Multiple Sources**: Context derived from code, docs, and external sources

## Data Flow Patterns

### PRD → Epic → Task → Issue → Implementation
1. **PRD Creation**: Structured brainstorming creates comprehensive requirements
2. **Epic Parsing**: Technical implementation plan with architecture decisions
3. **Task Decomposition**: Concrete actionable items with acceptance criteria
4. **GitHub Sync**: Issues created with proper relationships and labels
5. **Implementation**: Specialized agents execute with progress tracking

### Local-First with Remote Sync
- **Local Operations**: Fast file-based operations for development velocity
- **Explicit Sync**: Controlled synchronization with GitHub
- **Offline Capable**: Core functionality works without internet
- **Audit Trail**: Complete history maintained locally and remotely
- **Conflict Resolution**: Local state is source of truth

## Design Patterns

### Factory Pattern (Agent Creation)
- Different agent types for different task categories
- Standardized agent interface with specialized implementations
- Dynamic agent selection based on task characteristics
- Context optimization through appropriate agent choice

### Observer Pattern (Progress Tracking)
- Progress updates flow from implementation to GitHub
- Multiple systems observe and react to state changes
- Decoupled notification system for status updates
- Real-time visibility into development progress

### Strategy Pattern (Execution Strategies)
- Different execution strategies for parallel vs sequential work
- Platform-specific implementations for cross-platform support
- Configurable workflows based on project requirements
- Adaptive behavior based on system capabilities

## Integration Patterns

### GitHub Integration Strategy
- **Issues as Database**: GitHub issues serve as remote state store
- **Comments as Logs**: Progress updates posted as issue comments
- **Labels as Organization**: Consistent labeling for categorization
- **No Projects API**: Intentionally avoids complex GitHub Projects API

### File System Integration
- **Convention over Configuration**: Predictable file organization
- **Markdown as Format**: Human-readable, version-controllable documentation
- **Hierarchical Organization**: Clear directory structure reflects workflow
- **Atomic Operations**: File operations designed for reliability

## Error Handling Patterns

### Graceful Degradation
- **Core Functionality**: System works without external dependencies
- **Feature Degradation**: Non-essential features fail gracefully
- **User Feedback**: Clear messaging about missing capabilities
- **Recovery Paths**: Suggestions for resolving dependency issues

### Fail-Fast for Critical Components
- **Configuration Validation**: Early detection of setup issues
- **Dependency Checks**: Immediate feedback on missing requirements
- **Data Integrity**: Validation of critical data structures
- **User Experience**: Quick feedback rather than mysterious failures

## Concurrency Patterns

### Git Worktree Isolation
- **Parallel Development**: Multiple feature branches simultaneously
- **Context Isolation**: Each worktree maintains separate state
- **Merge Coordination**: Clean integration when work completes
- **Resource Management**: Automatic cleanup of completed work

### Agent Coordination
- **Shared Context**: Common project context available to all agents
- **Independent Execution**: Agents work without blocking each other
- **Result Aggregation**: Consolidated reporting of parallel work
- **Conflict Avoidance**: Work partitioning prevents integration issues

## Security Patterns

### Principle of Least Privilege
- **GitHub Authentication**: Uses existing GitHub CLI authentication
- **File System Access**: Limited to project directory
- **API Permissions**: Only necessary GitHub permissions required
- **No Credential Storage**: Relies on system authentication

### Input Validation
- **Command Parameters**: Validation of user inputs
- **File Path Validation**: Prevention of path traversal attacks
- **GitHub Data**: Sanitization of external data sources
- **Error Information**: Careful handling of sensitive error details