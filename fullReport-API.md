Valid fullReport queries can be very difficult to write and parse without testing first on the USDA's Java-based [Evalidator](https://apps.fs.usda.gov/Evalidator/evalidator.jsp).

### GET API
key | value | description
--- | ----- | -----------
`reptype` | "Circle" or "State" | Either use data for an entire state or for a circular radius around (lat, lon)
`lat`| `float` | NAD83 latitude if reptype="Circle"
`lon`| `float` | NAD83 longitude. Note: all longitude values should be negative if reptype="Circle"
`radius`| `float` | radius [miles] if reptype="Circle"
`snum`| `int` or `str`, | Numerator: See values of `self.list_attributes()`
`sdenom`| `int` or `str` | Denominator: If not performing a ratio estimate, use 0 ("No denominator -just produce estimate.") For values see `self.list_attributes()`.
`wc`| wc | Which dataset? See values of `self.list_evalgrps()`. When more than one evaluation group is selected, evaluation group numbers are comma-separated. Use evalGrp API to find group by state.
`pselected` |  `int` or `str` | Page. See label_var variable in variable_library online table where page_list='Y'.
`rselected` |  `int` or `str` | Row. See label_var variable in variable_library online table where row_list='Y'.
`cselected` |  `int` or `str` | Column. See label_var variable in variable_library online table where col_list='Y'
`ptime` | `time_opt` | Usually "Current". `time_opts` are ["Accounting", "Previous", "Current", "Previous if available else current", "Current if available else previous"]
`rtime` | `time_opt` | Usually "Current".
`ctime` | `time_opt` | Usually "Current".
`wf` | `str` | SQL clause filter used for non-ratio estimates
`wnum` | `str` | SQL clause filter, applied only to numerator in a ratio estimate
`wnumdenom` | `str` | SQL clause filter, applied to numerator and denominator in ratio estimate
`FIAorRPA` | "FIADEF" or "RPADEF" | Which definitions of forest land to use
`outputFormat`| `"JSON"` | always "JSON"
"estOnly" | "Y" or "N" | Use "Y" to also include error estimates (may run about 8 times slower)
`schemaName` | `"FS_FIADB."` | always "FS_FIADB." with a period
`r1` | `str` | for advanced use, string of comma-separated values, see FS documentation
`c1` | `str `| for advanced use
