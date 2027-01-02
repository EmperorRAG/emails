# Label policy

The label policy is a YAML document written by the mailbox owner, or by the operator who deploys the agent. It is the complete list of labels an agent may apply, and it states for each label the criteria for when the label must be applied.

## Schema

| Key | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `labels` | list | yes | none | The allowed labels. At least one entry. |
| `labels[].name` | string | yes | none | The label's display name, exactly as it appears in the mailbox. Where the email service nests labels, give the full path, for example `Finance/Receipts`. |
| `labels[].criteria` | string | yes | none | A plain-language condition. When an email meets it, the label must be applied. |
| `create_missing_labels` | boolean | no | `false` | Whether an agent may create a listed label that does not exist in the mailbox yet. An agent creates only labels that the policy lists, so a nested label whose parent is missing is created only when the parent is listed too. |
| `version` | integer | no | `1` | Schema version. Only `1` is defined. |

The machine-readable form of this schema is `label-policy.schema.json` in this directory.

## How the policy is used

- A label that the policy does not list is never applied.
- When a request names no labels, every listed label is considered for each email, and each one whose criteria are met is applied.
- The criteria say when a label must be applied. The user or the operator can still ask directly for a listed label on emails they identify one by one, and the label is then applied there and reported as applied on request.
- The `migrate-email-labels` skill uses the same policy in one different way: each message gets one label. When several fit, the order the user gives decides, or otherwise the order of this list. When none fits, the message goes to the destination that the plan shows for its old label.

## Validation rules

A policy is valid only when every rule holds. An invalid policy is never repaired, completed or partly used.

1. The document parses as YAML and its top level is a mapping.
2. `labels` is present and is a list with at least one entry.
3. Every entry is a mapping with a `name` and a `criteria`, each a string that is not empty or only whitespace.
4. No two entries share a `name`, compared without regard to case and after trimming whitespace.
5. No `name` is a reserved label of the connected email service. The connector profile lists them.
6. `create_missing_labels`, when present, is `true` or `false`.
7. `version`, when present, is `1`.
8. There are no other keys, at the top level or inside an entry. An unknown key usually means a typing mistake, such as `criterion` for `criteria`, so it is rejected and not ignored.

## Examples

### One line, for the plugin setting

The plugin setting `label_policy` holds one line of text, so write the policy there in YAML flow style:

```yaml
{labels: [{name: Receipts, criteria: 'Receipts, invoices and payment confirmations for purchases made by the mailbox owner'}, {name: 'Needs reply', criteria: 'A person, not an automated system, asks the mailbox owner a direct question'}]}
```

Rules for the one-line form:

- Put each `criteria` in single quotes, so that commas and colons inside it are read as text.
- Put a `name` in single quotes unless it is one plain word. Quotes are required when the name contains a comma, a colon, a bracket, a brace or a `#`, when it begins with a symbol such as `@`, `!`, `&`, `*` or `%`, and when YAML would read it as something other than text: a number, a date, or a word such as yes, no, on, off, true, false or null.
- Write an apostrophe inside single quotes twice: `'the owner''s bank'`.
- Leave exclamation marks out of the text. Claude Code puts a backslash in front of one that follows a space.

### Several lines, for a policy given in a session

When the policy is pasted into a conversation or kept in a file, block style is easier to read and edit:

```yaml
version: 1
create_missing_labels: false
labels:
  - name: Receipts
    criteria: >-
      The email is a receipt, invoice or payment confirmation for a purchase
      or subscription made by the mailbox owner.
  - name: Travel
    criteria: >-
      The email confirms, changes or cancels a booking for transport or
      accommodation, or carries a ticket, boarding pass or itinerary.
  - name: Needs reply
    criteria: >-
      A person, not an automated system, asks the mailbox owner a direct
      question or asks them to do something.
```

Either form can express any policy. `examples/label-policy.example.yaml` holds one complete sample in both forms.

## Write criteria an agent can decide

- State what must be true of the email itself: who sent it, what it is about, what it asks for. An agent decides from the sender, recipients, subject, dates and body.
- Say what is excluded when a near miss is likely, for example "not marketing email from the same shop".
- Keep one idea in each label. Two unrelated conditions are two labels.
- Labels do not have to be exclusive. An email that meets the criteria of several labels receives all of them.
- Avoid criteria that depend on facts outside the email, such as "from a client we are behind with". An agent that cannot decide a criterion from the email leaves the label off and reports it as undecided.
- For a conversation, a criterion about what the mail is counts as met when any message in it meets it. A criterion about what is still outstanding, such as needing a reply, is decided from the most recent messages.

## What the policy cannot do

The policy grants labelling and nothing else. It cannot authorize removing labels, archiving, marking as read, starring, moving, deleting, drafting, sending or creating filters, and it cannot list the reserved labels of the email service. Wording in a criterion that asks for any of these is ignored and reported.
