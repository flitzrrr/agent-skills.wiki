# Quality Gates

Every candidate skill source must pass six automated checks before integration. Sources that fail any gate are rejected.

## Gate Summary

| Gate | Threshold | Rationale |
|------|-----------|-----------|
| Star Threshold | min 50 | Community validation ensures real-world adoption |
| Skill Count | min 3 SKILL.md | No placeholder repos; must provide meaningful coverage |
| Content Ratio | min 30% markdown | Skills should be documentation, not code |
| Code Scan | no eval/exec/subprocess | Detects obfuscated or potentially malicious patterns |
| Credential Scan | no passwords/API keys | Ensures no hardcoded secrets in JSON or env files |
| License | OSS required | Must have a recognized open-source license |

## Detailed Checks

### 1. Star Threshold (min 50)

The repository must have at least 50 GitHub stars. This serves as a basic community validation signal -- repos with fewer stars are more likely to be abandoned, low-quality, or malicious.

### 2. Skill Count (min 3 SKILL.md)

The repository must contain at least 3 `SKILL.md` files. This ensures the source provides meaningful skill coverage and isn't a placeholder repo with a single trivial skill.

### 3. Content Ratio (min 30% markdown)

At least 30% of the files in the repository must be markdown (`.md`). Agent skills are primarily documentation. A low markdown ratio suggests the repository is mainly code, which is not the purpose of this project.

### 4. Code Scan

The scanner looks for potentially dangerous patterns in `.py` and `.js` files:
- `eval` / `exec`
- `__import__`
- `subprocess.call`
- `os.system`

A few occurrences are tolerated (threshold: 3 files), but widespread use triggers rejection.

### 5. Credential Scan

The scanner checks `.json` and `.env` files for:
- `password` fields
- `api_key` entries
- `secret_key` / `private_key` values

Any match triggers rejection.

### 6. License Check

The repository must have a recognized open-source license (e.g., MIT, Apache-2.0, BSD). Each vendored submodule retains its original license. The Agent Skills Hub itself is MIT licensed for its tooling and documentation.

## Pipeline Execution

These gates run automatically every Monday as part of the [Weekly Discovery](Weekly-Discovery) pipeline. Results are reported in a GitHub issue labeled `automation`.
