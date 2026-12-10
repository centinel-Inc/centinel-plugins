---
name: centinel-core
description: How to use the Centinel tools for Issues, Docs, Plans, Attachments, Agent Sessions and Skills. Read it before multi-step Centinel work, a write that needs a revision or fence, or when a tool result is unclear.
---

Use the authorized Workspace and current canonical records. Discover IDs from get_context for Work Management, or list_docs for Docs-only discovery. For a Doc URL, get_doc accepts its content ID alone and returns the bound Workspace and Space IDs. Read only the Issue, Doc, and comments needed for the task. Reads default to Markdown. For part of a long Doc, use the sections index, then read the selected blocks with the same source and digest.

For MCP text and row edits, get_doc(contentMode=edit) gives editing IDs. Use full for rich formatting, exact structure or Table grids. Write Issue bodies, comments and new Doc content in Markdown (create_doc markdown, edit_doc insert markdown); use structured JSON only for what Markdown cannot express, with the observed revision or Current fence where the tool asks for one. Re-read after an uncertain response before writing again. Honor the available tool permissions and the user's requested scope.

For rich document authoring, use the Centinel Docs Authoring skill. To implement an Issue in a GitHub repository (branch, commit, PR, merge), use the centinel-github-workflow skill. [Tool workflows](references/workflows.md) gives the fences, pagination and follow-up reads for each tool; read the section for the tools you use.

When using an installed plugin copy, before applying this Skill to the task, read `references/installed-snapshot.json` and call `search_skills` with this Skill’s exact name in the connected Workspace (discover it via get_context or list_docs). Select the product result with the matching skillUri. Reuse the installed body and references only when revision AND packageDigest match; if either differs or the local pin cannot be read, load the current SKILL.md and needed references using `read_skill` with the returned pins. A server-loaded Skill already has the current verified pins; do not repeat discovery for it. Do not request reinstallation.
