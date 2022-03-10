## Proposal for an model-oriented API thta does not break the existing one
 
### Regular PyVO API from [readthedoc](https://pyvo.readthedocs.io/en/latest/)
```python
import pyvo as vo
service = vo.dal.TAPService("http://dc.g-vo.org/tap")
resultset = service.search("SELECT TOP 1 * FROM ivoa.obscore")
row = resultset[0]
column = resultset["dataproduct_type"]

for row in resultset:
    calib_level = row["calib_level"]
```

### Proposal for an API with a DM flavour (WIP)

We assume to work with an vodml-enable Astropy package such as [this](https://github.com/lmichel/astropy/tree/VODML_readout/examples/modelmapping).

The serice connection has no reason to be changed.
```python
import pyvo as vo
service = vo.dal.TAPService("http://dc.g-vo.org/tap")
```

The data search is similar, but the search method must be overloaded to support the request of working with the model mapping.
- The search endpoint returns an instance of a subclass of `ResultSet` (e.g. `ResultSet_DM`)enable to generate data model views.
- `ResultSet_DM` operates all functionalities of `ResultSet` plus some model specific to deal with models.
- The usage of either `ResultSet_DM` or `ResultSet` is transparent for users not model-aware.
- `ResultSet_DM` could replace `ResultSet` actually.
```python
resultset_dm = service.search("SELECT TOP 1 * FROM ivoa.obscore", dm_mapping=True)
row = resultset_dm[0]
column = resultset_dm["dataproduct_type"]

```

Here starts my proposal for the model related functions.
- The first step is to know which models are mapped
- We can either get he whole mapping block as an `etree` instance

```python
mapping _block = resultset_dm.get_block()
> <dm-mapping:VODML>
>    ...
></dm-mapping:VODML>
```
- or look for mapped models
```python
mapped_models = resultset_dm.get_mapped_models()
> [ 'Measure', 'Coordinates', 'Mango', 'photDM']
```

- or get the model classes on which data are mapped
```python
mapped_models = resultset_dm.get_mapped_dmtypes()
> [ 'meas:Position', 'mango:status', 'photdm:PhotometryCalib']
```

From that point, we have everything we need to play with model instances.
- It is important that `ResultSet_DM` provides a getter on the last read row; this will facilitates the model operation we will apply on that row.
- The first thing we can ask for is the complete mapped row (XML or JSON)
```python
row = resultset_dm.next()
row = resultset_dm.get_row_model_view()
> <dm-mapping:INSTANCE dmtype= 'meas:Position' .../>
> <dm-mapping:INSTANCE dmtype= 'mango:status' .../>
> <dm-mapping:INSTANCE dmtype= 'photdm:PhotometryCalib' .../>
row = resultset_dm.get_row_json_model_view()
> {@dmtype= 'meas:Position' ...}

- We also can ask for a specific dm-type.
```python
row = resultset_dm.get_row_model_view_by_type('mango:status')
> <dm-mapping:INSTANCE dmtype= 'mango:status' .../>
```
The results are given as `etree` instance that can easily parsed with `Xpath` either by user code or by model-specific classes.
row = resultset_dm.get_row_json_model_view()
> {@dmtype= 'meas:Position' ...}

column = resultset["dataproduct_type"]

for row in resultset:
    calib_level = row["calib_level"]
```