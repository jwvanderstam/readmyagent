# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [Unreleased]

### Added

- Markdown fallback ingest (ADR-0012): Markdown run logs of mail-triage, localchat-wachter and weekbrief become runs when no JSON run file exists. Agent and time come from the file name (Europe/Amsterdam) and the Drive creation time. The full log is stored and shown on the run page, rendered sanitized. Mail-triage counts become metrics and the four wachter header lines are shown as fields. A log that cannot be fully read is stored as `partial`, never dropped. Two logs with the same name are both kept. A JSON run that names the log in `log_file` wins and keeps the log linked. Migration `0001_markdown_runs` adds `runs.source`, `runs.markdown` and `runs.parse_status`.
- Agent contract 1.2: optional `knowledge` section for briefings (trends, signals, actions, improvement proposals).
- `docs/contracts/agent-instructions.md`: the output contract as a block to paste into an agent prompt, with the schema and a valid example per agent. Tests check that the examples validate and the embedded schema is current.

### Changed

- A manual sync lists the whole Drive folder instead of the files changed since the last sync, so older files are backfilled. Cron and on-open syncs stay incremental.
- CodeQL action 4.39.4 for both `init` and `analyze`. Dependabot now updates the CodeQL steps together, groups only minor and patch updates of dev dependencies (majors come as separate pull requests), and skips major `@types/node` updates while the runtime is Node 22.

### Security

- `cross-spawn` pinned to `^7.1.0` through a pnpm override (GHSA-ghv9-86vm-4v8m, critical, reached through `@vercel/oidc`). `pnpm audit --prod` failed CI on every pull request.

### Fixed

- No runs were shown because the agents write only Markdown logs and the sync ingested only JSON files.

## [0.1.0] - 2026-11-20

First release: the phase 1 agent loop. Instances update by merging release tags (operations, section 6).

### Added

- Actions: follow-up tasks for the owner, created from an item or on their own, with an optional due date and notes. An actions list with open and closed tabs (open actions by due date), status changes (start, pause, done, drop, reopen), and the actions of an item on its page.
- Ingest errors page: the header count of files that could not be read links to a list with file name, Drive file ID and the validation message, and a button to mark an error resolved. A file that is still invalid opens a new error on the next sync.
- Weekly encrypted backup: the `backup` workflow dumps the whole database every Monday, encrypts it with age for the owner's public key, and keeps it as a workflow artifact for 56 days. It runs only in instances that set `BACKUP_AGE_RECIPIENT`. Setup and restore are in the operations guide, section 7.
- `scripts/setup-gcloud.sh` sets up Drive access in Google Cloud (APIs, service account, Workload Identity Federation pool and provider, production binding) without a key, can be run again safely, and prints the `GCP_*` values for Vercel.
- "Deploy to Vercel" button in the README.
- Next.js 16 application scaffold with TypeScript strict mode, Tailwind CSS, ESLint, Prettier and Vitest.
- CI workflow `ci`: format, lint, typecheck, tests, dependency audit and build.
- Contract tests that validate all examples in `schemas/examples` and `docs/agent-contract.md` against the JSON Schemas.
- Dependabot version updates for npm and GitHub Actions.
- CodeQL code scanning (`security-extended`) for TypeScript and the workflows, on every pull request, on `main` and weekly.
- Database schema and initial migration for agents, runs, items, feedback, actions, sync runs and ingest errors. The sync lock is enforced by a partial unique index.
- CI check that fails when the schema changes without a committed migration.
- Ingestion of run files: validation against the contract, idempotent storage per Drive file, item deduplication by fingerprint, ingest errors for invalid files, and feedback consumption from `feedback_consumed`.
- Zod versions of the contract schemas, with tests that keep them in agreement with the JSON Schemas.
- Coverage thresholds in CI for the core domain modules.
- Configuration validation with a setup page: until all required settings are valid, every page shows only the setup page and API routes answer 503. The page lists names and statuses, never values.
- Sign-in with Google, restricted to the owner's verified address. Every page and API route except sign-in, setup, health and cron requires the owner's session.
- Security headers, including a Content Security Policy with a per-request nonce.
- Agent contract 1.1: optional `agent_name` and `schedule` in run files. An unknown agent that declares a usable schedule registers itself on ingest; a known agent takes name and schedule from its newest run. At most 20 agents (ADR-0009).
- Feedback in the app: on an item (the types that fit the item; sender types only for mail), standing rules per agent on the agent page, and withdraw while the agent has not consumed it. Standing feedback (sender types, `dismiss`, `rule`) stays in `feedback.json` after consumption so agents apply it on every run, and can be withdrawn at any time (ADR-0010). `feedback.json` is published right after each change; a failed publish is retried by the next sync.
- Agents managed in the app: add and edit with slug and schedule checks (at most hourly, known timezone), deactivate instead of delete. Agent pages with 14-day health, missing and failed slots, unconsumed feedback, and a timeline of runs. Run pages with summary, verification, metrics, items, applied feedback and a link to the log in Drive.
- Reader: inbox with open, acknowledged and closed items (most severe first), item detail with state changes, source and history, sync button and sync status, sync on opening the app. Agent text is rendered with `SafeMarkdown`: no raw HTML, no images, only http(s) links.
- `scripts/set-vercel-env.ps1` sets all production variables in Vercel without showing a secret, then redeploys.
- Production builds on Vercel apply database migrations before building; previews skip them.
- Sync from Google Drive: daily cron, manual sync, and sync on opening the app when the last one is older than five minutes. Drive access through Workload Identity Federation with Vercel OIDC, or the service account key fallback.
- Feedback: create with validation per type, withdraw, and publish all open feedback as a contract-valid `feedback.json`.
- Health calculation: expected runs from each agent's schedule (timezone and DST aware), missing and failed runs, unscheduled runs, and feedback that stays unconsumed across two expected runs.
- Architecture document, ADR-0001 to ADR-0006.
- Agent contract 1.0 with JSON Schemas for run files and `feedback.json`.
- Data model, standards, contributing guide, security model, operations runbook, roadmap.
- ADR-0007: one self-hosted instance per user. ADR-0008: Drive access through Workload Identity Federation, superseding ADR-0006.
- MIT license.

### Changed

- GitHub Actions pinned to commit SHAs: `actions/checkout` v7.0.1, `actions/setup-node` v7.1.0, `pnpm/action-setup` v6.1.1.
- Operations guide rewritten for owners of their own instance: Workload Identity Federation instead of a service account key, preview isolation, updating by release tag.
- Security model extended with secret handling rules, preview isolation and supply chain threats.
- Agents are managed in the app instead of `config/agents.ts`.

[Unreleased]: https://github.com/jwvanderstam/readmyagent/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/jwvanderstam/readmyagent/releases/tag/v0.1.0
