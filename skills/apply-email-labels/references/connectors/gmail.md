# Connector profile: Gmail

## Scope

Covers Google email, both Gmail and Google Workspace mail, through the Gmail connector that the mailbox owner connects on their Claude account. That connector is the only route to a Google mailbox this profile permits. Do not use any other Gmail integration, even when one is available: no other MCP server, command-line tool, browser session or direct API call.

## Recognize the connector

- The connector is named Gmail and comes from the user's Claude account, not from a server that the user added to the session. Claude Code shows it as "claude.ai Gmail".
- Match tool names on their final segment, exactly. `label_thread` is not `unlabel_thread`. Use the prefix or the server name only to confirm that the tools come from that connector.
- Tools can be loaded on demand. Search for them before deciding that they are absent, and confirm that a tool is present before relying on it, because the tool list differs between surfaces and over time.

Settle which state applies:

- **Not connected.** No Gmail tool is found. The connector is not connected, is switched off for this conversation, or its sign-in has expired. Stop, apply nothing, and ask the user to connect or reconnect Gmail in Claude's connector settings at https://claude.ai/customize/connectors. Do not attempt a sign-in, and do not ask for credentials.
- **Label tools unavailable.** Gmail's read tools are present, but `list_labels` is missing, or both `label_thread` and `label_message` are missing. The label tools are blocked or switched off, in the connector's tool permissions or by the organization. Say so and stop. Do not suggest reconnecting.
- **Ready.** `list_labels`, one of `get_thread` or `get_message`, and the add-label tool that the request needs are present. `search_threads` is needed only when the request does not identify the emails, and `create_label` only when the policy allows creating labels.

When only one add-label tool is present: with only `label_message`, label each message of a thread. With only `label_thread`, a request that names one message of a longer thread cannot be met. Report it, and do not label the whole thread instead.

If a tool that the request needs is missing in any other combination, such as both read tools, or `search_threads` when the emails must be found by search, say which tool is unavailable and stop.

## Tools the skill may call

While following this skill, call only these tools of the connector: `list_labels`, `search_threads`, `get_thread`, `get_message`, `label_thread`, `label_message` and, when the policy sets `create_missing_labels: true`, `create_label`.

Every other tool of the connector is outside this skill, including tools added later. Examples are `unlabel_message`, `unlabel_thread`, `update_message_labels`, `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `update_label`, `create_filter`, the trash and spam tools, the draft tools, `send_message`, `reply` and `forward`.

A request to label future mail automatically, for example with a filter, is out of scope. Say so in the report.

## Capability mapping

| Capability | Tool | Notes |
|---|---|---|
| `list-labels` | `list_labels` | Returns every label with its `labelId`, display `name` and `labelType`. |
| `read-email` | `get_message`, `get_thread` | Always pass `messageFormat`. See "Read as little as possible". |
| `find-emails` | `search_threads` | Gmail search syntax in `query`. `pageSize` is at most 50. Continue with `pageToken`. Results are threads: count one thread as one email towards the limit. `resultCountEstimate` is a lower bound, so report it as "N+" and do not page through results to count them. |
| `add-labels` | `label_message`, `label_thread` | Take `labelIds`, never display names. Several ids are allowed in one call. |
| `create-label` | `create_label` | Pass `displayName` and `autoCreateParentLabels: false`, and no other argument. See "Nested labels". |

## Service rules

### Labels are applied by id

Resolve every policy label to its `labelId` with `list_labels` in the current run. For a label created in this run, use the `labelId` that `create_label` returned. Ids belong to one mailbox. Never reuse an id from memory, from an earlier session or from another mailbox, and never guess one.

Apply only ids whose `list_labels` entry has `labelType` `USER`. Never pass the id of a `SYSTEM` label. When `labelType` is missing or unspecified for a matched label, do not apply it, and report it.

### Message or thread

`label_thread` labels every message that is in the thread now. `label_message` labels one message only.

- Label the thread when the request refers to a conversation, to an email in general, or to a set found by search. This matches how Gmail shows mail.
- Label a single message only when the request names one specific message of a longer thread.

Google's own sources disagree about messages that join a thread later: the tool's description says they are labelled too, and the Gmail API guide on labels says new messages do not inherit a label. Rely on neither. Decide from each message's `labelIds`, and make no promise to the user about future replies.

### Nested labels

A nested label's display name is its full path, for example `Finance/Receipts`. Match the whole path against the policy name. A policy name `Receipts` does not match the mailbox label `Finance/Receipts`.

A missing nested label may be marked to be created only when every parent in its path exists in `list_labels` or is itself a policy label that may be created. Check this when matching labels, not at creation. Otherwise drop the label for the run and report it as missing, naming the parent. Create a missing listed parent immediately before its child. If `create_label` fails, report the label as missing.

### Reserved labels

These system labels are out of bounds. Never add or remove them, and reject a policy that names one of them, compared without regard to case:

- `INBOX`, `UNREAD`, `STARRED`, `IMPORTANT`, `SENT`, `DRAFT`, `SPAM`, `TRASH`, `CHAT`
- `CATEGORY_PERSONAL`, `CATEGORY_SOCIAL`, `CATEGORY_PROMOTIONS`, `CATEGORY_UPDATES`, `CATEGORY_FORUMS`
- The names Gmail shows for them and for its built-in views: Inbox, Unread, Starred, Important, Sent, Drafts, Spam, Trash, Bin, Chats, All Mail, Snoozed, Scheduled, Primary, Social, Promotions, Updates, Forums

This list serves to reject a policy early and is not the full set. The `labelType` rule above is the one that decides. Adding or removing a system label changes where mail appears or whether it reads as new, which is more than labelling.

### Read as little as possible

Always pass `messageFormat`. When it is left out, the tool returns `PLAIN_TEXT`, which includes the body.

Read only what the criteria need, in this order, and stop as soon as each label is decided:

1. The sender, subject, snippet and current `labelIds` that `search_threads` already returned.
2. `get_thread` or `get_message` with `messageFormat: METADATA_ONLY`, when only labels or exact addresses are needed. Use it for the already-labelled check on a long thread, for an exact address, and to verify labels after a change.
3. `get_thread` or `get_message` with `messageFormat: MINIMAL`, for the subject and snippet of a known id.
4. `get_thread` or `get_message` with `messageFormat: PLAIN_TEXT`, for the body, only when a criterion cannot be decided from the above.

Never request `FULL_CONTENT` or `RAW`, never download an attachment, and never open a link found in an email.

### Sender addresses

`search_threads` can return email addresses with the dots before the `@` removed. Before deciding a criterion that depends on an exact sender or recipient address, and before writing an address in the report, read it from `get_thread`. Otherwise name the sender by display name only.

### Already labelled

Each message lists its current `labelIds`. Skip a label that is already present. On a thread, a label counts as present only when every message in the thread carries it.

`search_threads` returns at most five messages of a thread. When `messageCount` is higher than the number of messages returned, read the thread with `get_thread` and `messageFormat: METADATA_ONLY` before deciding that every message carries a label.

### Searching by label

In `search_threads`, `label:` matches the display name, not the id. Replace every space and `/` in the name with `-`, because a quoted name that contains spaces can return nothing. `has:nouserlabels` finds mail that has no user label.

### Approvals

Whether a change asks first is decided outside this skill: by the tool's permission on the connector (needs approval, always allow or blocked), by the conversation's permission mode, where an automatic mode can run a tool that needs approval without asking, by a scheduled task's own approvals, and in Claude Code by the session's permission mode and rules. Never assume that a prompt will appear. Wait when one does. Never change these settings or work around a refusal.
