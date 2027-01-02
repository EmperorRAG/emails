# Migration profile: Gmail

Covers Gmail and Google Workspace mail through the Gmail connector on the mailbox owner's Claude account. Read `../../apply-email-labels/references/connectors/gmail.md` first for how to recognize the connector, for the reserved labels and for the rules on nested labels. This file adds what a migration needs, and its tool list replaces the one there.

## Tools

| Use | Tool |
|---|---|
| List labels, with ids and message counts | `list_labels` |
| Find mail by old label, and split shards | `search_threads` |
| Read the rest of a long conversation | `get_thread` with `messageFormat: MINIMAL` |
| Read labels only, to verify | `get_thread` with `messageFormat: METADATA_ONLY` |
| Move one message | `update_message_labels` |
| Create a policy label that is missing, when the policy allows it | `create_label` |

Call no other tool of the connector for a migration.

`update_message_labels` adds and removes in one change, so a message is never without a label in between. It takes one message and label ids, never names. Pass only ids that `list_labels` shows with `labelType` `USER`.

If `update_message_labels` is missing, the connector's label tools are blocked or switched off. Stop and say so.

## Search by label

Write the label's full name with every space, `/` and hyphen as `-`, for example `label:old-online-shops---books` for `Old/Online Shops - Books`. A quoted name that contains spaces can return nothing. To search several labels at once, use braces: `{label:old-a label:old-b}`.

Searches return conversations, with at most five messages of each. `messageCount` shows when there are more.

Some mail stays hidden. The connector leaves out messages that it treats as suspicious or confidential, and it reports only some of them under `omittedContent`. When an old label still has a message count after the last sweep although the search finds nothing, report that number. Only the user can move those messages, in Gmail itself.

## Split shards

`list_labels` gives `messagesTotal` for each label. Aim for 40 to 75 messages in a shard.

1. Put old labels with few messages together in one shard.
2. Split a larger label by date. Probe with `search_threads`, `view: THREAD_VIEW_IDS_ONLY` and `pageSize: 50`, one call for each year, for example `label:old-shop after:2019/01/01 before:2020/01/01`. A window whose page has no `nextPageToken` is small enough to be a shard. Split a window that has one into halves and probe again. Join neighbouring windows that are nearly empty.
3. Write the final windows as Unix times in seconds, such as `after:1546300799 before:1577836800`, and give the agent the same window as dates in UTC. A plain date follows the account's time zone, and the agent compares against UTC.
4. Keep each message in one shard, because two agents that both move it can leave it with two new labels. When mail can carry two old labels, leave the larger label's query as it is, and add `-label:<larger label>` to the query of the smaller one. Give the larger label's id as `not yours` in the smaller label's shard. In the larger label's shard, list both under `old labels`, so that both come off.
5. To find out whether mail carries two old labels, search `label:<old-a> label:<old-b>` for the pairs that sound related, such as a shop and its receipts.

## Speed and quota

Two limits decide the speed, and neither depends on the model.

- **Reading.** Google allows each user 15,000 cost units a minute through this connector. A search costs 700 units, a `get_thread` 110 and a label change 5 ([Gmail quotas](https://developers.google.com/workspace/gmail/api/guides/quotas)). Searches therefore run out first. When they do, calls fail with "Quota exceeded" until the next minute.
- **Changing labels.** Gmail works through the changes of one mailbox almost one at a time. In a test on several thousand messages it accepted between one and four a second, and adding agents only made each call wait longer.

Run at most 16 agents at once in `apply` mode. More agents cost more tokens and do not finish sooner. Tell the user what to expect: about 1,000 messages in 5 to 15 minutes.
