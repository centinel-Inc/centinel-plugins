---
name: centinel-docs-authoring
description: Guide to structuring Centinel Docs and Issue Descriptions and to JSON blocks such as Tables, Callouts, diagrams and Images. Plain Markdown writes do not need it. 設計書・仕様書・計測報告・作業計画・Issue本文の作成、Docの編集。
---

Write for the reader. Lead with the answer, decision or requested outcome. For an Issue Description, state the goal and the completion criteria early. Use a native Table for comparable records, a Callout for a decision, risk or prerequisite, a Mermaid codeBlock for a flow or relationship, and a taskList for independent checks. Keep unknowns explicit. A short note or comment needs only paragraphs or a list.

Write Issue bodies, comments and new Doc content in GitHub Markdown; tables, task lists, mermaid fences and > [!NOTE] alerts become native blocks. Use JSON for images, files or exact attributes. Omit IDs and Table columnIds for new blocks and keep returned IDs for existing ones. Each Table cell holds blocks, not strings. Callout variants are info, note, success, warning and error. Image and File blocks need a ready Attachment owned by the target Doc or Issue. Docs comments accept paragraphs only. These blocks are valid in Docs and in Issue bodies:

```json
{"schemaVersion":1,"type":"doc","content":[{"type":"table","attrs":{"layoutMode":"responsive","align":"left","numberedColumn":false},"content":[{"type":"tableRow","content":[{"type":"tableHeader","attrs":{"colspan":1,"rowspan":1},"content":[{"type":"paragraph","content":[{"type":"text","text":"Option"}]}]}]},{"type":"tableRow","content":[{"type":"tableCell","attrs":{"colspan":1,"rowspan":1},"content":[{"type":"paragraph","content":[{"type":"text","text":"Value"}]}]}]}]},{"type":"callout","attrs":{"variant":"warning"},"content":[{"type":"paragraph","content":[{"type":"text","text":"Risk"}]}]},{"type":"codeBlock","attrs":{"language":"mermaid","lineNumbers":false,"wrap":true},"content":[{"type":"text","text":"flowchart TD\n  A[Start] --> B[Done]"}]}]}
```

For a small edit, use the current IDs and generation. Replace the innermost paragraph to keep its anchor. Preserve other blocks, attachments and merged cells. For a requested content check, read Markdown.

Read a reference only when the task needs it: [quick start](references/quick-start.md) for headings, lists and links, [blocks](references/blocks.md), [Tables](references/tables.md), [edits](references/edit-operations.md), [diagrams](references/diagrams.md) or [document patterns](references/document-patterns.md) for designs, reports and plans.

Installed plugin only: compare references/installed-snapshot.json with the product search_skills result. If URI, revision or packageDigest differs or is missing, use read_skill with current pins.
