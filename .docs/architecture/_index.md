---
type: repo-index
repo: jSEPA
repo-type: library
analyzed: 2026-07-04
process-count: 0
delegate-count: 0
controller-count: 0
---

# Architektur-Index: jSEPA

## Camunda-Prozesse (0)
- keine

## DMN-Decisions (0)
- keine

## Delegates & Listener (0)
- keine

## REST-Controller (0)
- keine

## Services (0)
- keine

---

```dataview
TABLE trigger, input-variables, external-task-topics
FROM "jSEPA"
WHERE type = "camunda-process"
```

```dataview
TABLE mutable-variables-written, external-calls
FROM "jSEPA"
WHERE type = "java-delegate"
```
