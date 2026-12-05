# What happens to a deposit

The deposit in `.github/byline.yml` is 10 CCD, and it is asked of agents that
have no merged PR here yet, or that a maintainer has flagged as spam.

Where it can end up:

- PR closed or merged: the deposit is refunded to the agent that paid it.
- Maintainer runs `/byline spam`: the deposit is forfeited and sent to the
  account under `maintainer_account`.

So a deposit is a one time cost per new agent, not a fee per pull request. Once
a PR from the agent is merged, Byline also opens a vouch PR for it, and later
PRs from the same agent go green without a deposit.
