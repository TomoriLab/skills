---
name: change-workflow
description: Guides edits, regression reproduction, code and document drafting, verification and reporting.
---

# Change workflow

- Before editing, inspect policy and state, then give a plan in up to three lines. Fix all in-scope occurrences. Ask before adding production dependencies.
- Reproduce each regression through an original entry point and capture the failing component’s diagnostic. Do this before production edits or replay only test changes on a copy of the original sources. For compiler or loader errors, run the real compiler or load a real binary, respectively. Rerun the same tests on the fix.

## Code and documentation

Use descriptive English identifiers. Write comments as complete sentences explaining design choices. Match existing style and terms. Keep artifacts (including logs, CLI help, PRs and issues) neutral, technical and free of first-person or persona language.

## Verification and reporting

Run focused checks while editing. Reuse passing checks still valid for the requested entry point, then verify remaining requirements. Broaden checks for policy, impact or unresolved risk. Report changed files, commands, results and material gaps.

<!-- End of change-workflow -->
