### Web examples
[Get all species in Wisconsin grouped by county](<https://apps.fs.usda.gov/Evalidator/rest/Evalidator/fullreport?reptype=State&lat=0&lon=0&radius=0&snum=Number%20of%20live%20trees%20(at%20least%201%20inch%20d.b.h./d.r.c.),%20in%20trees,%20on%20forest%20land&sdenom=No%20denominator%20-%20just%20produce%20estimates&wc=552018&pselected=Species%20group&rselected=County%20code%20and%20name&cselected=All%20live%20stocking&ptime=Current&rtime=Current&ctime=Current&wf=&wnum=&wnumdenom=&FIAorRPA=FIADEF&outputFormat=HTML&estOnly=Y&schemaName=FS_FIADB.>)

[Get acres per country in each Wisconsin county](https://apps.fs.usda.gov/Evalidator/rest/Evalidator/fullreport?reptype=State&lat=0&lon=0&radius=0&snum=Area%20of%20sampled%20land%20and%20water,%20in%20acres&sdenom=No%20denominator%20-%20just%20produce%20estimates&wc=552018&pselected=None&rselected=County%20code%20and%20name&cselected=EVALID&ptime=Current&rtime=Current&ctime=Current&wf=&wnum=&wnumdenom=&FIAorRPA=FIADEF&outputFormat=HTML&estOnly=Y&schemaName=FS_FIADB.)

### Python examples
```python
areas = client.fullreport.get(
    reptype="State",
    snum="Area of sampled land and water, in acres",
    wc=552018,
    pselected="None",
    rselected="County code and name",
    cselected="EVALID",
)["row"]
acres_by_county = {
    a["content"]: int(a["column"][0]["cellValueNumerator"]) for a in areas
}

trees = client.fullreport.get(
    reptype="State",
    snum="Number of live trees (at least 1 inch d.b.h./d.r.c.), in trees, on forest land",
    wc=552018,
    pselected="None",
    rselected="County code and name",
    cselected="Species group - Major",
)["row"]

tree_counts_by_county = {
    t["content"]: [int(t["column"][i]["cellValueNumerator"]) for i in range(3)]
    for t in trees
}

tree_density_by_county = {}
for county in acres_by_county.keys():
    try:
        fips = int(county[2:5])
        tree_density_by_county[fips] = [
            int(tree_counts_by_county[county][i] / acres_by_county[county])
            for i in range(3)
        ]

    except ValueError:
        pass
```
The result is a dict of county FIPS codes, each pointing to a list of [trees per acre, softwoods per acre, hardwoods per acre] in each county.