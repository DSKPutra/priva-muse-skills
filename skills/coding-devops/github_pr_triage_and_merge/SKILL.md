# GitHub Pull Requests and Upstream Contribution

## Triage before you touch anything

- List open pull requests with the GitHub connector first, using its read tools, and group them by repository and by kind, such as automated, dependency, or contributor work.

- Check the status of each pull request you may merge, including its checks, its conflicts, and whether its branch is up to date, and record which ones are ready and which ones need a decision.

- Treat a pull request you have not checked as unready, and say so plainly instead of guessing its status.

- Keep routine dependency pull requests separate from the ones the user asked about, and ask the user before merging a large batch.

## Confirm login before you promise a merge

- Verify the browser is signed in to GitHub before you tell the user you will merge anything, and open the GitHub home page in the browser to confirm the signed in account if you are unsure.

- If the browser is not signed in, stop there and tell the user exactly which pull requests are ready and what you will do once they sign in, then wait for them to hand the browser back.

- Never start a browser merge task, create a pull request, or promise completion while login is still unconfirmed, because the task will stall and the work will stay undone.

- Ask the user to sign in once, in one message, with the full list of pending work attached, instead of asking again after each failed attempt.

## Merge and create in the browser

- Use the GitHub connector for reads, and use the browser for merges and pull request creation when connector writes are unavailable or have failed with a permission error.

- If a connector write fails with a permission error, stop using the connector for writes in that session and switch to the browser instead of retrying the same call.

- Merge ready pull requests one at a time, in the order you listed them, and read back the merged state of each one before you move to the next.

- Create a missing pull request from its existing branch only after you confirm the branch exists and the base branch is correct, and report the new pull request number once it exists.

- If a merge is blocked by a failing check or a conflict, leave that pull request open, record the blocker, and move on to the next ready one.

## Contribute upstream without flooding it

- Name the target repository exactly and separate the user's fork from the upstream original. Work merged into a fork earns no upstream standing, so confirm where each pull request is opened before reporting progress.

- Explain the chain plainly when the user asks. A commit is one recorded change, a pull request proposes merging commits, a maintainer is a person with merge rights who approves it, and a review bot such as CodeRabbit comments but does not approve or merge.

- Treat an open pull request as a proposal, not a contribution. Contributor listings and rankings follow commits merged into the upstream default branch.

- Respect the upstream open pull request limit and maintainer capacity. When the limit is reached, prepare further real fixes as queued branches and open them as slots free, instead of flooding the repository to hit a daily count.

- Keep every pull request a real fix with its own issue, test or evidence. Refuse contribution farming briefly, state the honest count reached, and offer the real queue and a sustainable routine instead.

- Set expectations for contributor rank from merged volume over time. A top contributor place needs sustained merged work, and no daily pull request quota guarantees it.

## Report what happened

- Report each pull request by number and link with one outcome, such as merged, created, open awaiting maintainer, blocked, or left for a decision, and name the blocker for anything you did not finish.

- Say clearly what still needs the user, such as signing in, resolving a conflict, or deciding on a pull request you did not check.

- Never report a pull request as merged or created until you have read its current state and seen the result.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for listing repositories and pull requests and reading their status and checks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub](https://github.com/) for merges and pull request creation in the browser. Carry the repository, pull request number, branch name, and base branch into the browser task and verify the merged or created state there.

## Alternatives for better results

- Ask the user to confirm a merge order when several pull requests touch the same branch, so a later merge does not undo an earlier one.

- Check a fresh scheduled run before merging an older automated pull request, because a newer run may have opened a replacement.

- Leave dependency pull requests for a separate batch when the user asked only about automated or live data pull requests.
