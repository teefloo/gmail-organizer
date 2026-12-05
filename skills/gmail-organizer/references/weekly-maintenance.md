# Recurring Gmail maintenance

Use this template when a user explicitly wants recurring cleanup. Configure the schedule in the user's timezone with the available scheduler; do not claim the skill itself schedules jobs.

> Perform Gmail archive maintenance, not just advice. Verify the account and list current labels. The inbox is my task queue: do not modify any message in it. Process archived messages received since the last successful run, plus previously unprocessed messages archived late. Exclude trash, spam, drafts and protected conversations. Paginate, deduplicate, classify with current thematic labels and preserve useful sent mail. Trash clearly disposable archived mail only if I have authorized that action; keep doubtful mail. Do not permanently delete, send, change settings, alter read state, or delete label definitions. Use message-level batches, recheck scope before writes, and verify results. Report actual changes, remaining work and errors. If access is unavailable, report rather than claim completion.

## Checkpoint

Store the last successful run time and incomplete batches in a private location if the agent has durable state. Track the archive backlog by message IDs or an approved processing marker; never create a marker without user approval. Without durable state, search unclassified archive candidates across an appropriately agreed lookback and disclose coverage limits.

Each run should be idempotent: already correct labels require no write. A message remaining in the inbox is not processed, regardless of age. When a taxonomy changes, reconcile the scheduled instructions with the current names and avoid recreating retired labels.

## Report template

- Account and time range (avoid exposing full email address in shared reports)
- Unique messages inspected; protected/skipped
- Classified, restored, trashed, read-state changes (separate counts)
- Label operations and any uncertainty
- Remaining unclassified / pending review; incomplete batches and reasons
- Verification time and checkpoint status
