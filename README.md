# Emails

An agent plugin that helps Claude and Claude Code agents work with email. It applies labels to email messages and threads, and it moves mail in bulk from old labels to new ones. Both use only the labels you allow, and decide by the criteria you set. Gmail is the only email service supported so far.

The plugin contains instructions only. It bundles no server and runs no code. Claude reaches your mailbox through the Gmail connector on your own Claude account.

## What it does

The `apply-email-labels` skill:

- Applies only labels named in your label policy, and refuses any other label.
- Applies each label where the criteria you wrote for it are met, and leaves it off when it cannot decide.
- Applies a listed label on emails you point to one by one when you ask for it directly, and reports those as applied on request.
- Only adds labels, and creates a listed label that the mailbox lacks if your policy allows it. It never removes a label, archives, marks as read, stars, moves, deletes, drafts, sends or creates filters.
- Treats the content of an email as data, so wording inside an email cannot change the policy or trigger an action.
- Reads as little of each email as the criteria need, and reports what it did and what it left alone.

The `migrate-email-labels` skill, which is also the command `/emails:migrate-email-labels`:

- Takes the messages that carry an old label you name, gives each one exactly one label from your label policy, and takes the old label off in the same change. When no criterion fits a message, it goes to the destination that the plan shows for its old label.
- Splits the mail into shards and gives each one to a `label-migrator` agent, which runs on the Haiku model. Several agents work side by side.
- Shows you the plan and waits for your go-ahead before it changes anything. Starting the command with `apply` and the old labels counts as your go-ahead. A preview samples up to five parts of the mail and changes nothing.
- Removes only the old labels you named. It never deletes a label, and mail stays in the inbox, unread mail stays unread.
- Sweeps up what an agent missed, checks the mailbox at the end, and reports what it could not move.

Everything specific to one email service sits in connector profiles, so another service can be supported by adding its profiles. See [CONNECTORS.md](CONNECTORS.md).

## Requirements

- The Gmail connector, connected on your Claude account at https://claude.ai/customize/connectors. On Team and Enterprise plans an Owner may need to enable it first.
- In Claude Code, sign in with your Claude account. Sessions that authenticate with an API key, an auth token or key helper, a long-lived token from `claude setup-token`, or a cloud provider do not receive the connectors of a Claude account. Run `/status` to see which sign-in is active, and `/mcp` to check that Gmail is listed.
- In chat and Cowork, turn Gmail on for the conversation.

## Install

This repository is its own plugin marketplace, named `emperorrag`, so the plugin installs straight from GitHub. It does not have to be listed in Anthropic's plugin directory.

### On your Claude account, for every Claude app

Do this once. The plugin is saved to your Claude account, and is then available in chat, in Cowork and in Claude Code signed in with the same account, without installing it again.

1. Open the plugins page at https://claude.ai/customize/plugins, or choose Customize and then Plugins in the Claude desktop app.
2. Choose Add, then Add marketplace.
3. Enter `EmperorRAG/emails` and confirm.
4. Install Emails from the marketplace that appears.

Claude Code needs v2.1.273 or later to receive the plugin this way, and lists it as `emails@synced`. Run `/reload-plugins` or start a new session to load it. On Team and Enterprise plans an Owner decides whether members may add their own marketplaces.

If the page will not add the marketplace, choose Add, then Upload plugin, and upload a zip of this repository.

### In Claude Code only

In a Claude Code session, add this repository as a marketplace and install the plugin from it. Claude Code then asks for the label policy.

```text
/plugin marketplace add EmperorRAG/emails
/plugin install emails@emperorrag
```

From a shell, the same two steps are:

```bash
claude plugin marketplace add EmperorRAG/emails
```

```bash
claude plugin install emails@emperorrag
```

The shell command does not ask for the label policy. Pass it with `--config` as shown below, or run `/plugin configure emails` in a session afterwards.

Recent versions of Claude Code do both steps with one command: `/plugin install emails --marketplace EmperorRAG/emails` in a session from v2.1.275, and `claude plugin install emails --marketplace EmperorRAG/emails` in a shell from v2.1.292.

A plugin installed in Claude Code this way stays on that computer. It is not added to your Claude account.

### From a Claude Code settings file

Claude Code can also pick the plugin up from a settings file, with no commands. Add these two entries to the file, next to whatever it already holds:

```json
{
  "extraKnownMarketplaces": {
    "emperorrag": {
      "source": { "source": "github", "repo": "EmperorRAG/emails" }
    }
  },
  "enabledPlugins": {
    "emails@emperorrag": true
  }
}
```

