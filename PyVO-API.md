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
Proposal for an API with a DM flavour (WIP)
```python
import pyvo as vo
service = vo.dal.TAPService("http://dc.g-vo.org/tap")
resultset_dm = service.search("SELECT TOP 1 * FROM ivoa.obscore", dm_mapping=True)
mapped_models = resultset_dm.get_mapped_dmtypes()

row = resultset_dm.next()
row = resultset_dm.get_row_model_view()

column = resultset["dataproduct_type"]

for row in resultset:
    calib_level = row["calib_level"]
```