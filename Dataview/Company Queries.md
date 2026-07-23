# Company Queries

## Active Companies

```dataview
TABLE status, conviction, next_review
FROM "Companies"
WHERE status="active"
SORT title ASC
```

## Companies Needing Review

```dataview
TABLE next_review
FROM "Companies"
WHERE next_review <= date(today)
SORT next_review ASC
```
