# Schémas de Sortie Structurée (Structured Outputs)

Ce document définit les schémas JSON stricts attendus pour les actions clés du système.

## 1. Qualification de lead (`qualify_lead`)
```json
{
  "$schema": "[http://json-schema.org/draft-07/schema#](http://json-schema.org/draft-07/schema#)",
  "type": "object",
  "properties": {
    "score": { "type": "integer", "minimum": 0, "maximum": 100 },
    "segment": { "type": "string" },
    "angle": { "type": "string" },
    "message": { "type": "string" },
    "approval_required": { "type": "boolean" },
    "source": { "type": "string" }
  },
  "required": ["score", "segment", "angle", "message", "approval_required", "source"]
}