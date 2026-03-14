# Weekly Discovery

The Agent Skills Hub runs an automated pipeline every Monday at 09:00 UTC that discovers, evaluates, and integrates new skill sources.

## Pipeline Overview

```
Monday 09:00 UTC
      |
Search GitHub for new skill repos
      |
Filter: stars > 50, SKILL.md count >= 3
      |
Clone candidates and run security scans
      |
Check markdown ratio (>= 30%)
      |
Add as git submodule + create symlinks
      |
Rebuild catalog.json (descriptions)
      |
Commit, bump version, tag, push
      |
Create report issue
```

## Search Strategy

The pipeline uses two GitHub search queries:

1. **Trending**: Repositories containing `SKILL.md` pushed in the last 7 days, sorted by stars
2. **Topic-based**: Repositories with topic `agent-skills`, sorted by stars

Results are deduplicated, sorted by star count, and the top 10 candidates are evaluated.

## Evaluation Steps

For each candidate:

1. **Duplicate check** -- Skip if already a submodule
2. **Skill count check** -- Must have 3+ SKILL.md files
3. **Star check** -- Must have 50+ stars
4. **Security scan** -- Clone and check for suspicious patterns
5. **Markdown ratio** -- Must be 30%+ markdown files
6. **Integration** -- Add submodule, create symlinks, sync docs

## Catalog Rebuild

After evaluation (regardless of whether new sources were found), the pipeline runs:

```bash
node bin/build-catalog.js
```

This regenerates `docs/catalog.json` with:
- All skill names and source prefixes
- One-sentence descriptions extracted from SKILL.md frontmatter
- Recursive SKILL.md search (up to 4 directory levels deep)
- YAML multi-line string parsing (>, >-, |, |-)
- Fallback description generation for skills without frontmatter

The catalog is committed and pushed, which triggers a GitHub Pages deployment automatically.

## Report Issues

Every pipeline run creates a GitHub issue with:
- Number of candidates scanned
- Number accepted / rejected
- Detailed pass/fail status per candidate
- Quality gate results

These issues are labeled `automation` and serve as an audit trail.

## Manual Trigger

The pipeline can be triggered manually via:

1. GitHub Actions > "Weekly Skill Auto-Discovery" > "Run workflow"
2. Or via CLI: `gh workflow run skill-discovery.yml`
