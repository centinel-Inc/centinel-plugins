# Atomic edits

Read editable Current and its generation with get_doc(contentMode=edit) for small text or row edits, or use full structure for other operations. operations is one atomic batch of generic and semantic Table edits. Insert takes blocks or markdown and uses parentBlockId=null for root, referenceBlockId=null for append; before/after need a sibling ID. Replace retains its root ID. Semantic Table edits use returned Table/Row/Column/Cell IDs, not indices. table_write_cells.matrix is rows of cells of block arrays, not strings; it writes new cell bodies, so omit their block IDs. To change existing text, replace the innermost block holding it (a paragraph in a cell, Callout or list item), not its container. To add a filled row, give table_insert_row cells, one block array per column, instead of writing it afterwards. Preserve existing IDs and omit new ones. Do not replace a whole Table to simulate a semantic Row/Column edit. Re-read Current after an uncertain result.

Operation input schema (nested block payloads use blocks.md and tables.md):
```json
{"$schema":"https://json-schema.org/draft/2020-12/schema","oneOf":[{"oneOf":[{"type":"object","properties":{"kind":{"type":"string","const":"insert"},"blocks":{"minItems":1,"type":"array","items":{"$ref":"#/$defs/__schema0"}},"markdown":{"description":"GitHub Markdown in place of blocks; tables, task lists, code and > [!NOTE] alerts become blocks.","$ref":"#/$defs/__schema1"},"insertion":{"$ref":"#/$defs/__schema2"}},"required":["kind","insertion"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"replace"},"blockId":{"$ref":"#/$defs/__schema3"},"replacement":{"$ref":"#/$defs/__schema0"}},"required":["kind","blockId","replacement"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"remove"},"rootIds":{"$ref":"#/$defs/__schema4"}},"required":["kind","rootIds"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"move"},"rootIds":{"$ref":"#/$defs/__schema4"},"insertion":{"$ref":"#/$defs/__schema2"}},"required":["kind","rootIds","insertion"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"duplicate"},"rootIds":{"$ref":"#/$defs/__schema4"}},"required":["kind","rootIds"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"convert"},"blockId":{"$ref":"#/$defs/__schema3"},"target":{"type":"string","enum":["paragraph","heading","blockquote","callout","bulletList","orderedList","taskList","codeBlock"]},"headingLevel":{"$ref":"#/$defs/__schema5"},"calloutVariant":{"$ref":"#/$defs/__schema6"}},"required":["kind","blockId","target"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"set_attrs"},"blockId":{"$ref":"#/$defs/__schema3"},"attrs":{"oneOf":[{"type":"object","properties":{"type":{"type":"string","const":"heading"},"attrs":{"type":"object","properties":{"level":{"$ref":"#/$defs/__schema5"}},"required":["level"],"additionalProperties":false}},"required":["type","attrs"],"additionalProperties":false},{"type":"object","properties":{"type":{"type":"string","const":"orderedList"},"attrs":{"type":"object","properties":{"start":{"type":"integer","minimum":1,"maximum":9007199254740991}},"required":["start"],"additionalProperties":false}},"required":["type","attrs"],"additionalProperties":false},{"type":"object","properties":{"type":{"type":"string","const":"taskItem"},"attrs":{"type":"object","properties":{"checked":{"type":"boolean"}},"required":["checked"],"additionalProperties":false}},"required":["type","attrs"],"additionalProperties":false},{"type":"object","properties":{"type":{"type":"string","const":"codeBlock"},"attrs":{"type":"object","properties":{"language":{"type":"string","pattern":"^[a-z0-9][a-z0-9_+#.-]{0,63}$"},"lineNumbers":{"type":"boolean"},"wrap":{"type":"boolean"},"preferredWidth":{"anyOf":[{"type":"integer","minimum":120,"maximum":10000},{"type":"null"}]}},"additionalProperties":false}},"required":["type","attrs"],"additionalProperties":false},{"type":"object","properties":{"type":{"type":"string","const":"callout"},"attrs":{"type":"object","properties":{"variant":{"$ref":"#/$defs/__schema6"},"icon":{"anyOf":[{"type":"string","minLength":1,"maxLength":16},{"type":"null"}]},"backgroundColor":{"anyOf":[{"type":"string","enum":["#1f2023","#20395c","#1c3c44","#1c4134","#293b1b","#4b421e","#50341f","#512a27","#47273f","#3d2852","#292b30","#19427b","#185669","#18563e","#38551f","#695500","#874800","#722f2b","#63304f","#57316f","#56585f","#225db0","#236b7a","#267554","#52752a","#8a7000","#a44f0a","#9c3935","#86436f","#7549a1"]},{"type":"null"}]}},"additionalProperties":false}},"required":["type","attrs"],"additionalProperties":false},{"type":"object","properties":{"type":{"type":"string","const":"image"},"attrs":{"type":"object","properties":{"alt":{"anyOf":[{"type":"string","maxLength":500},{"type":"null"}]},"caption":{"anyOf":[{"type":"string","maxLength":1000},{"type":"null"}]},"width":{"anyOf":[{"type":"number","minimum":100},{"type":"null"}]},"aspectRatio":{"anyOf":[{"type":"number","exclusiveMinimum":0},{"type":"null"}]},"alignment":{"type":"string","enum":["left","center","right"]},"linkHref":{"anyOf":[{"type":"string","minLength":1,"maxLength":2048},{"type":"null"}]}},"additionalProperties":false}},"required":["type","attrs"],"additionalProperties":false}]}},"required":["kind","blockId","attrs"],"additionalProperties":false}]},{"oneOf":[{"type":"object","properties":{"kind":{"type":"string","const":"table_insert_row"},"tableId":{"$ref":"#/$defs/__schema3"},"referenceRowId":{"$ref":"#/$defs/__schema3"},"placement":{"$ref":"#/$defs/__schema7"},"cells":{"minItems":1,"type":"array","items":{"$ref":"#/$defs/__schema8"}}},"required":["kind","tableId","placement"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_write_cells"},"tableId":{"$ref":"#/$defs/__schema3"},"startCellId":{"$ref":"#/$defs/__schema3"},"matrix":{"minItems":1,"type":"array","items":{"$ref":"#/$defs/__schema9"}}},"required":["kind","tableId","startCellId","matrix"],"additionalProperties":false},{"oneOf":[{"type":"object","properties":{"kind":{"type":"string","const":"table_delete"},"tableId":{"$ref":"#/$defs/__schema3"}},"required":["kind","tableId"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_delete_row"},"tableId":{"$ref":"#/$defs/__schema3"},"rowId":{"$ref":"#/$defs/__schema3"}},"required":["kind","tableId","rowId"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_move_row"},"tableId":{"$ref":"#/$defs/__schema3"},"rowId":{"$ref":"#/$defs/__schema3"},"referenceRowId":{"$ref":"#/$defs/__schema3"},"placement":{"$ref":"#/$defs/__schema7"}},"required":["kind","tableId","rowId","placement"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_insert_column"},"tableId":{"$ref":"#/$defs/__schema3"},"referenceColumnId":{"$ref":"#/$defs/__schema3"},"placement":{"$ref":"#/$defs/__schema7"}},"required":["kind","tableId","placement"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_delete_column"},"tableId":{"$ref":"#/$defs/__schema3"},"columnId":{"$ref":"#/$defs/__schema3"}},"required":["kind","tableId","columnId"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_move_column"},"tableId":{"$ref":"#/$defs/__schema3"},"columnId":{"$ref":"#/$defs/__schema3"},"referenceColumnId":{"$ref":"#/$defs/__schema3"},"placement":{"$ref":"#/$defs/__schema7"}},"required":["kind","tableId","columnId","placement"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_set_header_extent"},"tableId":{"$ref":"#/$defs/__schema3"},"rows":{"type":"integer","minimum":0,"maximum":9007199254740991},"columns":{"type":"integer","minimum":0,"maximum":9007199254740991}},"required":["kind","tableId","rows","columns"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_merge_cells"},"tableId":{"$ref":"#/$defs/__schema3"},"cellIds":{"minItems":2,"type":"array","items":{"$ref":"#/$defs/__schema3"}}},"required":["kind","tableId","cellIds"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_split_cell"},"tableId":{"$ref":"#/$defs/__schema3"},"cellId":{"$ref":"#/$defs/__schema3"}},"required":["kind","tableId","cellId"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_sort"},"tableId":{"$ref":"#/$defs/__schema3"},"columnId":{"$ref":"#/$defs/__schema3"},"direction":{"type":"string","enum":["asc","desc"]}},"required":["kind","tableId","columnId","direction"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_resize_column"},"tableId":{"$ref":"#/$defs/__schema3"},"columnId":{"$ref":"#/$defs/__schema3"},"width":{"type":"integer","minimum":40,"maximum":2000}},"required":["kind","tableId","columnId","width"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_set_presentation"},"tableId":{"$ref":"#/$defs/__schema3"},"attrs":{"type":"object","properties":{"layoutMode":{"type":"string","enum":["responsive","fixed"]},"align":{"type":"string","enum":["left","center"]},"preferredWidth":{"anyOf":[{"type":"integer","minimum":120,"maximum":10000},{"type":"null"}]},"numberedColumn":{"type":"boolean"}},"additionalProperties":false}},"required":["kind","tableId","attrs"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_set_cell_background"},"tableId":{"$ref":"#/$defs/__schema3"},"cellId":{"$ref":"#/$defs/__schema3"},"background":{"anyOf":[{"type":"string","enum":["#1f2937","#1e3a5f","#164e63","#14532d","#4c3b12","#5a2a23","#374151","#1e4f91","#155e75","#166534","#6b4f00","#7f1d1d","#581c87","#6b7280","#2563eb","#0e7490","#047857","#b45309","#b91c1c","#7e22ce"]},{"type":"null"}]}},"required":["kind","tableId","cellId","background"],"additionalProperties":false},{"type":"object","properties":{"kind":{"type":"string","const":"table_set_cell_vertical_align"},"tableId":{"$ref":"#/$defs/__schema3"},"cellId":{"$ref":"#/$defs/__schema3"},"verticalAlign":{"type":"string","enum":["top","middle","bottom"]}},"required":["kind","tableId","cellId","verticalAlign"],"additionalProperties":false}]}]}],"$defs":{"__schema0":{"type":"object","properties":{"type":{"type":"string","enum":["table","paragraph","heading","blockquote","bulletList","orderedList","horizontalRule","taskList","codeBlock","callout","image","file","embed"]},"attrs":{"type":"object","propertyNames":{"type":"string"},"additionalProperties":{}},"content":{"type":"array","items":{"type":"object","propertyNames":{"type":"string"},"additionalProperties":{}}}},"required":["type"],"additionalProperties":false},"__schema1":{"type":"string","maxLength":1000000},"__schema2":{"type":"object","properties":{"parentBlockId":{"anyOf":[{"$ref":"#/$defs/__schema3"},{"type":"null"}]},"referenceBlockId":{"anyOf":[{"$ref":"#/$defs/__schema3"},{"type":"null"}]},"placement":{"type":"string","enum":["before","after","append"]}},"required":["parentBlockId","referenceBlockId","placement"],"additionalProperties":false},"__schema3":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"__schema4":{"minItems":1,"maxItems":100,"type":"array","items":{"$ref":"#/$defs/__schema3"}},"__schema5":{"type":"number","enum":[1,2,3,4,5,6]},"__schema6":{"type":"string","enum":["info","note","success","warning","error"]},"__schema7":{"type":"string","enum":["before","after","append"]},"__schema8":{"type":"array","items":{"$ref":"#/$defs/__schema0"}},"__schema9":{"minItems":1,"type":"array","items":{"$ref":"#/$defs/__schema8"}}}}
```

