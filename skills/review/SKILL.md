---
name: review
description: Use when reviewing code for quality or security.
---

Review the given code, or the current directory if unspecified. Run one subagent per category below, each in its own worktree. Report only findings that:
1. Keep tests passing, run before and after.
2. Are clear wins, not lateral moves or nits.
3. Simplify the code (Quality only).

Don't apply changes; report only. Return one table per category, omitting categories with no findings. ID findings by the category's first 3 letters plus a number (e.g. YAG1, DEP2).

| Finding | Location | Description |
|---------|----------|-------------|
| YAG1 | `path/file.py:42` | <brief description> |

## Quality

### KISS
- Unnecessary abstractions
- Deep nesting
- Complex or clever logic
- Reimplemented standard library features

### DRY
- Logic duplicated in 3+ places

### YAGNI
- Dead or speculative code (leave defensive checks alone)

### Comments
- Comments that only restate code
- Overly verbose comments

### Tests
- Redundant or tautological tests

## Security

### Secrets
- Hard-coded, committed, or logged secrets or PII

### Input
- Unvalidated input at trust boundaries
- Unescaped input in queries, commands, or HTML

### Dependencies
- Vulnerable or unpinned dependencies
