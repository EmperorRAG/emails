# Changelog

## 0.2.0

- Skill and command `migrate-email-labels`: moves mail in bulk from old labels to the labels of the label policy, one label for each message.
- Agent `label-migrator`: carries out one part of a migration on the Haiku model. Several run side by side.
- Migration profile for Gmail, with the search form for labels, the way to split the work and the limits on speed.

## 0.1.0

First version.

- Skill `apply-email-labels`: applies labels to email messages and threads, limited to a label policy.
- Plugin setting `label_policy`: one line of YAML that lists the allowed labels and the criteria for each.
- Connector profile for Gmail, through the Gmail connector on a Claude account.
