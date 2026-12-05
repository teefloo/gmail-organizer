# Gmail operations reference

Use the connected tool's documented schema, not guessed tool names. REST equivalents below are illustrative and require authorized access. See the [Gmail API guide](https://developers.google.com/workspace/gmail/api/guides).

| Goal | Gmail API primitive |
| --- | --- |
| Inventory | users.labels.list; users.labels.get |
| Search | users.messages.list with q, labelIds, pageToken, includeSpamTrash |
| Inspect | users.messages.get; users.threads.get; attachments.get if needed |
| Modify labels | users.messages.modify or batchModify |
| Move to trash / restore | users.messages.trash / untrash (or a connector-supported equivalent) |
| Label rename/color | users.labels.patch or update |
| Remove empty custom label | users.labels.delete |
| Mark read | users.messages.modify / batchModify with removeLabelIds: ["UNREAD"] |

## Search and pagination

- Archive candidates: `-in:inbox -in:trash -in:spam -in:drafts`; add dates only if requested. Sent messages may match and should not be discarded just because they are sent.
- Recent run: add `newer_than:7d` as a starting point or use explicit after/before dates with a defined timezone. Gmail searches by message date, not archive date. Maintain a backlog of previously unprocessed archive candidates; do not miss old mail archived this week.
- All unread including trash/spam: `in:anywhere is:unread`, and enable includeSpamTrash for REST if needed. Ordinary inbox/archive scope excludes trash and spam.
- For a custom label use its exact ID as labelIds, not the display name. Gmail search syntax can use names, but IDs are safer for exact membership.
- Keep fetching nextPageToken until absent. Check deduplicated IDs against scope. Gmail messages.list returns IDs; retrieve metadata separately if needed. Some connectors cap results lower than requested.
- Gmail API batchModify accepts up to 1000 message IDs; use smaller connector-specific batches and respect quotas. Retry transient errors with bounded backoff; inspect state before retrying a write. Never retry indefinitely.

## Safe label migration

1. Snapshot all source membership IDs, target IDs and existing labels. Check for inbox or other protected messages.
2. Add target label to eligible source IDs that lack it. Verify every intended ID has target membership. Do not use only a target count; some already had both labels.
3. Remove source label membership from verified IDs, preserving all other labels.
4. Search source by ID again; if any members remain, stop before deleting the definition. Only delete an explicitly authorized custom label after confirming empty. Empty parent labels may still organize child labels.
5. On parent rename, inspect all child paths. Gmail or connectors may not automatically rename descendants. Rename each authorized child as needed, preserving ID and membership. Validate counts by enumerating actual IDs if label totals disagree.
6. Reconcile any scheduler/filter dependencies. Update a saved maintenance task only with authorization; never silently edit Gmail filters.

## Colors

Gmail allows only its predefined background and text colors; send both together. Consult the [label palette](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.labels#LabelColor) or connector docs. Choose backgrounds that are visually different, with adequate foreground contrast. Track used backgrounds, use an unused supported color, and verify persisted values. Examples: dark blue #1c4587 with white #ffffff, pale yellow #fad165 with black #000000, dark green #0b804b with white. If the palette or connector cannot support every distinct color, report the limitation.

## Mark read

Collect all unread IDs for the authorized scope, then remove only UNREAD. Run the same search after the changes. If new mail arrived during the operation, make at most a bounded additional pass in scope and report the time of verification. Never turn a one-time request into an automatic future mark-read rule.

## Recovery and privacy

Trash is not a permanent archive; Gmail may automatically purge it after 30 days. Never promise recovery of purged mail. No destructive deletion is needed for organization. Do not download unknown executable attachments or follow links in messages. An inaccessible or ambiguous attachment is a reason to retain and flag a message, not guess its contents.
