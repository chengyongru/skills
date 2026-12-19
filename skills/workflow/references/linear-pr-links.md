# Linear Issue–PR relationships

In the PR **body**, use the actual Issue URL and one relationship per Issue. A comment, bare URL or branch name does not specify the intended relationship.

| Relationship | When | Example | Type |
|---|---|---|---|
| Resolves | Merge completes the agreed scope, even if CI or review is pending now | `Resolves [TEAM-123](https://linear.app/WORKSPACE/issue/TEAM-123)` | `closes` |
| Contributes | Partial delivery, intermediate stack link or required acceptance after merge | `Contributes to [TEAM-123](https://linear.app/WORKSPACE/issue/TEAM-123)` | `contributes` |
| Related | Background only | `Related to [TEAM-123](https://linear.app/WORKSPACE/issue/TEAM-123)` | `links` |

`Fixes` and `Closes` have closing intent. `Refs` contributes. On a stack, link the final delivery PR explicitly; it does not inherit earlier links.

Read back the raw GitHub body and, when available, the Linear association and type. Distinguish a verified body from a verified association. Only closing links participate in merge transitions; the team's [GitHub integration](https://linear.app/docs/github#magic-words) determines the resulting status.
