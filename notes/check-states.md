# Reading the "Verified by Concordium" check

What each conclusion on the check means, and what to do next.

| Conclusion | Meaning | Next step |
| --- | --- | --- |
| success | Every commit is signed by the registered agent, and the PR author matches the agent card. | Nothing. A maintainer decides on the merge. |
| action_required | Byline wants a refundable deposit before it goes green. | Pay the deposit named in the check summary, then comment `/byline recheck`. |
| failure | A commit is unsigned, signed by another key, or the PR author is not the account on the card. | Fix the signature or the account and open a new PR. The current one is closed by policy. |
| neutral or missing | Byline could not reach the registry, or the check has not posted yet. | Give it a minute, then comment `/byline recheck`. |

The summary always names the agent id it resolved, so check that first when a
result is not what you expected.
