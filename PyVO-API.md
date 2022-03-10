## Proposal for an model-oriented API thta does not break the existing one
 
Regular PyVO API from [readthedoc](https://pyvo.readthedocs.io/en/latest/)
```python
import pyvo as vo
service = vo.dal.TAPService("http://dc.g-vo.org/tap")
resultset = service.search("SELECT TOP 1 * FROM ivoa.obscore")
row = resultset[0]
column = resultset["dataproduct_type"]

for row in resultset:
    calib_level = row["calib_level"]
```

