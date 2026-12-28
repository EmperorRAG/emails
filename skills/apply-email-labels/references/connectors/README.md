# Connector profiles

A connector profile maps the capabilities this skill needs onto the tools of one email connector. `SKILL.md` names no email product and no tool. Supporting another email service means adding one profile here and one row in the table below.

## Supported connectors

| Email service | Profile | Connector |
|---|---|---|
| Gmail and Google Workspace mail | `gmail.md` | The Gmail connector on a Claude account |

An email service without a profile is not supported. The skill stops when it meets one.

## What a profile contains

Name the file after the service, in lowercase, and give it these sections:

1. **Scope.** The email service, and the one connector the profile covers. State that no other route to the mailbox is allowed.
2. **Recognize the connector.** How to tell that the connected tools belong to this connector, with bare tool names, because prefixes differ from one Claude surface to another. Describe the three states the skill distinguishes: no connector, connector present with its label tools unavailable, and ready. Say what to tell the user in the first two.
3. **Tools the skill may call.** The complete list of the connector's tools that the skill uses. Every other tool is outside the skill.
4. **Capability mapping.** One row for each capability below, with the tool that provides it and the arguments that matter.
5. **Service rules.** Anything the skill must respect on this service: how labels are identified, the difference between labelling a message and a thread, nesting and what creating a label may create, the reserved labels that a policy may not name, the order in which to read email content, how to read labels only, how to show a sender, and how approvals work.

## Capabilities

| Capability | What the connector must do | Needed |
|---|---|---|
| `list-labels` | Return every label in the mailbox with its display name and whatever identifier the other tools take | Always |
| `read-email` | Return a message's or thread's sender, recipients, subject, date, snippet and current labels, and its body on request | Always |
| `add-labels` | Add one or more labels to a message or a thread without touching its other labels | Always |
| `find-emails` | Search or list messages or threads | Only when the request does not identify the emails |
| `create-label` | Create a label with a given display name | Only when the policy sets `create_missing_labels: true` |

A connector that cannot provide every capability marked "Always" cannot be supported.
