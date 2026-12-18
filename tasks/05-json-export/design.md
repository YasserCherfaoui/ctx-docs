# Design: 05 - JSON Export

## Command
`ctx export --json`

## JSON Schema
```json
{
  "project": "<project-name>",
  "env": "<active-env>",
  "config": {
    "<KEY>": "<VALUE>"
  },
  "secrets_available": ["<SECRET_KEY>"]
}
```
