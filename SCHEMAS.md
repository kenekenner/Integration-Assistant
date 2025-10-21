# CeligoDiagram/v1 schema (informal)

```json
{
  "$schema": "https://celigo.example/schema/celigo-diagram.v1.json",
  "version": "CeligoDiagram/v1",
  "pageId": "string",
  "pageTitle": "string",
  "timestamp": "ISO-8601",
  "canvas": {
    "width":  number,
    "height": number,
    "center": { "left": number, "top": number }
  },
  "nodes": [
    {
      "id": "string",
      "label": "string",
      "left": number,
      "top": number,
      "lineStyle": "solid" | "dashed",
      "isNetSuite": boolean
    }
  ],
  "tiles": [
    { "name": "string", "src": "string", "left": number, "top": number }
  ]
}
```
