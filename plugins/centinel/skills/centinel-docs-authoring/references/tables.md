# Physical Tables

Use table -> tableRow -> tableHeader/tableCell -> nonempty rich block content. colspan/rowspan describe a rectangular grid; headers must form a canonical header extent. Preserve existing Table/Row/Cell IDs and columnIds; omit new ones. Use stable IDs for semantic edits (see edit-operations.md).

- table attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"columnIds":{"minItems":1,"type":"array","items":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"layoutMode":{"type":"string","enum":["responsive","fixed"]},"align":{"type":"string","enum":["left","center"]},"preferredWidth":{"anyOf":[{"type":"integer","minimum":120,"maximum":10000},{"type":"null"}]},"numberedColumn":{"type":"boolean"}},"required":["layoutMode","align","numberedColumn"],"additionalProperties":false}
- tableRow attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"additionalProperties":false}
- tableCell attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"colspan":{"type":"integer","minimum":1,"maximum":100},"rowspan":{"type":"integer","minimum":1,"maximum":100},"colwidth":{"anyOf":[{"type":"array","items":{"anyOf":[{"type":"number","const":0},{"type":"integer","minimum":40,"maximum":2000}]}},{"type":"null"}]},"background":{"anyOf":[{"type":"string","enum":["#1f2937","#1e3a5f","#164e63","#14532d","#4c3b12","#5a2a23","#374151","#1e4f91","#155e75","#166534","#6b4f00","#7f1d1d","#581c87","#6b7280","#2563eb","#0e7490","#047857","#b45309","#b91c1c","#7e22ce"]},{"type":"null"}]},"verticalAlign":{"anyOf":[{"type":"string","enum":["top","middle","bottom"]},{"type":"null"}]}},"required":["colspan","rowspan"],"additionalProperties":false}
- tableHeader attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"colspan":{"type":"integer","minimum":1,"maximum":100},"rowspan":{"type":"integer","minimum":1,"maximum":100},"colwidth":{"anyOf":[{"type":"array","items":{"anyOf":[{"type":"number","const":0},{"type":"integer","minimum":40,"maximum":2000}]}},{"type":"null"}]},"background":{"anyOf":[{"type":"string","enum":["#1f2937","#1e3a5f","#164e63","#14532d","#4c3b12","#5a2a23","#374151","#1e4f91","#155e75","#166534","#6b4f00","#7f1d1d","#581c87","#6b7280","#2563eb","#0e7490","#047857","#b45309","#b91c1c","#7e22ce"]},{"type":"null"}]},"verticalAlign":{"anyOf":[{"type":"string","enum":["top","middle","bottom"]},{"type":"null"}]}},"required":["colspan","rowspan"],"additionalProperties":false}

Example Table block:
```json
{
  "type": "table",
  "attrs": {
    "layoutMode": "responsive",
    "align": "left",
    "numberedColumn": false
  },
  "content": [
    {
      "type": "tableRow",
      "attrs": {},
      "content": [
        {
          "type": "tableHeader",
          "attrs": {
            "colspan": 1,
            "rowspan": 1
          },
          "content": [
            {
              "type": "paragraph",
              "attrs": {},
              "content": [
                {
                  "type": "text",
                  "text": "Header"
                }
              ]
            }
          ]
        }
      ]
    },
    {
      "type": "tableRow",
      "attrs": {},
      "content": [
        {
          "type": "tableCell",
          "attrs": {
            "colspan": 1,
            "rowspan": 1
          },
          "content": [
            {
              "type": "paragraph",
              "attrs": {},
              "content": [
                {
                  "type": "text",
                  "text": "Rich cell"
                }
              ]
            },
            {
              "type": "bulletList",
              "attrs": {},
              "content": [
                {
                  "type": "listItem",
                  "attrs": {},
                  "content": [
                    {
                      "type": "paragraph",
                      "attrs": {},
                      "content": [
                        {
                          "type": "text",
                          "text": "Text"
                        }
                      ]
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```
