# default-claude.ai
The default claude code repository.

## Claude Instructions

This repository is configured for use with [Claude Code](https://claude.ai/code), Anthropic's official CLI for Claude.

### Getting Started

1. Install Claude Code:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

2. Authenticate:
   ```bash
   claude
   ```

3. Start using Claude Code in this repository:
   ```bash
   claude "describe this repository"
   ```

### Usage

Claude Code can help you with:

- **Code generation** — write new features, functions, and modules
- **Bug fixing** — diagnose and fix issues in your codebase
- **Code review** — analyze code for quality, security, and correctness
- **Refactoring** — improve code structure and readability
- **Testing** — write and run tests
- **Documentation** — generate and update docs

### Key Commands

| Command | Description |
|---------|-------------|
| `claude` | Start an interactive session |
| `claude "<task>"` | Run a one-shot task |
| `claude --help` | Show all available options |
| `/help` | In-session help |
| `/clear` | Clear conversation context |

### Configuration

Project-specific settings are stored in `.claude/settings.json`. You can customize:

- Allowed tools and permissions
- Environment variables
- Hooks for automated behaviors

### Resources

- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- [Anthropic API Reference](https://docs.anthropic.com/api)
- [Report Issues](https://github.com/anthropics/claude-code/issues)