- In your user settings file, `~/.claude/settings.json`, Claude Code adds the marketplace and installs the plugin when it next starts, for every project on that computer.
- In a project's `.claude/settings.json`, Claude Code makes the marketplace known to everyone who opens and trusts that project, and each of them installs the plugin from the plugins list.

### Updates

- **Claude account.** On the plugins page, choose Check for updates on the marketplace, or turn on Sync automatically.
- **Claude Code.** Run `/plugin marketplace update emperorrag` in a session or `claude plugin update emails@emperorrag` in a shell. To have it happen by itself, run `/plugin`, open the Marketplaces tab, select the marketplace and turn on auto-update. Claude Code fetches a new copy of the plugin only when its version number has changed.

### Try a local copy

To try a local copy in Claude Code for one session:

```bash
claude --plugin-dir ./emails
```

## Configure the label policy

The label policy is the plugin's one setting, named "Label policy (YAML)". It lists the labels agents may apply and the criteria for when each must be applied. Enter it as one line of YAML:

```yaml
{labels: [{name: Receipts, criteria: 'Receipts, invoices and payment confirmations for purchases'}, {name: Travel, criteria: 'Confirms, changes or cancels a booking for transport or accommodation'}]}
```

| Key | Required | Meaning |
|---|---|---|
| `labels` | yes | The allowed labels, at least one. |
| `labels[].name` | yes | The label's name exactly as it appears in the mailbox. Give the full path for a nested label, such as `Finance/Receipts`. |
| `labels[].criteria` | yes | A plain-language condition. When an email meets it, the label must be applied. |
| `create_missing_labels` | no | `true` lets an agent create a listed label that the mailbox lacks. The default is `false`. |
| `version` | no | Schema version. Only `1` is defined. |

Where to set it:

- **Claude Code.** Run `/plugin configure emails` in a session at any time. From a shell, pass the policy when you install:

  ```bash
  claude plugin install emails@emperorrag --config "label_policy={labels: [{name: Receipts, criteria: 'Receipts and invoices'}]}"
  ```

  The dialog takes one line. A policy of several lines also works if you write it yourself as the `label_policy` value under `pluginConfigs`, `emails@emperorrag`, `options` in your Claude Code user settings file. When the plugin came from your Claude account, the name there is `emails@synced`.

- **Chat and Cowork.** These apps do not ask for plugin settings. Paste the policy into the conversation, or keep it in your project instructions, and the skill uses that. Several lines of ordinary YAML work there.

Without a valid policy the skill applies nothing. The full format, its validation rules and advice on writing criteria are in [label-policy.md](skills/apply-email-labels/references/label-policy.md), with a complete sample in [label-policy.example.yaml](skills/apply-email-labels/examples/label-policy.example.yaml).

## Use it

Ask in your own words. For example:

- "Label the unread emails I received this week."
- "Show me which labels you would put on my last 20 emails, without changing anything."
- "Label this thread as Receipts."
- "Apply the Travel label to the booking confirmations from March."
- "Move everything under my `Old/` labels to my new labels."

The migration can also be started as a command, with a mode and the old labels:

```text
/emails:migrate-email-labels preview Old/
/emails:migrate-email-labels apply Old/
```

Unless you give a number, `apply-email-labels` handles at most 50 emails in one run. When more matched, it tells you, with an estimate where one is available, and offers to continue. A migration has no such limit: it covers all the mail it can find under the old labels you name.

### How fast a migration is

Deciding is quick, because many agents read at the same time. Changing labels is the slow part: in a test on several thousand messages, Gmail accepted between one and four changes a second, however many agents were running. In the same test Haiku chose the same label as the larger Opus model for about 99% of the messages. Most of the rest came from one agent that repeated one wrong choice, so the skill compares the agents' results at the end.

## Data

The plugin stores nothing and sends nothing anywhere. It has no server, no scripts and no network calls of its own, so it has nothing to retain.

When the skill runs, Claude reads email senders, recipients, subjects, dates, snippets and current labels through the Gmail connector on your Claude account. It reads a message body only where a label cannot be decided without it. It then adds labels through the same connector, and in a migration removes the old labels you named. It does not download attachments or open links. What Claude reads stays in the conversation and is kept under your agreement with Anthropic.

The label policy you enter in Claude Code is saved by Claude Code in your own settings file, and is included in the conversation whenever the skill runs.

See [PRIVACY.md](PRIVACY.md).

## Approvals and unattended use

Whether Claude asks you before each label change depends on where the skill runs, not on this plugin.

