# CLAUDE.md - AI Assistant Guide for Script Repository

**Last Updated:** 2025-11-15
**Repository:** babycloud/Script
**Purpose:** General-purpose script repository

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Current Structure](#current-structure)
3. [Development Workflows](#development-workflows)
4. [Conventions & Best Practices](#conventions--best-practices)
5. [Working with Scripts](#working-with-scripts)
6. [Git Workflow](#git-workflow)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Repository Overview

This is a general-purpose script repository designed to house utility scripts, automation tools, and helper functions. The repository is currently minimal and can be expanded based on project needs.

### Key Characteristics
- **Type:** Script collection repository
- **Status:** Initial/Minimal setup
- **Primary Language:** Not yet determined (flexible for multiple languages)
- **Structure:** Flat structure with minimal files

### Current State
- Single README.md file
- No package dependencies yet
- No build system configured
- Clean git working directory

---

## Current Structure

```
Script/
├── .git/                 # Git version control
├── README.md             # Basic repository information
└── CLAUDE.md            # This file - AI assistant documentation
```

### Expected Future Structure

As the repository grows, consider organizing scripts into the following structure:

```
Script/
├── bin/                 # Executable scripts
├── lib/                 # Reusable library functions
├── tests/               # Test scripts
├── config/              # Configuration files
├── docs/                # Documentation
├── examples/            # Usage examples
└── utils/               # Utility scripts
```

---

## Development Workflows

### Adding New Scripts

1. **Determine the script purpose and language**
   - Choose appropriate language (bash, python, node, etc.)
   - Consider dependencies and portability

2. **Create the script file**
   - Place in appropriate directory (bin/ for executables)
   - Use descriptive, lowercase names with hyphens: `my-script.sh`

3. **Add proper shebang and permissions**
   ```bash
   # For bash scripts
   #!/usr/bin/env bash

   # For python scripts
   #!/usr/bin/env python3

   # Make executable
   chmod +x script-name.sh
   ```

4. **Include documentation**
   - Add header comments explaining purpose
   - Document parameters and usage
   - Include examples

5. **Test the script**
   - Test with various inputs
   - Check error handling
   - Verify portability if needed

6. **Update README.md**
   - Document the new script
   - Add usage examples
   - Note any dependencies

### Setting Up Dependencies

**For Python scripts:**
```bash
# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Create requirements.txt
pip freeze > requirements.txt
```

**For Node.js scripts:**
```bash
# Initialize package.json
npm init -y

# Install dependencies
npm install <package-name>
```

**For Bash scripts:**
- Document required system utilities in README.md
- Consider adding a `check-dependencies.sh` script

---

## Conventions & Best Practices

### Naming Conventions

- **Scripts:** lowercase with hyphens (`backup-database.sh`)
- **Functions:** snake_case for bash, camelCase for JS, snake_case for Python
- **Constants:** UPPERCASE_WITH_UNDERSCORES
- **Directories:** lowercase, singular nouns

### Code Style

**Bash Scripts:**
- Use `set -euo pipefail` for safety
- Quote all variables: `"${variable}"`
- Use functions for reusable code
- Add error handling

**Python Scripts:**
- Follow PEP 8 style guide
- Use type hints where appropriate
- Include docstrings
- Handle exceptions gracefully

**JavaScript/Node.js:**
- Use ES6+ features
- Prefer `const` over `let`, avoid `var`
- Use async/await for asynchronous operations
- Include JSDoc comments

### Documentation Standards

Every script should include:
1. **Header comment block** with:
   - Purpose/description
   - Author/maintainer
   - Usage examples
   - Parameters/arguments
   - Dependencies
   - Exit codes

2. **Inline comments** for complex logic

3. **README entry** documenting:
   - What the script does
   - How to use it
   - Prerequisites
   - Examples

### Error Handling

- Always validate input parameters
- Provide meaningful error messages
- Use appropriate exit codes:
  - `0` - Success
  - `1` - General error
  - `2` - Misuse (invalid arguments)
  - `126` - Cannot execute
  - `127` - Command not found
  - `130` - Terminated by Ctrl+C

### Security Considerations

- Never hardcode credentials or secrets
- Use environment variables or config files for sensitive data
- Validate and sanitize all inputs
- Be careful with `eval` and similar dynamic execution
- Use secure temporary file creation (`mktemp`)
- Check file permissions before reading/writing

---

## Working with Scripts

### Testing Scripts

1. **Unit Testing:**
   - Bash: Use `bats` (Bash Automated Testing System)
   - Python: Use `pytest` or `unittest`
   - Node.js: Use `jest` or `mocha`

2. **Integration Testing:**
   - Test with realistic data
   - Test error conditions
   - Test edge cases

3. **Manual Testing:**
   - Test with various inputs
   - Check output formatting
   - Verify cleanup on exit

### Debugging

**Bash:**
```bash
# Enable debug mode
bash -x script.sh

# Add debug output in script
set -x  # Enable
set +x  # Disable
```

**Python:**
```python
# Use pdb debugger
import pdb; pdb.set_trace()

# Or use logging
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Running Scripts

```bash
# Direct execution (if executable)
./bin/my-script.sh

# Explicit interpreter
bash bin/my-script.sh
python3 bin/my-script.py

# With arguments
./bin/my-script.sh arg1 arg2 --option value
```

---

## Git Workflow

### Branch Strategy

- **Feature branches:** Use descriptive names with prefixes
  - `feature/add-backup-script`
  - `fix/correct-parsing-error`
  - `docs/update-readme`
  - `claude/` prefix for AI-assisted development

### Commit Messages

Follow conventional commit format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New script or feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(backup): add database backup script

Add automated backup script for PostgreSQL databases with
compression and rotation support.

Closes #123
```

### Pre-commit Checks

Before committing:
1. Ensure scripts are executable (if needed)
2. Check for syntax errors
3. Run tests if available
4. Update documentation
5. Remove debug code
6. Check for hardcoded secrets

---

## AI Assistant Guidelines

### When Working on This Repository

1. **Always check existing structure first**
   - Read README.md for current state
   - Check for existing scripts before creating new ones
   - Look for established patterns

2. **Follow naming conventions**
   - Use consistent naming across scripts
   - Maintain directory structure
   - Keep related files together

3. **Document changes thoroughly**
   - Update README.md for new scripts
   - Add inline documentation
   - Include usage examples
   - Update this CLAUDE.md if structure changes

4. **Prioritize security**
   - Never commit secrets or credentials
   - Validate inputs
   - Use safe file operations
   - Warn about potential security issues

5. **Test before committing**
   - Verify scripts execute correctly
   - Check error handling
   - Test with edge cases
   - Ensure cross-platform compatibility (if required)

6. **Commit workflow**
   - Create feature branches from main
   - Write clear commit messages
   - Push to the designated branch
   - Only commit when explicitly requested

### Script Creation Checklist

When creating a new script:

- [ ] Choose appropriate language and location
- [ ] Add proper shebang line
- [ ] Include header documentation
- [ ] Implement error handling
- [ ] Add input validation
- [ ] Make executable (`chmod +x`)
- [ ] Test with various inputs
- [ ] Update README.md
- [ ] Add usage examples
- [ ] Document dependencies
- [ ] Commit with descriptive message

### Common Tasks

**Adding a bash script:**
```bash
# Create script file
touch bin/new-script.sh
chmod +x bin/new-script.sh

# Add shebang and basic structure
#!/usr/bin/env bash
set -euo pipefail

# Script content here
```

**Adding a Python script:**
```bash
# Create script file
touch bin/new-script.py
chmod +x bin/new-script.py

# Add shebang
#!/usr/bin/env python3
```

**Adding configuration:**
```bash
# Create config directory if needed
mkdir -p config

# Add config file
touch config/settings.conf
```

### Questions to Ask Before Implementation

1. What language is most appropriate for this script?
2. What are the dependencies?
3. Does this need to be cross-platform?
4. What inputs does this script need?
5. How should errors be handled?
6. What security considerations apply?
7. How will this be tested?
8. What documentation is needed?

### Updating This Document

This CLAUDE.md should be updated when:
- Repository structure changes significantly
- New conventions are established
- Development workflows are modified
- New tools or dependencies are added
- Best practices are refined

Keep this document as a living guide that evolves with the repository.

---

## Additional Resources

### Useful Tools

- **ShellCheck:** Bash script linter (https://www.shellcheck.net/)
- **pylint/black:** Python linting and formatting
- **ESLint/Prettier:** JavaScript linting and formatting
- **EditorConfig:** Maintain consistent coding styles

### Learning Resources

- Bash: https://www.gnu.org/software/bash/manual/
- Python: https://docs.python.org/3/
- Node.js: https://nodejs.org/docs/

### Project Links

- Repository: babycloud/Script
- Remote: http://127.0.0.1:25760/git/babycloud/Script

---

**Note for AI Assistants:** This repository is currently minimal and ready for expansion. When adding new scripts or features, establish clear conventions and document them here. Prioritize code quality, security, and maintainability over quick solutions.
