Identify which evaluation groups (datasets) are in the database.

### API
key | value | description
--- | ----- | -----------
`schemaName` | "FS_FIADB" |
`whereClause` | `str` | Usually blank but can use any fields in the `POP_EVAL_GRP` table to limit the number of rows
`mostRecent` | "Y" or "N" | If "Y", only the most recent inventories for each state will be returned