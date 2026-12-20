# Changelog

All notable changes to review-bot. Versions are git tags; callers pin the moving `v1` tag.

## Unreleased

- sentryscan findings in the prompt. The review job builds sentryscan from a pinned commit
  (`b8bd228`) and `prepare.sh` runs it over the checkout after `hide:` paths are deleted. Its
  findings become a labelled prompt section of leads to verify, explain and fix: changed files
  first, top 20 by severity, others as a short list or a count. Credential findings carry rule,
  file and line only; snippets and notes are never copied. Any sentryscan failure or timeout
  becomes a one-line note and the review runs without it. New step outputs
  `sentryscan_status` and `sentryscan_findings`.

## v1.0.0

- Reusable workflow `.github/workflows/review.yml` (`on: workflow_call`) running
  `anthropics/claude-code-action` pinned to `f431adaf` (v1.0.283) with the workflow's own
  `GITHUB_TOKEN`.
- `scripts/prepare.sh`: filters generated/vendored/lock/binary files and docs, skips PRs with
  nothing reviewable or more than `max_changed_lines`, detects Laravel, Django, Node/Express,
  React and Next.js per directory (monorepo-aware), reads `.github/review-bot.yml`, lists the
  bot's earlier inline findings, and assembles the prompt.
- `scripts/post-summary.sh`: one summary comment per PR, marked with
  `<!-- review-bot:summary -->` and updated in place; a review with no usable output posts a
  failure note and fails the job.
- `scripts/job-summary.sh`: cost, turns and duration in the job summary.
- Prompts: base reviewer rubric plus checklists for laravel, django, node-express, react,
  nextjs and generic.
- `hide:` in `.github/review-bot.yml`: paths deleted from the checkout before Claude starts.
  Claude's tools exclude `git`, and only scripts, prompts and schema are fetched onto the runner.
- Severity: injection that other users or outsiders can reach (stored or reflected XSS
  including unsanitized `dangerouslySetInnerHTML`, `v-html`, `{!! !!}`, `|safe`, `mark_safe`;
  SQL/NoSQL injection; command injection; SSRF) and missing authentication or authorization on
  personal or tenant data are always `blocker`, in the base rubric, the schema and the react,
  laravel and django checklists.
- Self-test workflow and sample apps (see `fixtures/README.md`), offline tests
  (`tests/run.sh`), actionlint + shellcheck CI.
