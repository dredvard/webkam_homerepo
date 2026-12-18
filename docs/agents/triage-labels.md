# Triage Labels

> Source of truth for the mattpocock/skills setup, moved here from ansible-deployment (`main`, commit `7f748df`) on 2026-12-18. Edit this file by hand. Do not run `/setup-matt-pocock-skills` here: it writes these paths and would overwrite them. Check `git diff` if this file changes unexpectedly.

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in this repo's issue tracker.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

Two more labels exist in ansible-deployment, outside the five roles:

| Label | Meaning |
| --- | --- |
| `spec` | Spec issue: the parent of ticket issues |
| `rejected` | Left over from the dropped label-based rejection experiment (#49); not used |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the "Label in our tracker" column to match whatever vocabulary you actually use.
