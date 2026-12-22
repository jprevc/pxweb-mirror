# Triage labels

| Label             | Meaning                                              |
| ----------------- | ---------------------------------------------------- |
| `needs-triage`    | Waiting for the owner to evaluate this issue         |
| `needs-info`      | Waiting on the owner for more information            |
| `ready-for-agent` | Fully specified, ready for an agent                  |
| `ready-for-human` | Needs the owner: to implement it or to close it      |
| `wontfix`         | Will not be actioned                                 |

Only `ready-for-agent` starts a run: the factory runner picks the issue up and
works on it on the branch `factory/N`. The other four labels never start one.

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the
label from this table.
