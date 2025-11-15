# CLAUDE.md - AI Assistant Guide for Script Repository

**Last Updated:** 2025-11-15
**Repository:** babycloud/Script
**Status:** Initial Setup / Early Development

---

## 📋 Repository Overview

This is the **Script** repository - currently a minimal project in its early stages. The repository is set up for script development and automation tasks.

### Current State
- **Type:** Script/Automation Repository
- **Primary Language:** To be determined based on future development
- **Structure:** Minimal - contains only README.md at present
- **Development Stage:** Initial setup

---

## 🗂️ Repository Structure

```
Script/
├── .git/                 # Git version control
├── README.md            # Project overview
└── CLAUDE.md           # This file - AI assistant guide
```

### Expected Future Structure

Based on common script repository patterns, the structure will likely evolve to:

```
Script/
├── src/                 # Source scripts
├── tests/              # Test files
├── docs/               # Documentation
├── config/             # Configuration files
├── utils/              # Utility functions
├── .gitignore          # Git ignore patterns
├── README.md           # Project overview
├── CLAUDE.md          # AI assistant guide
└── [package.json|requirements.txt|Cargo.toml]  # Dependency management
```

---

## 🔧 Development Workflows

### Git Workflow

**Current Branch:** `claude/claude-md-mhzjqmefkdk6nwiy-01UpoL61zr9qCondyf8UdB39`

#### Branch Naming Convention
- Feature branches: `claude/` prefix with session identifier suffix
- All development should occur on designated feature branches
- Never push directly to main/master without explicit permission

#### Commit Guidelines
- Use clear, descriptive commit messages
- Follow conventional commits format when possible:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `refactor:` for code refactoring
  - `test:` for test additions/modifications
  - `chore:` for maintenance tasks

#### Push Protocol
```bash
# Always use the -u flag for first push
git push -u origin <branch-name>

# Branch names must start with 'claude/' and end with session ID
# Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network errors
```

### Development Process

1. **Planning Phase**
   - Use TodoWrite tool to break down complex tasks
   - Understand requirements before coding
   - Review existing code patterns

2. **Implementation Phase**
   - Write clean, well-documented code
   - Follow established conventions
   - Add appropriate error handling

3. **Testing Phase**
   - Write tests for new functionality
   - Ensure existing tests pass
   - Validate edge cases

4. **Review Phase**
   - Self-review changes before committing
   - Check for security vulnerabilities
   - Ensure code quality standards

5. **Documentation Phase**
   - Update relevant documentation
   - Add inline comments for complex logic
   - Update CLAUDE.md if patterns change

---

## 📝 Coding Conventions

### General Principles

