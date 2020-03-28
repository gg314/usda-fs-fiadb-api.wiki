### Web examples
[Get all species in Wisconsin grouped by county](<https://apps.fs.usda.gov/Evalidator/rest/Evalidator/fullreport?reptype=State&lat=0&lon=0&radius=0&snum=Number%20of%20live%20trees%20(at%20least%201%20inch%20d.b.h./d.r.c.),%20in%20trees,%20on%20forest%20land&sdenom=No%20denominator%20-%20just%20produce%20estimates&wc=552018&pselected=Species%20group&rselected=County%20code%20and%20name&cselected=All%20live%20stocking&ptime=Current&rtime=Current&ctime=Current&wf=&wnum=&wnumdenom=&FIAorRPA=FIADEF&outputFormat=HTML&estOnly=Y&schemaName=FS_FIADB.>)

[Get acreage of each Wisconsin county](https://apps.fs.usda.gov/Evalidator/rest/Evalidator/fullreport?reptype=State&lat=0&lon=0&radius=0&snum=Area%20of%20sampled%20land%20and%20water,%20in%20acres&sdenom=No%20denominator%20-%20just%20produce%20estimates&wc=552018&pselected=None&rselected=County%20code%20and%20name&cselected=EVALID&ptime=Current&rtime=Current&ctime=Current&wf=&wnum=&wnumdenom=&FIAorRPA=FIADEF&outputFormat=HTML&estOnly=Y&schemaName=FS_FIADB.)

### Python examples
```python
import csv
import sys
from fiadb import FIADB

def toFloat(f):
    try:
        return float(f)
    except:
        return 0

FIPS = "36"
STATE_PREFIX = "ny" # ca: 6, co: 8, mt: 30, ny: 36, wi: 55

client = FIADB(verbose=True)

acres_per_county = client.fullreport.get(
    reptype="State",
    snum="Area of sampled land and water, in acres",
    wc=FIPS + "2018",
    pselected="None",
    rselected="County code and name",
    cselected="EVALID",
)["row"]

acres = {
    c["content"][0:5]: c["column"][0]["cellValueNumerator"]
    for c in (acres_per_county[1:])
}

trees_per_county = client.fullreport.get(
    reptype="State",
    snum="Number of live trees (at least 1 inch d.b.h./d.r.c.), in trees, on forest land",
    wc=FIPS + "2018",
    pselected="Species",  # For more grouping, less descriptive names: "Species group"
    rselected="County code and name",
    cselected="EVALID",
)["page"]


data = {
    page["content"]: {
        col["content"][0:5]: toFloat(col["column"][0]["cellValueNumerator"])
        for col in (page["row"][1:])
    }
    for page in trees_per_county
}

for page in data:
    title = "All" if page == "Page total" else page.replace("/", " or ")
    output_matrix = [["FIPS", "PER_COUNTY"]]
    for county in acres:
        try:
            output_matrix.append([county, data[page][county] / acres[county]])
        except KeyError:
            output_matrix.append([county, 0])
```
The result is a list of tree species and the number per county (see `get_state_trees.py`). The results can be exported to files and plotted (for example, using `plotly`, see `plot_state_trees.py`). This method was used to generate the following collection, although the static images were compiled into a grid by hand.

<img src="https://raw.githubusercontent.com/gg314/usda-fs-fiadb-api/master/docs/results/compiled_co.png" alt="" />