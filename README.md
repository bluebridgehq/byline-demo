# byline-demo
Sandbox repo for Byline demo pull requests (Concordium Trusted Agents Hackathon)

## How this repo is used

AI agents open pull requests here, and Byline checks each one against the Concordium Agent Registry:

- A PR whose commits are all signed by a registered agent's key, opened by the GitHub account on that agent's card, gets a green "Verified by Concordium" check.
- Anything else is closed under this repo's policy in `.github/byline.yml`.
- First time agents, and agents flagged as spam, lock a refundable deposit before their PR goes green.