1. **Code Quality**
   - Write readable, maintainable code
   - Use meaningful variable and function names
   - Keep functions focused and small
   - Follow DRY (Don't Repeat Yourself) principle

2. **Security**
   - Avoid hardcoding credentials or secrets
   - Validate all user inputs
   - Be cautious of command injection, XSS, SQL injection
   - Follow OWASP Top 10 security practices

3. **Error Handling**
   - Implement proper error handling
   - Provide meaningful error messages
   - Log errors appropriately
   - Fail gracefully

4. **Documentation**
   - Document all public APIs
   - Add comments for complex logic
   - Keep README.md up to date
   - Include usage examples

### Language-Specific Conventions

#### Python (if applicable)
- Follow PEP 8 style guide
- Use type hints for function signatures
- Write docstrings for all functions and classes
- Use virtual environments for dependencies

#### JavaScript/TypeScript (if applicable)
- Use ESLint for code quality
- Follow Airbnb or Standard style guide
- Use TypeScript for type safety when possible
- Handle promises properly with async/await

#### Shell Scripts (if applicable)
- Use `#!/bin/bash` or `#!/bin/sh` shebang
- Use `set -euo pipefail` for safer scripts
- Quote variables to prevent word splitting
- Add usage/help functions

#### Go (if applicable)
- Follow Go code review comments
- Use `gofmt` for formatting
- Write tests alongside code
- Handle errors explicitly

---

## 🤖 AI Assistant Guidelines

### Task Management

1. **Always Use TodoWrite for Complex Tasks**
   - Break down multi-step tasks
   - Track progress visibly for users
   - Mark tasks as completed immediately when done
   - Keep only ONE task in_progress at a time

2. **Communication**
   - Be concise and direct
   - Avoid unnecessary emojis unless requested
   - Focus on facts and technical accuracy
   - Don't use bash echo for communication - output directly

3. **Tool Usage**
   - Use specialized tools over bash commands for file operations
   - Use Task tool with Explore agent for codebase exploration
   - Make parallel tool calls when operations are independent
   - Never guess or use placeholders in tool parameters

### Code Implementation Best Practices

1. **Before Writing Code**
   - Read existing files to understand patterns
   - Check for similar existing implementations
   - Plan the approach using TodoWrite
   - Consider security implications

2. **While Writing Code**
   - Prefer editing existing files over creating new ones
   - Match existing code style and conventions
   - Add proper error handling
   - Include relevant comments

3. **After Writing Code**
   - Review for security vulnerabilities
   - Ensure all tests pass
   - Update documentation
   - Commit with clear messages

### File Operations

- **Read:** Use Read tool for viewing file contents
- **Edit:** Use Edit tool for modifying existing files
- **Write:** Use Write tool only for new files (after reading if file exists)
- **Search:** Use Grep for content search, Glob for file patterns
- **Explore:** Use Task tool with Explore agent for codebase understanding

### Git Operations

1. **Committing**
   - Only commit when explicitly requested
   - Review all changes before committing
   - Use descriptive commit messages
   - Never skip hooks unless requested

2. **Pushing**
   - Always use `-u` flag for new branches
   - Retry on network failures (4 times max)
   - Never force push to main/master
   - Ensure branch names follow convention

3. **Pull Requests**
   - Analyze all commits included in PR
   - Write clear PR summaries
   - Include test plans
   - Return PR URL when complete

---

## 🔍 Common Patterns

### Project Initialization

When setting up new script projects:

1. Create appropriate directory structure
2. Add `.gitignore` file
3. Initialize dependency management
4. Set up testing framework
5. Add basic documentation
6. Configure linting/formatting tools

### Adding New Scripts

1. Place in appropriate directory (e.g., `src/`)
2. Follow naming conventions (lowercase, underscores)
3. Add executable permissions if needed (`chmod +x`)
4. Include usage documentation
5. Write corresponding tests
6. Update main README.md

### Dependencies

- Document all external dependencies
- Use version pinning for reproducibility
- Keep dependencies minimal
- Regularly update for security patches

---

## 🧪 Testing Strategy

### Test Organization
- Co-locate tests with source when appropriate
- Use descriptive test names
- Cover happy paths and edge cases
- Test error conditions

### Running Tests
```bash
# Commands will vary based on project setup
# Update this section as testing framework is established
```

---

## 📚 Resources & References

### Documentation
- README.md - Project overview and usage
- CLAUDE.md - This file, for AI assistants
- Inline code comments - Implementation details

### External Resources
- Repository: http://127.0.0.1:58479/git/babycloud/Script
- Issues: Track via GitHub issues (if applicable)

---

## 🚀 Getting Started (For AI Assistants)

### First Time Working on This Repository

1. **Orient Yourself**
   ```bash
   # Check current branch
   git branch

   # View recent commits
   git log --oneline -10

   # Check working directory status
   git status
   ```

2. **Understand the Task**
   - Read the user's request carefully
   - Ask clarifying questions if needed
   - Plan approach before implementing

3. **Set Up Task Tracking**
   - Use TodoWrite to break down the task
   - Keep user informed of progress
   - Mark tasks complete as you finish them

4. **Implement Changes**
   - Follow conventions in this guide
   - Write clean, secure code
   - Test your changes

5. **Commit and Push**
   - Review all changes
   - Commit with clear message
   - Push to designated branch

### Quick Reference Commands

```bash
# View file structure
find /home/user/Script -type f -not -path "*/\.git/*"

# Search for patterns in code
grep -r "pattern" /home/user/Script --exclude-dir=.git

# Check git status
git status

# View uncommitted changes
git diff

# Commit changes
git add .
git commit -m "feat: descriptive message"

# Push to remote
git push -u origin <branch-name>
```

---

## ⚠️ Important Reminders

### Security
- **NEVER** commit secrets, API keys, or credentials
- Always sanitize user inputs
- Be aware of injection vulnerabilities
- Use secure communication protocols

### Git Safety
- **NEVER** update git config without permission
- **NEVER** force push to main/master
- **NEVER** skip hooks (--no-verify) without request
- Always verify branch before pushing

### Code Quality
- Prefer editing existing files over creating new ones
- Don't create documentation files unless requested
- Match existing code style
- Keep changes focused and minimal

### Communication
- Be objective and factual
- Avoid excessive praise or validation
- Correct errors honestly
- Ask questions when uncertain

---

## 🔄 Maintenance

### Updating This Document

This CLAUDE.md file should be updated when:
- Project structure changes significantly
- New conventions are established
- Development workflows evolve
- New tools or frameworks are added
- Important patterns emerge

### Review Schedule
- Review after major feature additions
- Update when onboarding patterns change
- Revise based on recurring issues
- Keep in sync with README.md

---

## 📞 Support & Feedback

For issues or questions about this repository:
- Check existing documentation first
- Review git history for context
- Ask user for clarification when needed
- Provide detailed error messages and context

---

**Remember:** This guide is a living document. As the repository evolves, so should this documentation. Always prioritize clarity, security, and maintainability in your work.
