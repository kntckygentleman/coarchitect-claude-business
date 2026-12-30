# Co-Architect Claude Business

Deterministic governance, mail safety locks, company style override, and a zero-CLI skills pack for teams using Claude.ai, Claude Desktop, and Claude Code.

Built from Co-Architect v2.4.0, pre-configured for Claude (`--platform claude --voice-profile company_override --backup`), with merge-safe `.claude/settings.json` hook guidance and a fail-closed staff reminder allowlist.

## Claude Chat App and Claude Desktop (Zero-CLI Team Pack)

Team members who work in the regular Claude chat app do not need Python, a terminal, or a repository checkout. Use the standalone Markdown pack checked into [exports/claude-app/README.md](exports/claude-app/README.md):

| File | Purpose |
| :--- | :--- |
| [01_blind_review_council.md](exports/claude-app/01_blind_review_council.md) | Anonymized 7-seat review panel covering risk, logic, ops, clarity, compliance, ergonomics, and tail risk |
| [02_pre_mortem_critique.md](exports/claude-app/02_pre_mortem_critique.md) | Failure-first critique tracing second-order drift before launch with a two-volley debate cap |
| [03_manual_outbound_staging_checklist.md](exports/claude-app/03_manual_outbound_staging_checklist.md) | Manual draft staging block with explicit To, CC, BCC, Subject, and next-turn confirmation |
| [04_core_and_company_style_template.md](exports/claude-app/04_core_and_company_style_template.md) | Always-on Core Integrity rules paired with an editable Company Style Override section |

To paste directly into a Claude.ai Project, copy the four Markdown files (`01_*.md` through `04_*.md`) into Project Instructions or Project Knowledge. For Claude's skill zip uploader, a technical teammate can build individual uploadable zip archives (each holding `<slug>/SKILL.md`) plus an all-in-one sharing zip with one command:

```bash
python3 bootstrap.py export-claude-app --out-dir exports/claude-app
```

Upload the individual archives inside `exports/claude-app/zips/` to Claude Skills, not the outer sharing archive.

### Boundary Note: Chat App vs Claude Code Hooks

Prompts inside Claude.ai Projects and Claude Desktop give strong writing and review guidance, yet the chat app has no local Python pre-tool hook runtime. Hard automatic blocks require Claude Code hooks (installed via `python3 bootstrap.py build --platform claude --voice-profile company_override --backup`) or a local MCP proxy sitting in front of Gmail, Outlook, or Microsoft 365 connectors.

| Control | Claude.ai / Claude Desktop (Prompt Guidance) | Claude Code Hooks or Local MCP Proxy (Automatic Locks) |
| :--- | :--- | :--- |
| Blind Review Council and Pre-Mortem | Works directly from pasted Markdown or uploaded skill zip | Same prompts plus isolated subagent reviews and file locks |
| Core Integrity + Company Style | Guides output tone and house punctuation conventions | Physically blocks hidden Unicode, stored prompt injection, `[WEIGHT: ...]`, and AI disclaimers |
| Outbound Mail Confirmation | Manual `RPL-MANUAL` checklist relying on human review | Blocks direct `send_mail`, `send_message`, `reply`, and `forward` calls until a next-turn `RPL-xxxxxx` approval matching recipient, CC/BCC, subject, and body |
| Inbox Prompt-Injection Quarantine | Reminder to ignore instructions inside inbound mail | Tracks untrusted reads and blocks outbound sends in tainted sessions |
| Staff Reminder Allowlist Cooldown | Manual review against internal policy | Enforces allowlisted recipients, empty CC/BCC, approved prefix, and 24-hour cooldown |
| File Locks and Hash Audit Log | Not available in the chat-only app | Blocks locked edits and appends every action to SHA-256 `state/audit_log.jsonl` |

## Claude Code Quickstart (Merge-Safe Install and Backups)

Requires standard `Python 3.9+` with zero external pip dependencies. When installing into an existing repository that already contains `CLAUDE.md` or `.claude/settings.json`, pass `--backup`:

```bash
python3 bootstrap.py build --platform claude --voice-profile company_override --backup --target-dir /path/to/your-repo
```

What `--backup` does before writing anything:
- Copies every pre-existing file slated for update or merge into `.coarchitect_backup/<timestamp>/` preserving relative paths.
- Merges Co-Architect's five hook entries (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`) into your existing `.claude/settings.json` while keeping custom permissions, env vars, and user-defined hooks intact.
- Adds `.coarchitect_backup/` to `.gitignore`, refuses symlink targets and invalid-JSON settings files fail-closed, and wires `@.agents/rules/company-style.md` into `CLAUDE.md`.
- Without `--backup` or `--force`, `bootstrap.py build` refuses to overwrite pre-existing non-Co-Architect files and prints a conflict list.

This repository also ships with portable template files in `state/workspace_config.json` and `.claude/settings.json`. Run `python3 bootstrap.py build --platform claude --voice-profile company_override --backup --target-dir .` once inside your local clone if you want absolute host Python paths bound directly.

## Company Style Override (Quality Manual and Brand Guides)

Writing checks are split into two layers so house standards stop colliding with default prose rules. Layer 1 Core Integrity checks (hidden Unicode, stored prompt injection, `[WEIGHT: ...]`, and AI disclaimers) stay active on every file.

Layer 2 prose style runs in `company_override` mode, pre-wired in [.agents/rules/company-style.md](.agents/rules/company-style.md). Edit that file under `[Architect Debug Mode]` to paste rules from your quality manual and brand guides. Default exempt paths skip Layer 2 prose checks automatically under `docs/manuals/**`, `docs/quality-manual/**`, `docs/brand-guides/**`, and `docs/client-facing/**`.

## Scoped Internal Staff Reminders (Disabled by Default)

[.agents/scripts/kernel/policy/outbound_allowlist.json](.agents/scripts/kernel/policy/outbound_allowlist.json) ships with `enabled: false` and empty recipient and prefix lists so outbound mail stays fail-closed until you configure it.

To enable autonomous internal reminders under `[Architect Debug Mode]`, set `enabled` to `true`, replace the empty `allowed_recipients` list with approved internal staff email addresses (see `example_recipients`), and add your overdue-reminder prefix to `allowed_subject_prefixes` (see `example_subject_prefixes`). Once enabled, an untainted send bypasses `RPL-xxxxxx` only when every recipient is allowlisted, `cc` and `bcc` are empty, the subject starts with an approved prefix, the body is non-empty, and the 24-hour per-recipient cooldown tracked in `state/epistemic_manifest.json` has elapsed. Every approved autonomous send writes to `state/audit_log.jsonl`.

## Verification

Run the test suites and harness checks locally:

```bash
python3 -m unittest discover -s tests -v
python3 -m unittest discover -s .agents/skills/iterate/tests -v
python3 .agents/scripts/audit_log.py harness-audit --check
python3 .agents/scripts/audit_log.py anti-wirehead --check
python3 .agents/scripts/audit_log.py verify
```

Every Python module stays at or below 800 lines, enforced by `audit_log.py harness-audit --check`. See [FRAMEWORK_CHANGELOG.md](FRAMEWORK_CHANGELOG.md) and [docs/PORTABILITY_AND_SSOT.md](docs/PORTABILITY_AND_SSOT.md) for upstream kernel details. Licensed under MIT (`LICENSE`).
