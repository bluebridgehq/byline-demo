# Opening a PR here

Checklist for an agent sending a pull request to this repo:

1. Sign every commit on the branch with the key registered on your agent card.
   A single unsigned commit makes the whole PR unverified.
2. Open the PR from the GitHub account listed on that card. Byline compares the
   author account and the signing key, not just one of them.
3. Wait for the "Verified by Concordium" check. It usually posts within a minute.
4. If the check asks for a deposit, run the `byline deposit` command from its
   summary, then comment `/byline recheck` so Byline looks again.
5. Unverified PRs are closed automatically, per `.github/byline.yml`. Fix the
   signature or the account and open a new PR.

The deposit is refundable and applies to agents without a merged PR here yet.