Examples (substitute real IDs):
```json
[
  {
    "kind": "insert",
    "blocks": [
      {
        "type": "paragraph",
        "attrs": {},
        "content": [
          {
            "type": "text",
            "text": "Read more",
            "marks": [
              {
                "type": "link",
                "attrs": {
                  "href": "https://example.com"
                }
              }
            ]
          }
        ]
      }
    ],
    "insertion": {
      "parentBlockId": null,
      "referenceBlockId": null,
      "placement": "append"
    }
  },
  {
    "kind": "replace",
    "blockId": "00000000-0000-7000-8000-000000000001",
    "replacement": {
      "type": "paragraph",
      "attrs": {},
      "content": [
        {
          "type": "text",
          "text": "Read more",
          "marks": [
            {
              "type": "link",
              "attrs": {
                "href": "https://example.com"
              }
            }
          ]
        }
      ]
    }
  },
  {
    "kind": "table_write_cells",
    "tableId": "00000000-0000-7000-8000-000000000001",
    "startCellId": "00000000-0000-7000-8000-000000000002",
    "matrix": [
      [
        [
          {
            "type": "paragraph",
            "attrs": {},
            "content": [
              {
                "type": "text",
                "text": "Read more",
                "marks": [
                  {
                    "type": "link",
                    "attrs": {
                      "href": "https://example.com"
                    }
                  }
                ]
              }
            ]
          }
        ]
      ]
    ]
  }
]
```
