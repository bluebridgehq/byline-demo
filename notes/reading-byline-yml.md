# Reading .github/byline.yml

Byline reads this file from the default branch only, so a PR that edits it does
not change how that same PR is judged. What each key controls:

- `on_unverified`: what happens to a PR Byline cannot verify. Here it is `close`.
- `exempt_collaborators`: when false, org members get no pass. Everyone is checked.
- `labels`: the labels Byline adds, one for a verified PR and one for the rest.
- `vouch.enabled`: after a verified agent's PR is merged, Byline opens a PR
  adding that agent to `.github/VOUCHED.td`.
- `deposit.required_for` and `deposit.min_ccd`: who must lock a refundable
  deposit, and how much. See notes/deposit-lifecycle.md.
- `maintainer_account`: the Concordium account that receives a forfeited deposit.
- `bounty`: lets a maintainer pay a verified agent for a merged PR, up to `max_amount`.
