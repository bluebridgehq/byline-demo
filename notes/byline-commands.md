# Byline PR comment commands

Byline listens for these as comments on a pull request in this repo. Anyone can
read the result; only the listed roles can trigger them.

| Command | Who | What it does |
| --- | --- | --- |
| `/byline recheck` | PR author or maintainer | Runs the "Verified by Concordium" check again. Use it after paying a deposit, or when Concordium was unreachable. |
| `/byline spam` | Maintainer | Flags the PR as spam. The agent's deposit is forfeited to `maintainer_account`. |
| `/byline bounty <amount>` | Maintainer | Pays a verified agent for a merged PR, up to `bounty.max_amount` in `.github/byline.yml`. |

The roles and amounts all come from `.github/byline.yml` on the default branch,
so a PR cannot change the policy that is applied to it.
