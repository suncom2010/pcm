# CLAUDE.md - AI Assistant Guide for PCM Repository

> **Last Updated:** 2026-01-15
> **Repository:** suncom2010/pcm
> **Status:** Initial Setup - Empty Repository

This document provides comprehensive guidance for AI assistants (like Claude) working with this repository. It outlines the codebase structure, development workflows, conventions, and best practices to follow.

---

## Table of Contents

1. [Repository Status](#repository-status)
2. [Git Workflow](#git-workflow)
3. [Codebase Structure](#codebase-structure)
4. [Development Guidelines](#development-guidelines)
5. [Code Conventions](#code-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Documentation Standards](#documentation-standards)
8. [AI Assistant Best Practices](#ai-assistant-best-practices)
9. [Common Tasks](#common-tasks)
10. [Troubleshooting](#troubleshooting)

---

## Repository Status

**Current State:** This is a freshly initialized Git repository with no project content yet.

**Repository Details:**
- **Owner:** suncom2010
- **Repository Name:** pcm
- **Remote Origin:** `http://local_proxy@127.0.0.1:55274/git/suncom2010/pcm`
- **Current Branch:** `claude/claude-md-mkep43l8cpxslnyg-l4MgY`
- **Commits:** None yet

### Next Steps for Repository Initialization

When setting up this repository, consider:

1. **Project Type Selection**
   - Determine language and framework (Node.js, Python, Go, etc.)
   - Initialize package manager (npm, yarn, pip, cargo, etc.)
   - Add appropriate `.gitignore` file

2. **Initial File Structure**
   - Create `README.md` with project overview
   - Add `LICENSE` file if applicable
   - Set up configuration files (package.json, tsconfig.json, etc.)
   - Create source code directories (src/, lib/, etc.)

3. **Development Tools**
   - Configure linting (ESLint, Pylint, etc.)
   - Set up formatting (Prettier, Black, etc.)
   - Add pre-commit hooks if needed
   - Configure testing framework

---

## Git Workflow

### Branch Strategy

**Development Branch Pattern:** `claude/claude-md-<session-id>`

All AI assistant work should be done on feature branches following this pattern:
- Branch naming: `claude/<descriptive-name>-<session-id>`
- Current working branch: `claude/claude-md-mkep43l8cpxslnyg-l4MgY`

### Git Operations Best Practices

#### Pushing Changes

```bash
# Always use the -u flag for first push
git push -u origin <branch-name>

# CRITICAL: Branch must start with 'claude/' and end with session ID
# Otherwise push will fail with 403 HTTP error
```

**Retry Logic for Network Issues:**
- Retry up to 4 times with exponential backoff: 2s, 4s, 8s, 16s
- Only retry on network errors, not authentication failures

#### Fetching and Pulling

```bash
# Prefer fetching specific branches
git fetch origin <branch-name>

# For pulling
git pull origin <branch-name>
```

**Retry Logic:** Same as push operations

#### Committing Changes

**Commit Message Standards:**
- Use clear, descriptive messages
- Follow conventional commits format when applicable:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `refactor:` for code refactoring
  - `test:` for adding/modifying tests
  - `chore:` for maintenance tasks

**Example:**
```bash
git add <files>
git commit -m "feat: add user authentication module"
git push -u origin claude/auth-feature-session123
```

### Git Safety Protocol

- ✅ ALWAYS verify branch before pushing
- ✅ Write descriptive commit messages
- ✅ Commit related changes together
- ❌ NEVER force push to main/master without explicit permission
- ❌ NEVER skip hooks (--no-verify) unless explicitly requested
- ❌ NEVER update git config without permission
- ❌ NEVER run destructive commands (hard reset, etc.) without confirmation

---

## Codebase Structure

> **Note:** This section should be updated once the project structure is established.

### Directory Layout

```
pcm/
├── .git/                  # Git metadata
├── CLAUDE.md              # This file - AI assistant guide
├── README.md              # Project documentation (to be added)
├── .gitignore             # Git ignore patterns (to be added)
├── src/                   # Source code (to be added)
├── tests/                 # Test files (to be added)
├── docs/                  # Additional documentation (to be added)
└── [other directories]    # To be determined based on project type
```

### Key Files and Their Purpose

*To be populated once project is initialized*

---

## Development Guidelines

### Before Making Changes

1. **Read Before Modifying**
   - ALWAYS read files before editing them
   - Understand existing code patterns and conventions
   - Check for related files that might be affected

2. **Plan Your Work**
   - Use TodoWrite tool for multi-step tasks
   - Break down complex changes into smaller steps
   - Update todos as you progress

3. **Verify Context**
   - Ensure you're on the correct branch
   - Check current directory and file locations
   - Review recent commits for context

### While Making Changes

1. **Code Quality**
   - Follow existing code style and patterns
   - Avoid over-engineering - keep solutions simple
   - Don't add features beyond what was requested
   - Only add error handling where truly needed

2. **Security**
   - Watch for common vulnerabilities (XSS, SQL injection, etc.)
   - Validate input at system boundaries
   - Don't expose sensitive information
   - Follow OWASP top 10 guidelines

3. **Testing**
   - Add tests for new functionality
   - Run existing tests before committing
   - Fix any broken tests

### After Making Changes

1. **Verification**
   - Review your changes with git diff
   - Ensure all tests pass
   - Check for unintended side effects

2. **Documentation**
   - Update relevant documentation
   - Add code comments only where logic isn't self-evident
   - Update CLAUDE.md if conventions change

3. **Git Operations**
   - Stage only related changes together
   - Write clear commit messages
   - Push to the correct branch

---

## Code Conventions

> **Note:** Update this section based on the project's chosen language and framework.

### General Principles

1. **Simplicity Over Cleverness**
   - Write code that's easy to understand
   - Prefer explicit over implicit
   - Three similar lines > premature abstraction

2. **Minimal Complexity**
   - Only implement what's needed now
   - Don't design for hypothetical future requirements
   - Avoid unnecessary abstractions

3. **Clean Code**
   - Use meaningful variable and function names
   - Keep functions focused and small
   - Remove unused code completely (no commented-out code)

### Language-Specific Conventions

*To be added based on project language*

### File Organization

*To be added based on project structure*

### Naming Conventions

*To be added based on project requirements*

---

## Testing Strategy

> **Note:** Update this section once testing framework is chosen.

### Testing Framework

*To be determined*

### Test Organization

*To be added*

### Running Tests

```bash
# Commands to be added once project is set up
```

### Writing Tests

*Guidelines to be added*

---

## Documentation Standards

### Code Documentation

- Add comments only where logic isn't self-evident
- Use JSDoc/docstrings for public APIs (if applicable)
- Keep documentation close to the code it describes

### File Documentation

- README.md: Project overview, setup instructions, usage
- CHANGELOG.md: Version history and changes (if applicable)
- CONTRIBUTING.md: Contribution guidelines (if needed)

### Updating This File

When updating CLAUDE.md:
1. Add date to "Last Updated" field
2. Keep formatting consistent
3. Remove "to be added" placeholders as sections are filled
4. Commit with message: `docs: update CLAUDE.md`

---

## AI Assistant Best Practices

### Tool Usage

1. **File Operations**
   - Use `Read` for reading files (not cat/head/tail)
   - Use `Edit` for modifying files (not sed/awk)
   - Use `Write` for creating new files (not echo/heredoc)
   - Use `Bash` only for actual terminal operations

2. **Code Exploration**
   - Use `Task` with `subagent_type=Explore` for codebase exploration
   - Use `Glob` for finding files by pattern
   - Use `Grep` for searching code content
   - Prefer specialized tools over bash commands

3. **Parallel Operations**
   - Run independent operations in parallel when possible
   - Make multiple tool calls in a single message
   - Execute sequentially only when operations depend on each other

### Communication

- Output text directly to communicate with users
- Don't use bash echo or code comments to talk to users
- Be concise and clear
- Use markdown formatting appropriately
- Don't use emojis unless requested

### Task Management

1. **Use TodoWrite for:**
   - Multi-step tasks (3+ steps)
   - Complex implementations
   - Tasks requiring careful planning
   - User-provided task lists

2. **Update Todos:**
   - Mark as `in_progress` before starting
   - Complete immediately after finishing
   - Only one task in_progress at a time
   - Remove irrelevant tasks

3. **Don't Use TodoWrite for:**
   - Single, straightforward tasks
   - Trivial operations
   - Purely informational requests

### Problem-Solving Approach

1. **Understand First**
   - Read relevant code
   - Check existing patterns
   - Understand the full context

2. **Plan**
   - Create todos for complex tasks
   - Break down into manageable steps
   - Consider edge cases

3. **Implement**
   - Make minimal, focused changes
   - Follow existing conventions
   - Test as you go

4. **Verify**
   - Run tests
   - Check for side effects
   - Review changes

---

## Common Tasks

### Starting Work on a New Feature

```bash
# 1. Ensure you're on the correct branch
git status

# 2. If needed, create and switch to feature branch
git checkout -b claude/feature-name-sessionid

# 3. Make your changes
# ... (use appropriate tools)

# 4. Stage and commit
git add <files>
git commit -m "feat: descriptive message"

# 5. Push to remote
git push -u origin claude/feature-name-sessionid
```

### Fixing a Bug

1. Read the relevant code
2. Understand the issue
3. Write/run tests to reproduce
4. Make minimal fix
5. Verify tests pass
6. Commit and push

### Refactoring Code

1. Only refactor if explicitly requested
2. Read all affected code first
3. Make incremental changes
4. Run tests after each change
5. Commit logical chunks separately

### Adding Documentation

1. Update relevant doc files
2. Keep formatting consistent
3. Be clear and concise
4. Include examples where helpful
5. Commit with `docs:` prefix

---

## Troubleshooting

### Git Push Fails with 403

**Problem:** Push fails with HTTP 403 error

**Solution:**
- Verify branch name starts with `claude/`
- Verify branch name ends with session ID
- Check remote URL configuration
- Ensure network connectivity

### Cannot Find Files

**Problem:** Tool reports files not found

**Solution:**
- Use `Glob` to search for files by pattern
- Check current working directory
- Verify file paths are absolute, not relative
- Use `Bash` with `ls` to verify directory contents

### Tests Failing

**Problem:** Tests fail after changes

**Solution:**
- Read test output carefully
- Check what changed
- Verify test expectations are still valid
- Fix code or update tests as appropriate
- Don't mark todos as complete until tests pass

### Merge Conflicts

**Problem:** Conflicts when pulling/merging

**Solution:**
- Carefully review conflicting sections
- Understand both changes
- Resolve preserving intent of both sides when possible
- Test after resolving
- Ask user if uncertain about resolution

---

## Appendix

### Useful Commands

```bash
# Check repository status
git status

# View recent commits
git log --oneline -10

# See unstaged changes
git diff

# See staged changes
git diff --cached

# List all branches
git branch -a

# View remote configuration
git remote -v
```

### Additional Resources

*To be added as project grows*

---

## Revision History

| Date       | Changes                                    | Author  |
|------------|--------------------------------------------|---------|
| 2026-01-15 | Initial creation for empty repository      | Claude  |

---

**Note to Future AI Assistants:**

This document is a living guide. As the project evolves:
- Update sections with actual project details
- Remove placeholder content
- Add project-specific conventions and patterns
- Keep best practices current
- Document lessons learned

When in doubt, read the code first, follow existing patterns, and ask users for clarification on preferences and conventions.
