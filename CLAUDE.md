# CLAUDE.md - AI Assistant Guide for Script Repository

**Last Updated**: 2025-11-15
**Repository**: babycloud/Script
**Current Branch**: claude/claude-md-mhzjx3hjkly9gi4j-01AfcnzdW7uWvj7cqQqVVxgv

---

## Repository Overview

### Current State
This is a minimal repository currently containing only a README.md file. The repository appears to be in its initial stages and is ready for development.

### Repository Information
- **Name**: Script
- **Owner**: babycloud
- **Primary Language**: TBD (to be determined based on future development)
- **Git Remote**: http://local_proxy@127.0.0.1:29558/git/babycloud/Script

---

## Codebase Structure

### Current Directory Layout
```
Script/
├── .git/              # Git repository metadata
├── README.md          # Repository introduction
└── CLAUDE.md          # This file - AI assistant guide
```

### Expected Future Structure
As the repository grows, consider organizing code following these common patterns:

```
Script/
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
├── scripts/           # Utility scripts
├── config/            # Configuration files
├── .gitignore         # Git ignore patterns
├── README.md          # Project overview
├── CLAUDE.md          # AI assistant guide
└── LICENSE            # License file (if applicable)
```

---

## Development Workflows

### Branch Strategy

**Feature Branches**:
- All development work should be done on feature branches
- Current development branch: `claude/claude-md-mhzjx3hjkly9gi4j-01AfcnzdW7uWvj7cqQqVVxgv`
- Branch naming convention for AI assistants: `claude/<descriptive-name>-<session-id>`
- **CRITICAL**: Branch names must start with 'claude/' and end with the matching session ID

### Git Operations

**Pushing Changes**:
```bash
git push -u origin <branch-name>
```
- Always use the `-u` flag for new branches
- Branch must start with 'claude/' and end with session ID (403 error otherwise)
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network failures

**Fetching/Pulling**:
```bash
git fetch origin <branch-name>
git pull origin <branch-name>
```
- Prefer fetching specific branches
- Retry up to 4 times with exponential backoff on network failures

**Committing**:
- Write clear, descriptive commit messages
- Follow conventional commit format when possible:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `refactor:` for code refactoring
  - `test:` for adding tests
  - `chore:` for maintenance tasks

### Pull Request Workflow

When creating pull requests:
1. Ensure all changes are committed to the feature branch
2. Push the branch to remote
3. Create PR with clear title and description
4. Include:
   - Summary of changes (1-3 bullet points)
   - Test plan (bulleted checklist)
   - Any breaking changes or migration notes

---

## Key Conventions

### Code Style
*To be established based on the primary language(s) adopted*

**General Principles**:
- Write clean, readable code
- Follow DRY (Don't Repeat Yourself)
- Use meaningful variable and function names
- Comment complex logic
- Keep functions focused and single-purpose

### File Organization
- One primary class/module per file (language dependent)
- Group related functionality together
- Use clear, descriptive file names
- Maintain consistent file structure across similar components

### Testing
*To be established when testing framework is chosen*

**Best Practices**:
- Write tests for new features
- Maintain or improve test coverage
- Run tests before committing
- Include both unit and integration tests where appropriate

### Documentation
- Update README.md for major changes
- Update CLAUDE.md when workflows or conventions change
- Document complex algorithms or business logic
- Keep inline comments up-to-date with code changes

---

## Security Considerations

### Code Security
- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Validate and sanitize all inputs
- Be aware of common vulnerabilities:
  - SQL Injection
  - Cross-Site Scripting (XSS)
  - Command Injection
  - Path Traversal
  - OWASP Top 10

### File Handling
- Be cautious with files containing:
  - `.env` files
  - `credentials.json`
  - Private keys
  - Configuration with secrets
- Add sensitive files to `.gitignore`

---

## AI Assistant Guidelines

### Task Management

**Use TodoWrite Tool**:
- Create todos for multi-step tasks (3+ steps)
- Mark one task as `in_progress` at a time
- Complete tasks immediately after finishing
- Keep todo list current and relevant

**When to Use Todos**:
- Complex multi-step implementations
- Multiple related tasks
- User provides explicit task list
- Tasks requiring careful tracking

**When NOT to Use Todos**:
- Single, straightforward tasks
- Trivial operations
- Simple file reads or searches

### Tool Usage

**File Operations**:
- Use `Read` for reading files (not `cat`)
- Use `Edit` for modifying files (not `sed`/`awk`)
- Use `Write` for creating new files (not `echo` redirection)
- Use `Glob` for finding files by pattern
- Use `Grep` for searching file contents

**Code Exploration**:
- Use `Task` tool with `subagent_type=Explore` for codebase exploration
- Use parallel tool calls when operations are independent
- Use sequential tool calls when operations depend on previous results

**Communication**:
- Output text directly to communicate with user
- NEVER use bash `echo` or comments to communicate
- Be concise and clear
- Avoid emojis unless requested

### Best Practices

**Before Making Changes**:
1. Understand the current state (read relevant files)
2. Plan the implementation (use TodoWrite for complex tasks)
3. Consider security implications
4. Check for existing patterns to follow

**While Implementing**:
1. Make focused, incremental changes
2. Test as you go
3. Keep commits atomic and well-described
4. Update documentation alongside code

**After Completing**:
1. Verify all changes work as expected
2. Run tests if available
3. Update todos to reflect completion
4. Push to the designated branch

### Common Pitfalls to Avoid

- ❌ Don't create unnecessary files (prefer editing existing files)
- ❌ Don't commit without being explicitly asked
- ❌ Don't use bash for file operations (use specialized tools)
- ❌ Don't batch todo completions (complete immediately)
- ❌ Don't guess or use placeholders in tool parameters
- ❌ Don't push to wrong branch (must match session ID)
- ❌ Don't skip verification after making changes
- ❌ Don't introduce security vulnerabilities

---

## Project-Specific Notes

### Current Development Status
- **Stage**: Initial/Bootstrap
- **Primary Focus**: TBD
- **Active Features**: None yet

### Dependencies
*To be documented as dependencies are added*

### Build & Run Instructions
*To be documented when build system is established*

### Testing Instructions
*To be documented when tests are added*

### Deployment
*To be documented when deployment process is established*

---

## Future Considerations

### Potential Enhancements
As the repository grows, consider:

1. **Continuous Integration**: Set up CI/CD pipelines
2. **Linting**: Add code quality tools
3. **Type Checking**: If applicable to chosen language
4. **Code Coverage**: Track and maintain test coverage
5. **Documentation Generation**: Automated docs from code comments
6. **Issue Templates**: Standardized issue reporting
7. **PR Templates**: Consistent pull request format

### Scalability
When the codebase grows:
- Establish module boundaries
- Define clear interfaces between components
- Consider dependency injection for testability
- Plan for configuration management
- Think about logging and monitoring

---

## Questions & Support

### For AI Assistants
- When uncertain about conventions, refer to this document
- If new patterns emerge, update this file
- For repository-specific questions, analyze existing code patterns
- When in doubt, ask the user for clarification

### For Humans
- This file is maintained to help AI assistants work effectively
- Update this file when conventions change
- Keep it concise but comprehensive
- Review and update regularly

---

## Changelog

### 2025-11-15
- Initial CLAUDE.md creation
- Documented repository structure
- Established git workflows
- Set AI assistant guidelines

---

**Note**: This document should be updated as the repository evolves to reflect current practices, conventions, and architectural decisions.
