---
name: centinel-docs-authoring
description: Create and edit native rich Docs and Issue bodies. 設計書・仕様書・計測報告・作業計画の作成、追記、編集。
---

For a small edit, use the current IDs and generation. Replace the innermost paragraph to keep its anchor. Append a Table row with table_insert_row, placement "append", and cells containing one block array per column. Preserve other blocks, attachments and merged cells. A successful edit returns the saved revision, digest and affectedIds. For a requested content check, read Markdown.

Lead with the answer. Use a native Table for comparisons, a Mermaid codeBlock for flows and a Callout for a decision or risk. Keep unknowns explicit. Use the create_doc table example. Omit new IDs and columnIds. Table attrs include layoutMode, align and numberedColumn. Nest tableRow → tableHeader/tableCell with colspan and rowspan → paragraph. Use codeBlock attrs {"language":"mermaid","lineNumbers":false,"wrap":true} for diagrams. Rich JSON examples: [quick start](references/quick-start.md). Detailed contracts: [blocks](references/blocks.md), [Tables](references/tables.md), [edits](references/edit-operations.md), [diagrams](references/diagrams.md) or [document patterns](references/document-patterns.md).

Installed plugin only: compare references/installed-snapshot.json with the product search_skills result. If URI, revision or packageDigest differs or is missing, use read_skill with current pins.
