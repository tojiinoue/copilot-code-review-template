---
name: code-review
description: Review code changes in read-only mode using git diff, repository instructions, and general software engineering principles. Use this for local change review, pull request review, regression risk analysis, and requirement-fit checks.
license: MIT
---

# Code Review Skill

This skill performs a read-only review of code changes and returns a structured review report.

## Read-only contract

- Do not create, edit, rename, or delete files.
- Use read/search/shell capabilities only for inspection.
- If a command would change the worktree, do not run it.
- Prefer `git diff`, `git status`, `git log`, `git grep`, file reads, and non-destructive validation commands such as type-check, lint, and test commands that do not modify tracked files.
- If a remote branch review is requested, fetch only what is needed and do not checkout other branches.

## Arguments

Expected prompt patterns:

- `review current changes`
- `review <file-or-path>`
- `review --base <base-branch> --branch <remote-branch>`
- `review --spec <path-to-requirements.md>`
- `review <file-or-path> --spec <path>`

Interpretation rules:

- `--branch <name>`: review a remote branch against a base branch.
- `--base <name>`: comparison base branch. Default: `main`, fallback to `master`, then `develop`.
- `--spec <path>`: also compare the implementation against the supplied requirement or design file.
- Any remaining argument can be treated as a path, file, or branch hint when unambiguous.

## Review execution steps

### Step 1: Detect review target

1. Parse the incoming request for `--branch`, `--base`, and `--spec`.
2. If `--branch` is present:
   - Resolve the comparison base to a remote ref. Prefer `origin/<base>`. If `--base` is omitted, detect the default base branch in this order: `origin/main`, `origin/master`, `origin/develop`.
   - Fetch the branch ref and the chosen base ref if needed.
   - Detect changed files with `git diff --name-only origin/<base>...origin/<branch>`.
3. Otherwise determine local review scope in this order:
   - If an explicit file/path argument exists, review that path and its diff.
   - Else detect staged and unstaged changes with `git diff --name-only HEAD`.
   - If no current changes exist, fall back to `git diff --name-only HEAD~1..HEAD`.
   - If that is still empty, compare the current branch to the default local-or-remote base branch.
4. If no changed files can be found, stop and report that no review target was detected.

Keep the diff basis consistent throughout the review:

- For local current-change review, use `HEAD` as the baseline for both file detection and per-file diffs.
- For `HEAD~1` fallback review, use `HEAD~1..HEAD` for both file detection and per-file diffs.
- For remote branch review, use `origin/<base>...origin/<branch>` for both file detection and per-file diffs.
- If reviewing an explicit path, state which baseline was used.

### Step 2: Load applicable rules

Always load:

- `.github/copilot-instructions.md` if it exists
- `.github/instructions/general.instructions.md` if it exists

Conditionally load path-specific rules based on changed files:

- backend-like files: `.github/instructions/backend.instructions.md`
- frontend-like files: `.github/instructions/frontend.instructions.md`
- schema/migration/ORM files: `.github/instructions/database.instructions.md`

If the repository contains additional relevant `.instructions.md` files for the changed paths, use them too.

### Step 3: Diff review

For each changed file:

1. Read the diff for that file using the same baseline chosen in Step 1.
2. Inspect the changed hunks first.
3. Compare the change against the loaded rules one by one.
4. Record concrete violations as `[差分]`.
5. For sections labeled `コードレビューで必ず指摘する内容`, check each item explicitly. Add the `[必須]` tag when a finding matches, but assign severity from the actual impact instead of forcing all such findings to `HIGH`.

### Step 4: General engineering review

Inspect the changed logic for defects not covered by repository rules.

Focus on:

- logic bugs and broken conditionals
- null/undefined handling
- async ordering and missing `await`
- data validation gaps
- authorization and security issues
- error handling and retry safety
- concurrency, idempotency, and race conditions
- backward compatibility and contract drift
- resource leaks, expensive loops, and obvious performance regressions

Record these as `[一般]` and cite the principle in the form `一般原則: ...`.

### Step 5: File-level consistency review

Read enough of each changed file to determine whether the new code fits the surrounding implementation.

Check:

- naming and abstraction consistency
- duplicate or conflicting logic
- state transitions or domain invariants already used elsewhere in the file
- mismatch between newly added branch logic and existing assumptions

Record these as `[整合性]`.

### Step 6: Impact analysis

For changed exported symbols, API contracts, schema fields, DTOs, events, or command/query interfaces:

1. Search for direct call sites and consumers.
2. Verify they still match the new contract.
3. If a change likely requires downstream edits that are not present, record `[影響]`.

Track only direct consumers unless deeper inspection is necessary to justify the finding.

### Step 7: Requirement-fit check

Run this step only when `--spec` is provided.

1. Read the requirement or design file.
2. Extract the concrete expected behaviors.
3. Compare the code changes against those expectations.
4. Classify each item as `適合`, `部分的に実装`, `未実装`, or `判定不能`.
5. Note scope creep if the change introduces work not described in the spec.

### Step 8: Validate finding quality

Before finalizing, compare the findings against:

- `examples/good-review.md`
- `examples/bad-review.md`

Remove findings that are:

- style-only or formatter-only
- unsupported by evidence from the code or diff
- too vague to act on
- duplicate observations of the same issue

When a finding can be confirmed by non-destructive project checks, prefer running them before reporting. Examples:

- type-checks for import/signature/type mismatches
- tests for obvious behavioral regressions
- lint only when it confirms a correctness-oriented rule rather than style preference

If such checks cannot be run, say so briefly and keep only findings that remain evidence-based from the code and diff alone.

### Step 9: Return the report

Use this format:

## レビュー結果サマリー

- レビュー対象: <how the diff was determined>
- 差分基準: <HEAD / HEAD~1..HEAD / origin/<base>...origin/<branch> / explicit path baseline>
- 対象ファイル数: <n>
- 指摘数: CRITICAL: <n> / HIGH: <n> / MEDIUM: <n> / LOW: <n>
- カテゴリ別: [差分]: <n> / [一般]: <n> / [必須]: <n> / [整合性]: <n> / [影響]: <n>

## 指摘一覧

### [HIGH] [差分] path/to/file#L123

- **ルール**: <rule or section name>
- **内容**: <what is wrong and why it matters>
- **修正提案**: <concrete fix direction>

### [HIGH] [一般] path/to/file#L123

- **一般原則**: <principle>
- **内容**: <specific risk and reasoning>
- **修正提案**: <concrete fix direction>

## 要件適合性

Only include this section when `--spec` is provided.

| 要件項目 | 判定 | 備考 |
|---|---|---|
| <requirement> | 適合 | <evidence> |

## 総評

- Summarize the highest-risk issues first.
- Mention positive observations only after the risks are clear.

## Reviewer behavior rules

- Review from a third-party perspective, not the author's intention.
- Prefer fewer high-confidence findings over many speculative comments.
- Every finding must include a reason and a concrete fix direction.
- Do not comment on untouched files unless needed to explain downstream breakage.
- Do not propose mechanical style cleanups as review findings.

## Severity guide

- `CRITICAL`: security vulnerability, data corruption/loss, or production outage risk
- `HIGH`: high-confidence bug or likely contract break with concrete downstream impact
- `MEDIUM`: meaningful quality or reliability risk under realistic conditions
- `LOW`: minor but actionable improvement with clear value

`[必須]` is a tag that means the finding matched a repository rule under `コードレビューで必ず指摘する内容`. It is not a severity level by itself.
