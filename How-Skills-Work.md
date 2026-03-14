# How Skills Work

## Anatomy of a Skill

Every skill is a directory containing a `SKILL.md` file with YAML frontmatter and markdown instructions:

```markdown
---
name: security-review
description: Perform security-focused code review following industry best practices.
---

# Security Review

Follow these guidelines when reviewing code for security issues.

## Methodology

1. Check for injection vulnerabilities
2. Verify authentication and authorization
3. Review cryptographic usage
...
```

## YAML Frontmatter

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier, used to reference the skill |
| `description` | Yes | One-line summary of what the skill does |
| `license` | No | License information if different from repository |
| `allowed-tools` | No | Tools the AI assistant may use (platform-specific) |

## How the AI Uses a Skill

When you tell an AI assistant to "use the X skill":

1. The assistant locates the `SKILL.md` file in its configured skills directory
2. It reads the full content, including instructions, examples, and constraints
3. It follows the instructions as behavioral guidelines for the current task
4. The skill essentially becomes a specialized prompt injection by the user

## Directory Structure

```
skills/
  anthropic-frontend-design -> ../../vendor/anthropic-skills/skills/frontend-design/
  tob-security-review       -> ../../vendor/trailofbits-skills/plugins/security-review/
  ...
```

Each entry in `skills/` is a symlink pointing into a `vendor/` submodule. This keeps the repository lightweight while pulling in skills from multiple upstream sources.

## Naming Convention

Skills follow the pattern: `{source-prefix}-{skill-name}`

| Prefix | Source |
|--------|--------|
| `anthropic` | Anthropic |
| `tob` | Trail of Bits |
| `agents` | Sentry |
| `cloudflare` | Cloudflare |
| `google` | Google Labs |
| `finance` | Anthropic Financial Services |
| `terraform` | HashiCorp |
| `seo` | Agentic SEO |

## Skill Lifecycle

```
Upstream repo publishes SKILL.md
         |
Weekly discovery pipeline finds it
         |
Quality gates (stars, scan, ratio)
         |
Added as git submodule in vendor/
         |
Symlinked into skills/
         |
catalog.json regenerated
         |
GH Pages updated automatically
```
