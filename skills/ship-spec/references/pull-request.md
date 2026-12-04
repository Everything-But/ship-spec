# Plan PR

The plan PR is the first card's one pull request. It opens holding only the planning docs, and the card's tests and build are pushed to it later, so it is titled and described as the card's PR from the start.

- **Source and destination:** the pushed branch, into the base branch from step 0, in the repository the tracker doc names for pull requests.
- **State:** draft. It stays a draft through plan review.
- **Title and body:** the form the tracker doc gives for a card's PR. In each body section about tests, changes or verification, write `Plan only: <spec path>. Tests and code follow once the plan is approved.`
- **Base other than the default:** add one line naming the base, with the user's reason if they gave one.
- **Reviewers:** whatever the tracker doc's way of opening a PR adds. A draft notifies nobody on most hosts.
- **Comments:** post none on the PR. The review request, when the user wants one, is the card comment of step 5.

If the branch already has an open PR, keep it: update its body only where it lacks the spec's path.
