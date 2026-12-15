# Issue queries with query_issues

`query_issues` runs a WQL query or a saved View and returns Issues, a total count or a count per Status. It only reads: it never changes a Status, stops, releases or takes over Agent work. Use `list_issues` for ready and backlog work, and `query_issues` for filtered searches, counts and inventories. Find it with `search_tools`, then run it through `call_read_tool`.

## Input

- `source`: `{kind:"wql", scope:"workspace" | {spaceKey}, wql}` or `{kind:"saved_view", view}` (View ID or link). Workspace-wide search needs `scope:"workspace"` explicitly. A saved View runs with its own scope, conditions and order; `currentUser()` means you.
- `mode`: `list` (default, up to `limit` 100 Issues and `nextCursor`) or `count` (only `totalCount`; no `cursor` or `limit`). Pass `cursor` only to the same query; otherwise start again from the first page.
- `groupBy:"status"` adds counts per Space and Status. Same-named Statuses of different Spaces stay separate. Counts always cover every matching Issue, not just the page. If more than 200 Status groups match, narrow the scope to one Space.

## WQL values

- `statusCategory` (`unstarted`, `started`, `in_review`, `completed`, `canceled`) and `priority` (`none` to `urgent`) need no IDs.
- IDs are the catalog ID, prefixed with its Space ID as `"<spaceId>/<id>"` when the entry belongs to a Space: `status`, `sprint`, `project` and Space Labels. Workspace-wide Labels, `type` and `space` use the bare ID. Get Status IDs and Space IDs from `get_context` (with the `spaceKey`); get a Label or Project ID from `get_issue` and add that Issue's Space ID when it is Space-owned. `assignee` is a user ID or `currentUser()`.
- Times are UTC ISO strings. Compute the cutoff yourself (for example 14 days ago) and write it into the query.

## Recipes

- Open Issues per Status in a Space: `mode:"count"`, `groupBy:"status"`, `wql: statusCategory != "completed" AND statusCategory != "canceled"`.
- Unstarted Issues nobody touched for a while: `statusCategory = "unstarted" AND updatedAt <= "<UTC cutoff>" ORDER BY updatedAt ASC`.
- In-progress Agent work with stale activity: `lastWorkActivityAt < "<UTC cutoff>"`. Read each Issue's `agentSessions`: a Session in `awaiting_input` is waiting for an answer, not stalled.
- Started Issues with no Agent working: `statusCategory = "started" AND lastWorkActivityAt = null`.
- Results of a saved View: `source:{kind:"saved_view", view}`.

## Stalled work

`updatedAt` is when the Issue was last edited; `lastWorkActivityAt` is the newest Agent activity of its in-progress Sessions, and `null` when no Agent is working on it. Never call an Issue stalled because `updatedAt` is old: an Agent may have worked on it recently. `lastWorkActivityAt < X` excludes Issues without an in-progress Session. Report what you found and let the user decide; do not change Statuses or Sessions as part of the inventory.
