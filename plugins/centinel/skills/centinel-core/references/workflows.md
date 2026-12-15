# Tool workflows

Tool definitions say only when to use each tool. This file holds the details. Read the section for the area you are working in.

## Common rules

- Tools not in tools/list run through search_tools and the entry it returns. search_tools(query) finds a tool by task, names=[...] returns exact schemas, category lists a group. Pass {name, arguments} to call_read_tool, call_write_tool or call_destructive_tool as the result's `entry` says. The tool names in this file are operation names for that call. An action marked destructiveActions (remove, trash, archive, delete) goes through call_destructive_tool; a wrong entry or invalid arguments is rejected without running, so read the error and fix the call instead of retrying blindly.
- Every Issue argument (issueId, issueIds, parentIssueId, targetIssueId, before/afterIssueId, predecessor/successorIssueId) takes the Issue key (DEV-12), its URL (including a list link with ?issue=DEV-12) or its ID, and every Space argument (spaceId, spaceIds, source/destinationSpaceId) takes the Space key (DEV) or its ID. workspaceId may be omitted: the connection is fixed to one Workspace. An Issue key or URL that names nothing you can read is reported as not found for that Issue (one item in a batch); an unknown Space key fails the call.
- Lists and search results carry each Issue's url; show it to the user instead of building one.
- Use get_context (with spaceKey) for Statuses, Issue Types and Custom Instructions, and list_docs without workspaceId for Docs-only connections.
- Writes are fenced by values from a fresh read (revision, metadataRevision, digest, generation, treeRevision or expected fields). Pass them unchanged. On a conflict, stale fence or uncertain result, read again and reconcile before another write. Never repeat a non-idempotent write blindly.
- Pass nextCursor unchanged to continue a list. Do not build cursors.
- You cannot see the user's open Centinel screen or unsaved filters. Use Space keys and saved Doc, Project or View links; find unknown Issue or Doc names with search_work.
- Archive, Trash, restore, publish, Version restore, Project delete, Skill save and Custom Instructions updates happen only on an explicit request.

## Issues

