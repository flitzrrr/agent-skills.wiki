# Contributing

Thank you for your interest in contributing to the Agent Skills Hub.

## Ways to Contribute

### 1. Add a New Skill Source

If you know a GitHub repository with high-quality SKILL.md files:

1. Check it meets the [Quality Gates](Quality-Gates) (50+ stars, 3+ skills, 30%+ markdown)
2. Open a [New Source issue](https://github.com/flitzrrr/agent-skills/issues/new?template=new_source.md)
3. Or wait for the [weekly pipeline](Weekly-Discovery) to discover it automatically

### 2. Report a Bug

Found a broken skill or CLI issue? Open a [bug report](https://github.com/flitzrrr/agent-skills/issues/new?template=bug_report.md).

### 3. Request a Feature

Have an idea? Open a [feature request](https://github.com/flitzrrr/agent-skills/issues/new?template=feature_request.md).

### 4. Improve Documentation

Documentation improvements are always welcome. Fork the repo, make your changes, and open a PR.

## Pull Request Guidelines

Before submitting a PR, ensure:

- [ ] Documentation is in sync with code changes
- [ ] No emojis in code, docs, or commit messages
- [ ] README is updated if skills/sources changed
- [ ] Commit messages follow conventional format (`feat:`, `fix:`, `docs:`, `chore:`)

## Naming Convention for Skills

Skills follow the pattern: `{source-prefix}-{skill-name}`

The prefix is derived from the vendor directory name. Examples:
- `anthropic-frontend-design` (from `vendor/anthropic-skills`)
- `tob-security-review` (from `vendor/trailofbits-skills`)
- `cloudflare-workers` (from `vendor/cloudflare-skills`)

## Code Style

- No emojis anywhere in the codebase
- JavaScript: Node.js 20+, CommonJS modules
- Shell: POSIX-compatible where possible
- Markdown: GitHub Flavored Markdown (GFM)

## License

By contributing, you agree that your contributions will be licensed under the project's MIT license. Vendored submodules retain their original licenses.
