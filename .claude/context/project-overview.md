---
created: 2025-09-14T05:47:46Z
last_updated: 2025-09-14T05:47:46Z
version: 1.0
author: Claude Code PM System
---

# Project Overview

## High-Level Summary

Claude Code PM is a comprehensive workflow management system designed to bridge the gap between product requirements and implemented code. It provides a structured, traceable, and parallel development process that transforms PRDs into production features with full accountability and transparency.

The system operates as a "collaboration protocol" that enables humans and AI agents to work together at scale, using GitHub as the coordination layer and local file systems for rapid iteration.

## Core Features

### 1. PRD Management System
**Comprehensive Brainstorming Engine**
- Guided PRD creation through structured questioning
- Vision, user stories, success criteria, and constraints capture
- Stakeholder analysis and requirement validation
- Export-ready documentation in structured markdown

**PRD Operations**
- List, edit, and status tracking of all PRDs
- Implementation status monitoring
- Cross-referencing with epics and tasks
- Version control integration

### 2. Epic Planning and Management
**Technical Implementation Planning**
- Automatic PRD-to-epic conversion with architectural decisions
- Technical approach documentation
- Dependency mapping and risk analysis
- Resource allocation and timeline estimation

**Epic Operations**
- Decomposition into actionable tasks
- Progress tracking and status reporting
- GitHub synchronization with issue management
- Team coordination and assignment

### 3. Parallel Task Execution
**Multi-Agent Coordination**
- Simultaneous execution of related tasks
- Context optimization to prevent pollution
- Specialized agents for different technical domains
- Intelligent conflict detection and resolution

**Execution Features**
- Git worktree isolation for parallel development
- Real-time progress updates
- Automated testing and validation
- Code quality maintenance

### 4. GitHub Integration
**Native Issue Management**
- Automatic issue creation from tasks
- Parent-child relationships with gh-sub-issue extension
- Label-based organization and filtering
- Comment-based progress updates

**Collaboration Features**
- Team visibility into AI-assisted development
- Human-AI handoff capabilities
- Familiar GitHub workflow integration
- Complete audit trail maintenance

### 5. Context Preservation System
**Persistent Project State**
- Comprehensive context documentation
- Session-independent state management
- Historical decision tracking
- Knowledge base for team members

**Context Operations**
- Automatic context creation and updates
- Context priming for new sessions
- Cross-project context sharing
- Context validation and integrity checks

## Current Implementation State

### Completed Components

**System Architecture**
- Complete command structure with PM, context, and testing commands
- Agent system with specialized task handling
- File organization with clear separation of concerns
- Cross-platform compatibility framework

**Documentation Infrastructure**
- Comprehensive README with workflow explanation
- Detailed command reference (COMMANDS.md)
- Agent documentation (AGENTS.md)
- Installation guides for multiple platforms

**Core Workflow Support**
- PRD creation and management commands
- Epic decomposition and GitHub sync
- Issue tracking and status management
- Progress monitoring and reporting

### Partially Implemented

**GitHub Integration**
- Command structure complete, requires GitHub CLI installation
- Issue synchronization logic implemented
- Parent-child relationships supported via extension
- Authentication and API access pending setup

**Context System**
- Context file structure established
- Initial context creation in progress
- Context priming and updates defined
- Validation and maintenance procedures outlined

### Integration Points

**External Dependencies**
- GitHub CLI for API access
- Git for version control and worktree management
- Standard Unix utilities for text processing
- Bash/shell environment for command execution

**Data Flow Connections**
- Local file system ↔ GitHub Issues
- Context files ↔ Agent specialization
- PRDs ↔ Epic planning
- Tasks ↔ Implementation agents

## Capabilities and Limitations

### Key Capabilities

**Workflow Management**
- End-to-end traceability from idea to code
- Parallel execution with conflict avoidance
- Context preservation across sessions
- Team collaboration through familiar tools

**Development Velocity**
- 5-8x parallel task execution
- Reduced context switching overhead
- Intelligent task prioritization
- Automated progress tracking

**Quality Assurance**
- Structured development process
- Comprehensive documentation generation
- Code-to-requirement mapping
- Systematic testing integration

### Current Limitations

**Setup Requirements**
- GitHub CLI installation and authentication needed
- Git repository recommended for full functionality
- Learning curve for team adoption
- Requires discipline in following structured process

**Scope Boundaries**
- Focused on feature-driven development
- Command-line interface only
- No custom UI or dashboard
- Limited to GitHub for remote coordination

## Architecture Overview

### System Components

**Command Layer**
- `/pm:*` commands for project management
- `/context:*` commands for state management
- Consistent parameter handling and error reporting
- Modular design with clear separation

**Agent System**
- Task-specific agents with specialized knowledge
- Parallel execution with context isolation
- Result aggregation and coordination
- Progress reporting and update management

**Storage Layer**
- Local file system for rapid iteration
- Markdown format for human readability
- Git integration for version control
- GitHub Issues for remote synchronization

**Integration Layer**
- GitHub API access via CLI
- Git worktree management
- Cross-platform script execution
- Standard tool integration

### Data Architecture

**Local State Management**
```
.claude/
├── prds/           # Product requirements
├── epics/          # Implementation plans
├── context/        # Project state
└── agents/         # Specialized contexts
```

**Remote State Synchronization**
- GitHub Issues for task tracking
- GitHub Comments for progress updates
- GitHub Labels for organization
- Pull Requests for code review

This architecture provides the foundation for structured, traceable, and parallel development workflows that scale from solo developers to distributed teams.