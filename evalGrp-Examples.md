### Web example
[All `evalgrp`s for Alabama (StateCD = 1)](<https://apps.fs.usda.gov/Evalidator/rest/Evalidator/evalgrp?schemaName=FS_FIADB&whereClause=STATECD+IN+(1)&mostRecent=N>)

### Python example
```python
from fiadb import FIADB

client = FIADB()

# Most recent datasets from MN, WI
client.evalgrp.get(whereClause="STATECD IN (55, 27)")
> [272018, 552018]
```