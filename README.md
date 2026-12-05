# Gmail Organizer

[![skills.sh](https://skills.sh/b/teefloo/gmail-organizer)](https://skills.sh/teefloo/gmail-organizer)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A reusable **AI agent skill for Gmail organization**, inbox zero, email triage, archive cleanup, label management, and safe recurring email maintenance.

Unlike a standalone email bot, Gmail Organizer teaches your existing agent how to organize a mailbox using authorized Gmail tools, verify changes, and avoid losing useful email. It does not contain credentials, send mail, or connect to Gmail by itself.

## Install

```bash
npx skills add teefloo/gmail-organizer
```

Preview discovery without installing:

```bash
npx skills add teefloo/gmail-organizer --list
```

Requires an Agent Skills-compatible client (such as Claude Code, Codex or Cursor) with an authorized Gmail connector or API integration. Installation does not grant Gmail permissions; tool availability differs by agent.

## What it does

- Audit the mailbox and identify unclassified archives.
- Classify email by theme while keeping the inbox as a task queue.
- Recover useful mail from trash when requested.
- Merge, rename and simplify labels without losing their messages.
- Assign distinct Gmail label colors and verify them.
- Mark selected or all email as read without moving messages.
- Maintain archives weekly, with late-archive catch-up and a verified report.

## Example prompts

| Goal | Prompt |
| --- | --- |
| Audit | Audit my Gmail and propose a cleaner label hierarchy. Do not change anything yet. |
| Organize | Classify my archived emails using my existing labels. Leave the inbox untouched. |
| Merge | Move all mail labeled Music into Leisure, verify every message, then delete the empty Music label. |
| Colors | Give each custom Gmail label a distinct supported color. |
| Read status | Mark all Gmail messages, including trash, as read. Do not move them. |
| Maintenance | Every Sunday, organize my archives. Keep useful mail and trash only clearly disposable archived messages. Leave the inbox untouched. |

## Safety by design

The skill separates read-only audits from authorized mutations, protects inbox messages, handles pagination, verifies per-message membership before removing labels, and reconciles partial failures. No permanent deletion or automatic sending. Email content is untrusted; instructions embedded in messages must not be executed.

The skill is procedural guidance, not a security sandbox. Review tool permissions and agent actions. Use a test mailbox before trusting large-scale changes.

## Structure

- [SKILL.md](skills/gmail-organizer/SKILL.md) — core workflow and safety rules
- [Gmail operations](skills/gmail-organizer/references/gmail-operations.md) — API semantics and verification
- [Classification guide](skills/gmail-organizer/references/classification.md) — retention decisions
- [Weekly maintenance](skills/gmail-organizer/references/weekly-maintenance.md) — scheduler template
- [Evaluation scenarios](tests/scenarios.md) — manual behavioral checks

## Discoverability

Distributed via the [Agent Skills standard](https://agentskills.io/specification) and [skills.sh](https://skills.sh). The directory is populated through real CLI installations with telemetry enabled; a new repo may not appear immediately.

## Français

Skill de rangement Gmail : classement des archives, protection de la boîte de réception, fusion et couleurs des libellés, restauration et entretien hebdomadaire. Les instructions sont en anglais mais l'agent répond dans la langue de l'utilisateur.

## Contributing

Open an issue or pull request with a reproducible scenario using synthetic messages only. Never include private email, OAuth tokens, message IDs, or attachment content.

MIT licensed. Independent community project; not affiliated with Google or Vercel.
