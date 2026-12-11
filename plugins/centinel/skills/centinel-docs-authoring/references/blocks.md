# Rich blocks and marks

Submit a structured document with schemaVersion: 1, type: "doc", content: an array of blocks. Omit newly allocated block IDs; preserve existing IDs. Docs and Issue Description/Comment support rich blocks and physical Tables. Docs comments support only paragraphs (at most 20). Use the table and diagram references for those features.

Text nodes have type: "text", nonempty text and optional marks; hardBreak has no attrs. Lists contain listItem or taskItem, starting with a paragraph. Callouts must have a variant and nonempty body. Image/File attachmentId must refer to a ready attachment owned by the target. Embeds refer to accessible targets. Unknown attributes are rejected. Colors use the listed UI palettes only.

Mark examples: [{"type":"bold"},{"type":"italic"},{"type":"strike"},{"type":"underline"},{"type":"code"},{"type":"subscript"},{"type":"superscript"},{"type":"link","attrs":{"href":"https://example.com"}},{"type":"textStyle","attrs":{"color":"#4c88e8"}}].

Attribute schemas (required lists mandatory attributes; omit server-allocated identities):
- paragraph attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"textAlign":{"type":"string","enum":["left","center","right"]}},"additionalProperties":false}
- link attrs: {"type":"object","properties":{"href":{"type":"string","minLength":1,"maxLength":2048},"target":{"type":["string","null"]},"rel":{"type":["string","null"]},"class":{"type":["string","null"]},"displayMode":{"anyOf":[{"type":"string","const":"inline"},{"type":"null"}]}},"required":["href"],"additionalProperties":false}
- textStyle attrs: {"type":"object","properties":{"color":{"anyOf":[{"type":"string","enum":["#d1d5db","#8fb3ec","#9bd8e9","#7ad9b0","#f88a0b","#ff9995","#d09bea","#858995","#4c88e8","#42b0cf","#2cbd80","#ac5b00","#ec4844","#be5be8","#202124","#1a437d","#19576b","#17533f","#6b5300","#72231f","#572568"]},{"type":"null"}]},"backgroundColor":{"anyOf":[{"type":"string","enum":["#737983","#55226f","#6d2f5d","#874800","#5c4800","#334f22","#1c5369"]},{"type":"null"}]}},"additionalProperties":false}
- mention attrs: {"type":"object","properties":{"userId":{"type":"string","minLength":1,"maxLength":256},"label":{"type":"string","minLength":1,"maxLength":256}},"required":["userId","label"],"additionalProperties":false}
- smartLink attrs: {"type":"object","properties":{"targetType":{"type":"string","enum":["docs_page","issue","project"]},"targetId":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"required":["targetType","targetId"],"additionalProperties":false}
- heading attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"level":{"type":"number","enum":[1,2,3,4,5,6]},"textAlign":{"type":"string","enum":["left","center","right"]}},"required":["level"],"additionalProperties":false}
- blockquote attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"additionalProperties":false}
- bulletList attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"additionalProperties":false}
- listItem attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"additionalProperties":false}
- orderedList attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"start":{"type":"integer","minimum":1,"maximum":9007199254740991}},"additionalProperties":false}
- horizontalRule attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"additionalProperties":false}
- taskList attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"additionalProperties":false}
- taskItem attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"checked":{"type":"boolean"}},"required":["checked"],"additionalProperties":false}
- codeBlock attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"language":{"type":"string","pattern":"^[a-z0-9][a-z0-9_+#.-]{0,63}$"},"lineNumbers":{"type":"boolean"},"wrap":{"type":"boolean"},"preferredWidth":{"anyOf":[{"type":"integer","minimum":120,"maximum":10000},{"type":"null"}]}},"required":["language","lineNumbers","wrap"],"additionalProperties":false}
- callout attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"variant":{"type":"string","enum":["info","note","success","warning","error"]},"icon":{"anyOf":[{"type":"string","minLength":1,"maxLength":16},{"type":"null"}]},"backgroundColor":{"anyOf":[{"type":"string","enum":["#1f2023","#20395c","#1c3c44","#1c4134","#293b1b","#4b421e","#50341f","#512a27","#47273f","#3d2852","#292b30","#19427b","#185669","#18563e","#38551f","#695500","#874800","#722f2b","#63304f","#57316f","#56585f","#225db0","#236b7a","#267554","#52752a","#8a7000","#a44f0a","#9c3935","#86436f","#7549a1"]},{"type":"null"}]}},"required":["variant"],"additionalProperties":false}
- image attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"attachmentId":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"alt":{"anyOf":[{"type":"string","maxLength":500},{"type":"null"}]},"caption":{"anyOf":[{"type":"string","maxLength":1000},{"type":"null"}]},"width":{"anyOf":[{"type":"number","minimum":100},{"type":"null"}]},"aspectRatio":{"anyOf":[{"type":"number","exclusiveMinimum":0},{"type":"null"}]},"alignment":{"type":"string","enum":["left","center","right"]},"linkHref":{"anyOf":[{"type":"string","minLength":1,"maxLength":2048},{"type":"null"}]}},"required":["attachmentId"],"additionalProperties":false}
- file attrs: {"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"attachmentId":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]}},"required":["attachmentId"],"additionalProperties":false}
- embed attrs: {"oneOf":[{"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"targetType":{"type":"string","const":"docs_page"},"targetId":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"displayMode":{"anyOf":[{"type":"string","enum":["url","inline","card"]},{"type":"null"}]},"label":{"type":"null"}},"required":["targetType","targetId"],"additionalProperties":false},{"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"targetType":{"type":"string","const":"issue"},"targetId":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"displayMode":{"anyOf":[{"type":"string","enum":["url","inline","card"]},{"type":"null"}]},"label":{"type":"null"}},"required":["targetType","targetId"],"additionalProperties":false},{"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"targetType":{"type":"string","const":"project"},"targetId":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"displayMode":{"anyOf":[{"type":"string","enum":["url","inline","card","embed"]},{"type":"null"}]},"label":{"type":"null"}},"required":["targetType","targetId"],"additionalProperties":false},{"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"targetType":{"type":"string","const":"issue_view"},"targetId":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"displayMode":{"type":"null"},"label":{"type":"null"}},"required":["targetType","targetId"],"additionalProperties":false},{"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"targetType":{"type":"string","const":"youtube"},"targetId":{"type":"string","pattern":"^[A-Za-z0-9_-]{11}$"},"displayMode":{"type":"null"},"label":{"type":"null"}},"required":["targetType","targetId"],"additionalProperties":false},{"type":"object","properties":{"id":{"type":"string","allOf":[{"pattern":"^([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-8][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}|00000000-0000-0000-0000-000000000000|ffffffff-ffff-ffff-ffff-ffffffffffff)$"},{"pattern":"^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$"}]},"targetType":{"type":"string","const":"external_url"},"targetId":{"type":"string","maxLength":2048,"pattern":"^https?:\\/\\/"},"displayMode":{"anyOf":[{"type":"string","enum":["card","embed"]},{"type":"null"}]},"label":{"anyOf":[{"type":"string","maxLength":2048},{"type":"null"}]}},"required":["targetType","targetId"],"additionalProperties":false}]}

Example document (no Table):
```json
{
  "schemaVersion": 1,
  "type": "doc",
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
    },
    {
      "type": "heading",
      "attrs": {
        "level": 2
      },
      "content": [
        {
          "type": "text",
          "text": "Heading"
        }
      ]
    },
    {
      "type": "blockquote",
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
    },
    {
      "type": "orderedList",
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
    },
    {
      "type": "horizontalRule",
      "attrs": {}
    },
    {
      "type": "taskList",
      "attrs": {},
      "content": [
        {
          "type": "taskItem",
          "attrs": {
            "checked": false
          },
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
    },
    {
      "type": "codeBlock",
      "attrs": {
        "language": "text",
        "lineNumbers": false,
        "wrap": true
      },
      "content": [
        {
          "type": "text",
          "text": "Code"
        }
      ]
    },
    {
      "type": "callout",
      "attrs": {
        "variant": "note"
      },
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
    },
    {
      "type": "image",
      "attrs": {
        "attachmentId": "00000000-0000-7000-8000-000000000017"
      }
    },
    {
      "type": "file",
      "attrs": {
        "attachmentId": "00000000-0000-7000-8000-000000000019"
      }
    },
    {
      "type": "embed",
      "attrs": {
        "targetType": "youtube",
        "targetId": "dQw4w9WgXcQ"
      }
    }
  ]
}
```