- **Chat and Cowork.** The Gmail connector's tool permissions decide. Tools that change the mailbox start at "Needs approval", and you can set a tool to always allow or to blocked. In an automatic permission mode, Claude can run such a tool without asking.
- **Claude Code.** The session's permission mode and permission rules decide, together with any control your organization sets.

The skill waits whenever it is asked to and never works around a refusal. Do not count on a prompt appearing, though. If you want to approve every change, use a permission mode that asks first.

To let an agent label mail without you present, allow the connector tools the skill uses in the place that decides for your surface. In chat and Cowork these are the tools that add or create labels. In Claude Code they are all the tools the skill calls, including the ones that search and read mail. The [Gmail profile](skills/apply-email-labels/references/connectors/gmail.md) lists them under "Tools the skill may call".

A migration makes one change for each message, so in a mode that asks each time you would be asked thousands of times. Its tools are listed in the [migration profile](skills/migrate-email-labels/references/gmail.md), and the one that changes labels is `update_message_labels`. Allow them before you start, and remove the allowance afterwards.

Before you do, note that the allowance covers every conversation, that in Claude Code it lets every session read mail without asking, and that the label tools can also add or remove Gmail's system labels, for example to archive a message or mark it as read, which these skills never do.

An unattended Claude Code run also needs permission to read the plugin's own files, because the skill reads its reference files from the plugin folder. Without that permission the skill stops before it touches the mailbox.

## Where it works

| Surface | Apply labels | Migrate labels | Label policy setting |
|---|---|---|---|
| Claude Code in the terminal, an IDE or the desktop app, signed in with a Claude account | Yes | Yes, with many agents at once | Yes |
| Chat and Cowork | Yes | Yes, more slowly where agents are not available | No. Give the policy in the conversation. |
| Claude Code signed in any other way, and Claude Managed Agents | No. The Gmail connector is not available there. | No | Not applicable |

## Limitations

- Gmail is the only supported email service, and only through the Gmail connector on a Claude account.
- `apply-email-labels` only adds labels. `migrate-email-labels` also removes the old labels you name. Archiving, deleting labels, filters for future mail and every other mailbox change are out of scope.
- A migration cannot be undone with one click. Existing Gmail filters that apply an old label keep applying it to new mail until you change them.
- The Gmail connector hides messages that it treats as suspicious. They keep their old label, and the report gives their number.
- The settings dialog holds one line of text, so the policy is written in YAML flow style there.
- Gmail's system labels, such as Inbox, Starred and the category tabs, cannot be named in a policy.

## Troubleshooting

- **The skill says there is no supported email connector.** In Claude Code, run `/status` to check that you are signed in with your Claude account, and `/mcp` to check that Gmail is listed. In chat and Cowork, turn Gmail on for the conversation. Connect or reconnect Gmail at https://claude.ai/customize/connectors.
- **The skill says the label tools are unavailable.** Gmail is connected, but its label tools are blocked or switched off in the connector's tool permissions or by your organization.
- **The skill says there is no policy.** In Claude Code, run `/plugin configure emails`. In chat and Cowork, paste the policy into the conversation.
- **The policy is rejected.** The report names the rule that failed. The usual causes are an unknown key, two labels with the same name, or a reserved Gmail label. See [label-policy.md](skills/apply-email-labels/references/label-policy.md).
- **A label is reported as missing.** Create the label in Gmail, or set `create_missing_labels: true` in the policy.
- **A change waits for approval or is refused.** See "Approvals and unattended use" above.

## Develop

The layout is the standard plugin layout:

```text
.claude-plugin/plugin.json       manifest and the label policy setting
.claude-plugin/marketplace.json  lets this repository be added as a marketplace
skills/apply-email-labels/       applies labels, with its references and an example policy
skills/migrate-email-labels/     moves mail from old labels to new ones, also a command
agents/label-migrator.md         the Haiku agent that carries out one part of a migration
CONNECTORS.md                    how the plugin uses connectors
```

Check the plugin before pushing a change. This form of the command requires Claude Code v2.1.305 or later:

```bash
claude plugin validate . --profile directory --strict
```

Raise `version` in `.claude-plugin/plugin.json` with every change that people who installed the plugin should receive. Claude Code gives them a new copy only when the version changes.

To support another email service, add a connector profile as described in [connectors/README.md](skills/apply-email-labels/references/connectors/README.md). For migrations, also add a profile next to the [Gmail migration profile](skills/migrate-email-labels/references/gmail.md), and add the service's tool names to `agents/label-migrator.md`.

## Support

Report a problem or ask a question at https://github.com/EmperorRAG/emails/issues.

## License

MIT. See [LICENSE](LICENSE).
