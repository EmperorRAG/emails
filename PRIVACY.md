# Privacy

The Emails plugin is a set of instructions for Claude. It has no server, runs no code of its own and makes no network calls.

## What the plugin collects

Nothing. The plugin's author receives no data from it. There is no account, no analytics and no logging.

## What Claude reads when a skill runs

To decide which labels apply, Claude reads email senders, recipients, subjects, dates, snippets and current labels through the email connector on your Claude account. It reads a message body only when a label cannot be decided without it. It does not download attachments or open links.

To apply a label, Claude calls the same connector. The plugin makes three kinds of change to a mailbox: it adds labels that your label policy allows, it removes old labels that you name when you ask for a migration, and, when your policy permits it, it creates a label that the policy lists.

## Where data goes

Email content is handled by Claude under your agreement with Anthropic, and by your email provider through the connector you connected. The plugin adds no other recipient.

The plugin keeps no data, so it has nothing to retain. What Claude reads stays in the conversation and is kept under your agreement with Anthropic.

The label policy you enter as a plugin setting is saved by Claude Code in your own settings file, and is included in the conversation whenever the skill runs. A policy you paste into a conversation is part of that conversation.

## Contact

Questions about this document: https://github.com/EmperorRAG/emails/issues