- get_issue takes issueRef as a key (DEV-12), Issue URL or Issue ID. It returns Markdown bodies and contentRevision by default; include adds activity, timeEntries or github (suggested branch name and linked PRs and commits) when needed.
- Write Descriptions and comments in Markdown. update_issue_description: append adds to the end, replace_section replaces the blocks under a heading (adding it when missing), insert_after inserts after a heading's section or a top-level blockId (from descriptionFormat=full). These need no expectedRevision and keep untouched block IDs. replace rewrites the whole body with the observed contentRevision. create_issue takes the first Description as Markdown.
- list_issues view=ready lists actionable work but starts nothing. Before you start work on your own initiative, use claim_issue (see Agent Sessions); re-read the chosen Issue with get_issue before acting.
- To narrow ready work, pass labels {all, any, none}, types {any, none} or priorities {any, none}; Labels and Types take names or IDs. Ready is ordered by priority, then Backlog Rank; order=rank keeps the Backlog order. A parent with unfinished children is left out, because its children are the work, unless unfinished work waits on it. includeParents only adds such parents to the list; they stay not_ready (children) and are not work to take.
- When an Issue is not ready, get_issue readiness lists every reason (reasons, the primary one first) and the visible blockers: unfinished predecessors (kind dependency) and unfinished children (kind child), each with key, url, title and Status, up to 20 (hasMoreBlockers when there are more; read the Issue's dependencies or children for the rest). A started Status or a working Agent alone is work in progress, not a blocker. unknown means a precondition you cannot see; nothing more about it is returned.
- list_issues view=blocked lists unstarted or started Issues held by a dependency, unfinished children, an unreadable precondition or a question awaiting an answer, with the same readiness detail. blockerGroups groups the Issues of this page by the blockers listed for them, the most shared first; it does not count other pages or blockers past hasMoreBlockers. Unblock the shared blocker first. includeParents is ready only.
- Use get_context Status IDs (including workingStatusId and reviewStatusId); never infer workflow meaning from Status labels.
- create_issue: pick the typeId that fits the work from get_context selectedSpace.issueTypes. Omitting it gives the default Type (isDefault). get_issue returns the Issue's type.
- create_issue takes requestId, a UUIDv7 you generate once per new Issue; it becomes the Issue ID. Keep it and reuse it to retry after an unknown response: the same ID returns the existing Issue (even if edited or trashed) instead of creating another, and a different creator, Space or creation source gets a precondition_failed conflict. The payload is not compared, so never reuse an ID for a different Issue. For an old unknown result you no longer hold the ID for, check list_issues and ask the user before creating again.
- create_issue relations registers links with the new Issue in the same operation: `blocked_by` and `blocks` add Dependencies, `related` adds a Related link and `discovered_from` records the Issue you found this work in (up to 20; each issueId takes a Key or URL). Use `discovered_from` for follow-up work found while working on an Issue: it shows on both Issues but never affects Ready or the Schedule. If any target is unreadable, in another Space, or a Project Dependency crosses Projects or forms a cycle, nothing is created. A retry with the same requestId returns the existing Issue and does not add or repair relations.
- update_issue takes `issues`, an array of up to 25 items (`issueId` plus the fields to change); one Issue is a one-item array. Items apply in order and independently: each item changes its own fields atomically, a failed item does not undo or stop the others, and `results` reports `updated` (with the key) or `failed` (with an error code) per item. `expected` is optional; pass the current values from get_issue for the scalar fields you change when you need to guard against concurrent edits (Labels, Custom Fields and type have no expected value). After a failed item, re-read that Issue with get_issue before retrying only that item. For Backlog order, use a before/after anchor from list_issues(view=backlog) under the same parent; for top or bottom use the first or last other sibling.
- set_issue_project needs expectedProjectId (issue.project.id, or null). Moving resets the WBS placement, clears the old Milestone and removes Dependencies outside the new Project.
- mutate_issue_relation also does add/remove_discovered_from (targetIssueId is the Issue it was found in). Duplicate targets resolve to the final canonical Issue, and marking Duplicate also moves the Issue to the Duplicate category.
- mutate_issue_dependency works within one Space, between Issues in the same Project or both without one. In a Project, adding may shift dates by the Working Calendar. Pass the observed type when removing. After a partial failure, re-read get_issue or get_project.
- mutate_issue_time_entry: Remaining is reduced automatically unless add passes remainingMinutesOverride. Time entries do not change Progress or Status.
- mutate_issue_subscription: Star subscribes, unstar keeps the subscription, unsubscribe clears Star and mute, and mute needs a subscription. Read issue.subscription first.
- bulk_edit_issues applies one change to up to 25 Issues, like the Backlog selection bar. Issues are independent: read each result, and for a failed Issue note `step` — earlier steps (Project, then parent, then fields) were already applied. Trash through it is as deliberate as mutate_issue_lifecycle.
- mutate_issue_lifecycle: Trash keeps an Issue for 30 days; restore does not bring back its former structure. Unarchive keeps Status, Project, Sprint, WBS and dates but not relations.
- Read comment threads with get_issue_comment_thread using thread IDs from get_issue and the comment revision before editing one.

## Docs

- get_doc accepts a URL or content ID and returns workspaceId and spaceId. Default source: live for a Live Doc, otherwise the readable Page draft, else published. Pass source=published for the reader-visible Page. Reuse the returned source for follow-up reads.
- Edits: get_doc(contentMode=edit) returns paragraphId, tableId and generation. Pass tableRowQuery (substring, case-insensitive, `|` for OR) to find named rows; tables otherwise show their first rows. Read a fullBlockId target with get_doc_blocks(format=full) before changing it. Use includeTableGrid only when you need grid coordinates.
- Long Docs: read sections, then get_doc_blocks(format=markdown) with the same source and expectedDigest. get_doc_blocks returns at most 16,000 bytes; select fewer blocks if needed. Next page: sectionOffset=nextOffset with expectedDigest=digest.
- set_doc_metadata: read get_doc with source draft (Page) or live (Live Doc) and pass its generation, revision, metadataRevision and digest. A Page title is saved to the draft.
- publish_doc needs the current draft revision, metadataRevision and digest. restore_doc_version checks the current revision and metadataRevision. Version history follows checkpoints and is not an edit log.
- Templates: list_doc_templates with templateId returns a revision; pass it to create_doc_from_template. The created Doc is independent of the template.
- Organizing: list_docs by Space key and parentId (null for the root), following folder IDs and nextCursor. Use canEdit for renames, and canStructure plus treeRevision (from list_docs.spaces) for move_doc, copy_doc and mutate_doc_lifecycle. rename_doc_folder needs the folder's metadataRevision. When asked to organize, rename vague titles to say their purpose and put prerequisites and first steps before reference material. Keep proposals read-only and preserve titles for order-only requests. Re-read the tree after saving and report the verified changes with links.
- search_docs matches published Page bodies and current Live Doc bodies; snippets may lag. Read bodies with get_doc.
- compare_doc_versions returns added, removed and moved blocks and attribute changes; read selected blocks for detail.
- Comments: list_doc_comments, then get_doc_comment_thread; use format=full for structured bodies.

## Attachments

- import_issue_attachment and import_doc_attachment take exactly one of sourceUrl (public HTTPS) or file (a ChatGPT conversation file), with filename and mediaType. Local paths, bare file IDs, sign-in-only URLs and redirects cannot be fetched. Never invent a URL or file ID, and never log or save signed URLs.
- A successful import means the Attachment is ready. A Doc import does not insert a block: insert it with edit_doc. An Issue import adds it to the attachment list; edit the Description only when asked.
- For a local file without a URL, reserve an upload (reserve_doc_attachment or mutate_issue_attachment) and HTTP PUT the bytes to the returned URL. Bytes never go through MCP JSON.
- After an uncertain result, inspect the target's attachments before retrying.

## Projects and Projects

- list_projects defaults to Active; pass all or archived explicitly. get_project returns the hierarchy, Milestones, dates, Progress, Points, Dependencies, Working Calendar, Statuses and Assignees. Read Descriptions and comments with get_issue.
- create_project is not idempotent: after an uncertain result check list_projects. Build its hierarchy with create_issue, set_issue_project and move_issue_wbs.
- update_project, mutate_project_milestone (update and move) and move_issue_wbs take the observed values from get_project as `expected`. Placement neighbors are Issue or Milestone IDs under the same parent, never Order Keys. A Milestone placement takes parentIssueId (omit or null for the Project root) so it can sit between an Issue's children; create takes an optional placement and otherwise goes to the end of the root. For move_issue_wbs, target is the intended gap after removing the moved Issue.
- Archiving a Project is one-way; deleting an archived Project keeps the Space's Issues. Archived Projects are read-only.

## Agent Sessions

- Taking work on your own initiative (an Issue you chose from the ready list, or the next one): call claim_issue first, with a new UUIDv7 requestId and target {issueId} or {next: {spaceId, ...the list_issues ready filters}}. It checks readiness and starts your Session in one step, so two Agents do not start the same Issue. claimed returns sessionId: report with mutate_agent_session activity and artifact on it. claim_prompt is not needed, and create_session or send_message must not follow. in_progress means another Agent holds the Issue (the result lists their Sessions, who asked and since when): pick another Issue and do not wait for it. not_ready names the reason. no_ready means next found nothing free. Retry a lost response with the same requestId and target; the same claim is returned.
- A Session that was started shows an Agent working until a Human stops it or hands the Issue over. There is no timeout, so a Session you no longer work on must be stopped: mutate_agent_session action=stop; add resetStatus=true when you give the Issue up and want it back in the default Status, which applies only if no other Agent work remains.
- force=true on claim_issue (issueId target only) takes an Issue over from the Agent on it and stops that Agent's Sessions. Use it only when the User explicitly asked you to take that Issue over. If your own Session was stopped or handed over, your reports are still recorded, the activity result says stopped with currentWork, and the Issue Status no longer follows your work: stop working on it.
- A direct request from the User that names an Issue is human-requested work and keeps using create_session and send_message below.
- Explicit Agent work is a direct request that names an Issue and asks for investigation, design, implementation, review or fixes. Ordinary Issue edits never create a Session.
- Give each create_session and send_message a new UUIDv7 requestId, and reuse it with the same payload after a lost response; a created Session's ID is its create requestId.
- create_session always targets your own Agent and registers it in the Workspace on first use. Use it for distinct work, send_message to continue an existing Session (one whose target is get_context's callerAgent), then claim_prompt before reporting activity or artifact.
- Report thought, action, elicitation, response and error as activities, and attach observed results (branch, commit, pull_request, verification) as artifacts. A response completes the Session; add outcome review_ready only when the work is ready for human review.
- Issue Status during Agent work: with a recorded Session, Centinel moves it for you. The first thought or action moves an Unstarted Issue to workingStatusId, and a response with outcome review_ready moves a non-terminal Issue to reviewStatusId. An ordinary response changes no Status.
- If recording fails, move the Status yourself with update_issue (`issues: [{ issueId, statusId, expected: { statusId } }]`), passing the Status ID from a fresh get_issue as expected.statusId. When you start, move an Unstarted Issue to workingStatusId and leave any other Started Status as it is. When the work is ready for review, move a non-terminal Issue to reviewStatusId. Never reopen a Completed or Canceled Issue.
- Review is where Agent work ends. Move the Issue to a Completed Status only when the user asks.
- If registration, authorization or recording fails, report the failure explicitly. delete_session permanently deletes the Session's conversation and history.
- get_agent_session query.kind selects sessions, session, activities, artifacts, linked_coding_sessions or messages. An empty page can still have a nextCursor. Reading history does not start work.

## Skills and instructions

- search_skills by exact name or a short task goal, then read_skill with the returned URI, revision and packageDigest unchanged. For a Skill Pack, read its indexPath first. If the source changed, search again.
- save_skill: create with name and expectedRevision=null; update with skillId after reading its current revision; rename with skillId, renameTo and expectedRevision. Publish only when asked, with publish=true and the exact draft revision. The files object patches named files; null removes a reference. Read back the new revision before reporting success.
- delete_skill needs scope administrator authority; the deletion is audited and can be restored from the Library.
- get_context with the target spaceKey or spaceId returns the Workspace and Space Custom Instructions; Workspace comes first. update_custom_instructions replaces the whole body (empty clears it); read the current body and revision with get_custom_instructions first.

## Personal views

- read_my_work: for the next page pass both nextCursor and asOf from the same response.
- get_saved_views reads saved scope, filters, sort and columns; a saved link has no unsaved browser edits. save_personal_view reuses an equivalent personal View and returns its link.
- read_personal_triage does not mark Inbox items read, and distinguishes empty, unavailable and incomplete review results.
