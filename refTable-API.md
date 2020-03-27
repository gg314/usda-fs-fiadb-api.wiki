refTable gives broad access to all of the FIADB tables.

### GET API
key | value | description
--- | ----- | -----------
`colList` | `str` | A comma-separated string list of columns to return
`tableName` | `str` | The case-insensitive name of the table to query
`whereStr` | `str` | A filtering SQL clause string

Note: `outputFormat` is always "JSON".

### Auxiliary methods
`FIADB.reftable.tables()` returns a list of all available tables, most of which are prefixed with a state abbreviation.

`FIADB.reftable.columns(tableName)` returns a list of all columns in the table `tableName`.