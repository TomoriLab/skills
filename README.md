# TomoriLab Skills

Shared instructions for coding agents. Each skill is a standalone Markdown file. The agent's global instructions determine when to read it.

| Skill | When to read it |
| --- | --- |
| [safety](skills/safety/SKILL.md) | Before any task, including read-only work |
| [response-policy](skills/response-policy/SKILL.md) | Before research, analysis, or drafting final replies and documents |
| [ko-writing-core](skills/ko-writing-core/SKILL.md) | For Korean prose, with additional guides only when needed |
| [change-workflow](skills/change-workflow/SKILL.md) | Before editing, investigating regressions, or drafting artifacts |
| [agy-acp](skills/agy-acp/SKILL.md) | Before using Antigravity through ACP, including diagnostics |
| [commit-policy](skills/commit-policy/SKILL.md) | Before drafting a commit message, committing, or amending |

## Install and verify

Use [skill-lookup](https://github.com/TomoriLab/skill-lookup) 0.2.3 or later. Review the source before installing these policies. The paths below are relative to the repository root. The CLI records the source, Git revision and content hashes in its local lockfile.

```sh
set -e
repo=https://github.com/TomoriLab/skills.git
skill-lookup search "$repo" --compact
for name in safety response-policy ko-writing-core change-workflow agy-acp commit-policy; do
    skill-lookup install "$repo" --ref main --path "skills/$name" --pin
done
skill-lookup verify safety response-policy ko-writing-core change-workflow agy-acp commit-policy
skill-lookup audit --compact safety response-policy ko-writing-core change-workflow agy-acp commit-policy
```

## Read by name

Global instructions can call the installed skills from any working directory. Read the full safety policy first. If a required skill is missing or incomplete, pause the affected work until the verified policy is available.

```sh
skill-lookup safety
```

Read the response policy before research or analysis so its evidence requirements guide source selection. Reuse it for the final reply or document while it remains current.

```sh
skill-lookup verify response-policy && skill-lookup response-policy
```

For Korean prose, verify the installed skill by name. The progressive `ko-writing` alias requires the [updated CLI](https://github.com/TomoriLab/skill-lookup/commit/f2d67bbe61c60d9629ea8002ef21b83d87ede49e). With the published 0.2.3 CLI, read `skill-lookup ko-writing-core` directly.

```sh
skill-lookup verify ko-writing-core && skill-lookup ko-writing
```

Routine replies need only the core. Load the indicated references for citations, document drafting or style edits. The updated CLI also provides `skill-lookup ko-writing-full` for the original bundle when its dependencies are installed.

For a change that also needs a commit message, read both workflows together.

```sh
skill-lookup change-workflow commit-policy
```

Use `skill-lookup --compact --find "agy-acp"` to discover a skill and `skill-lookup --toc agy-acp` to inspect its headings. To follow the policy, read the full text with `skill-lookup agy-acp`.

## Update a reviewed policy

Pinned skills are skipped during ordinary updates. After reviewing the changes on `main`, update only the intended skill. The following example refreshes the pinned change workflow and checks the installed copy.

```sh
skill-lookup update --force change-workflow
skill-lookup verify change-workflow
skill-lookup audit --compact change-workflow
```

To inspect the recorded revision and pin status, run `skill-lookup list --json` locally. Keep the lockfile private because it also describes unrelated installations.
