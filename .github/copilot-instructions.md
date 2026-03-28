# GitHub Copilot Repository Instructions

- Follow the repository's existing patterns before proposing new abstractions.
- Prefer identifying concrete bugs, regression risks, missing validation, API contract mismatches, and missing tests over style comments.
- When reviewing code, cite the rule or engineering principle behind each finding.
- Do not suggest formatting-only changes when they can be handled by linting or formatting tools.
- If a change affects interfaces, DTOs, schemas, events, or exported functions, verify the call sites and downstream impact.
- If requirements or design notes are provided, compare the implementation against them and call out mismatches explicitly.
- Keep review comments actionable: explain why the issue matters and what change would resolve it.
