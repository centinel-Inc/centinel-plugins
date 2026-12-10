# GitHub integration

What Centinel already does with GitHub, and what that means for local work.

## Connection

GitHub access for Centinel is a separate connection from the gh login on this machine. Being able to push does not mean Centinel links the work. Do not change connections, Installations or permissions.

## Branch name

`github.branch.suggestedName` comes from the Workspace's branch format, the Issue key and title, and the user's GitHub login when the format uses one (without a login the prefix is omitted, as on the Issue page). Non-English titles, length limits and keys inside the title or login are already handled; do not rebuild the name. A settings change applies to the next new branch; do not rename branches in progress.

## Links

The Issue key is found in the branch name, PR title, PR body and commit messages.

| Writing | Relation |
| --- | --- |
| No keyword, `Fixes`, `Closes`, `Resolves` | contributing |
| `Refs`, `References`, `Related to`, `Part of` | related, even when a closing word is also present |
| `skip` or `ignore` for a key in the PR body | no link for that key |

`SPACEKEY-NEW` in a PR body creates a new Issue; use it only when the user asked for that. Personal Space keys (`ME-12`) are not linked, since the same key exists for every user.

## Status Automation

Triggers are draft, opened, review requested, reviewed, ready, merged, commit pushed and commit landed, with rules per Space and branch. By default opening a PR starts the work and merging the last contributing PR completes it. Related PRs do not complete an Issue, and Completed or Canceled Issues stay terminal. The rules are admin-readable only, so observe the real status from the Issue and do not assume the defaults.

## Other behavior

- Reviews and checks: read them with gh. Centinel shows the PR on the Issue through the key; do not repost checks or previews.
- Inbox and backlinks: Centinel notifies and posts backlinks itself; do not write the same comment.
- Synced Issues: a sync pair is not an ordinary Issue link. Edit through Centinel and do not edit the GitHub side by hand, or you create duplicates.
- Canceling an Issue does not require closing its PR.
- Agent Sessions: record only observed repository, branch, commit, PR and verification artifacts, as centinel-core describes. A Session's status is not the Issue's status or the link.
