### Web example
[A list of all species in the database.](<https://apps.fs.usda.gov/Evalidator/rest/Evalidator/refTable?colList=common_name,%20genus,%20species&tableName=REF_SPECIES&whereStr=upper(common_name)%20like%20%27%%%27&outputFormat=HTML>)

### Python example
```python
# List all unique entries with "walnut" in the common name
walnuts = client.reftable.get(
    tableName="REF_SPECIES",
    colList="common_name, genus, species",
    whereStr="upper(common_name) LIKE '%WALNUT%'\r\n"
)
```

| Common Name                      | Species               |
| -------------------------------- | --------------------- |
| West Indian walnut               | _Juglans jamaicensis_ |
| English walnut                   | _Juglans regia_       |
| Indian walnut                    | _Aleurites moluccana_ |
| walnut spp.                      | _Juglans spp._        |
| black walnut                     | _Juglans nigra_       |
| northern California black walnut | _Juglans hindsii_     |
| southern California black walnut | _Juglans californica_ |
| Texas walnut                     | _Juglans microcarpa_  |
| Arizona walnut                   | _Juglans major_       |