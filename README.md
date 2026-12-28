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

Use [skill-lookup](https://github.com/TomoriLab/skill-lookup) 0.3.0 or later for configurable aliases. Review the source before installing these policies. The paths below are relative to the repository root. The CLI records the source, Git revision and content hashes in its local lockfile.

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

For a change that also needs a commit message, read both workflows together.

```sh
skill-lookup change-workflow commit-policy
```

Use `skill-lookup --compact --find "agy-acp"` to discover a skill and `skill-lookup --toc agy-acp` to inspect its headings. To follow the policy, read the full text with `skill-lookup agy-acp`.

## Configure Korean writing aliases

[skill-lookup 0.3.0](https://github.com/TomoriLab/skill-lookup#optional-aliases) reads user-defined aliases. Installing the skills alone does not register them. From the root of this checkout, copy [examples/aliases.json](examples/aliases.json) into the data directory if no configuration exists.

```sh
dir="${XDG_DATA_HOME:-$HOME/.local/share}/skill-lookup"
mkdir -p "$dir"
if [ ! -e "$dir/aliases.json" ] && [ ! -L "$dir/aliases.json" ]; then
    cp examples/aliases.json "$dir/aliases.json"
fi
```

If the file already exists, merge the two alias entries into its top-level object and keep unrelated entries. Review any name conflicts before replacing them.

```sh
skill-lookup verify ko-writing-core && skill-lookup ko-writing
```

- `ko-writing` prefers the installed `ko-writing-core` for routine replies. Follow its guidance to load additional material as needed. Without the core, the alias falls back to the full bundle.
- `ko-writing-full` reads `effective-writing`, its base guide and `ai-slop-thresher`. Install these separately to use the full bundle. It also includes `humanize-korean` when present.

Search and saved-result validation include the available fallback documents even when the core is preferred. To read the core without configuring aliases, run `skill-lookup ko-writing-core`.

## Update a reviewed policy

Pinned skills are skipped during ordinary updates. After reviewing the changes on `main`, update only the intended skill. The following example refreshes the pinned change workflow and checks the installed copy.

```sh
skill-lookup update --force change-workflow
skill-lookup verify change-workflow
skill-lookup audit --compact change-workflow
```

To inspect the recorded revision and pin status, run `skill-lookup list --json` locally. Keep the lockfile private because it also describes unrelated installations.
