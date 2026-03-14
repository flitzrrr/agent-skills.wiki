# Supported Platforms

Agent Skills supports six AI coding platforms. The CLI handles configuration automatically, but you can also set up manually.

## Platform Details

### Claude Code

| Item | Value |
|------|-------|
| Config file | `CLAUDE.md` in project root |
| Skill location | Referenced by name in `CLAUDE.md` |
| Auto-detected | Yes |

Claude Code reads `CLAUDE.md` at the project root. Skills are referenced by name and the assistant loads the corresponding `SKILL.md` at runtime.

### Antigravity (Google DeepMind)

| Item | Value |
|------|-------|
| Config directory | `~/.gemini/antigravity/.../skills/` |
| Skill location | Symlinked into skills directory |
| Auto-detected | Yes |

### Codex (OpenAI)

| Item | Value |
|------|-------|
| Config directory | `~/.codex/skills/` |
| Skill location | Symlinked into skills directory |
| Auto-detected | Yes |

### OpenCode

| Item | Value |
|------|-------|
| Config directory | `~/.config/opencode/skills/` |
| Skill location | Symlinked into skills directory |
| Auto-detected | Yes |

### Cursor

| Item | Value |
|------|-------|
| Config file | `.cursorrules` in project root |
| Skill location | Rules appended to config |
| Auto-detected | Yes |

### Lovable

| Item | Value |
|------|-------|
| Config directory | `.lovable/` in project root |
| Skill location | Symlinked into directory |
| Auto-detected | Yes |

## Adding Support for Other Platforms

Agent Skills are standard markdown files. Any AI assistant that can read markdown from a directory can use them. To add platform support:

1. Identify where the platform reads its configuration/skills from
2. Symlink the `skills/` directory (or individual skills) to that location
3. Consider opening a [feature request](https://github.com/flitzrrr/agent-skills/issues/new?template=feature_request.md) for CLI auto-detection
