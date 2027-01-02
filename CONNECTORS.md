# Connectors

## How skills refer to tools

The skills in this plugin describe what to do, such as list the labels, read an email or add a label. They do not say which product's tools to call. Where a skill means the email service you have connected to Claude, it says "the email connector".

Each skill keeps one connector profile for every email service it supports. A profile maps the skill's steps onto that connector's tools and records the rules of that service. Supporting another email service means adding a profile, with no change to the skill's steps. The `label-migrator` agent is the exception: it lists the connector's tools by name, so another service also needs its tools added there.

This plugin bundles no MCP server. It uses the connector on your own Claude account, with the permissions you have given that connector.

## Connectors for this plugin

| Category | Supported connector | Profile | Other options |
|---|---|---|---|
| Email | Gmail, connected on your Claude account | `skills/apply-email-labels/references/connectors/gmail.md`, and for migrations `skills/migrate-email-labels/references/gmail.md` | None yet |

Connect Gmail at https://claude.ai/customize/connectors. Whether a Gmail tool runs freely, asks first or is blocked is decided by the connector's tool permissions and by the permission mode of the session, not by this plugin.

A skill stops when the connected email service has no profile. It never reaches a mailbox another way, such as through a browser, a command-line tool or a direct API call.
