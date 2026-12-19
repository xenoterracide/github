<!--
SPDX-FileCopyrightText: 2026 Caleb Cushing

SPDX-License-Identifier: CC-BY-NC-SA-4.0
-->

# github-workflows

## Build and Test

- `npm run contribute` — bootstrap tooling (run once after clone)
- `pnpm lint` — the pre-push set: prettier, shellcheck, reuse, plus
  eslint (TypeScript) or checkstyle + spotbugs via Maven (java)
- `pnpm check` — lint
- `pnpm lint:reuse` — REUSE check alone; the first commit's pre-commit
  hook seeds `LICENSES`

## Source of Truth

- Template: `copier.yaml` in [xenoterracide/base-template](https://github.com/xenoterracide/base-template)
- Answers: `.copier-answers.yml` in this repo
- Agent project config: `.config/agent/project.yaml` — tracker facts for agent workflows.
- Design decisions: `docs/superpowers/specs/` — read
  `2026-11-05-update-contract-design.md` before resolving `.rej` conflicts.
- Updates: `uvx copier update --trust` refreshes from template
- Hooks heal the toolchain: `.envrc`, `contribute`, and the post hooks call
  `.config/git/hooks/heal.sh`. A failed heal never breaks a checkout.

## Reusable Workflows

- This repo's product: `.github/workflows/*.yml` are `workflow_call` workflows
  consumed by other repositories; changes affect every consumer.
- `regression-devtool-*.yml` are smoke tests that install the calling project
  and verify its devtools under its pinned toolchain.
- `update-java.yml` requires `GRADLE_ENCRYPTION_KEY` and `MERGE_PAT` secrets.

## Conventions

- Read `.editorconfig` before editing. Every text file ends with a newline.
