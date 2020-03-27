### Web example
[All state codes within 600mi of Minneapolis, MN](https://apps.fs.usda.gov/Evalidator/rest/Evalidator/statecdLonLatRad?lon=-93&lat=45&rad=600&schemaName=FS_FIA_SPATIAL) (_Note:_ the FIADB table returns some codes as strings and others as numbers.)

### Python example
```python
from fiadb import FIADB

client = FIADB()

# State codes within 100mi of Minneapolis, MN
client.statecdlonlatrad.get(lat=45, lon=93, rad=100)
> [55, 27]
```