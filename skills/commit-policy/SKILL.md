---
name: commit-policy
description: Applies the shared Git workflow when drafting or revising commit messages, creating commits or amending them.
---

# Commits

Only commit or amend with user authorization. A request for a message alone does not authorize a commit.

- Inspect the staged diff. Run `git-commit-message --conventional --language en-US` with the configured provider and model, without `--commit`. Use the requested language’s IETF tag for subject and body. If generation fails, explain and ask before drafting manually. Review and correct before any authorized commit. Never use `--no-verify`.
- Use a concise Conventional Commit subject. Add a body when context, impact or validation warrants it. For fixes cover problem, cause or reproduction conditions, solution and validation. Note relevant skipped builds, tests or reproductions.
- Follow project trailer rules and [Linux kernel AI guidance](https://docs.kernel.org/process/coding-assistants.html). Require human review and validation of all AI contributions. Never sign off for anyone.
- Only with user or project authorization, include `Assisted-by: AGENT_NAME:MODEL_VERSION(reasoning=EFFORT,mode=MODE)` using exact runtime metadata. Omit unknown fields and empty parentheses. Append only relevant nonstandard tools.

<!-- End of commit-policy -->
