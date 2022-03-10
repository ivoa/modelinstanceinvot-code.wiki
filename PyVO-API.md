## Proposal for an model-oriented API thta does not break the existing one
 
In the following proposal, we consider working on TAP responses thus on tabular data.
Retrieving complete instances such as `Provenance` or `Cube` is out of the scope of this section.

### Regular PyVO API from [readthedocs](https://pyvo.readthedocs.io/en/latest/)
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
```

- We also can ask for a specific dm-type.
```python
row = resultset_dm.get_row_model_view_by_type('mango:status')
> <dm-mapping:INSTANCE dmtype= 'mango:status' .../>
```
Results are given as `etree` instances that can easily be parsed with `Xpath` requests either by user code or by model-specific classes.

One can also ask for `GLOBALS` elements such as coordinate frames or photometric filter.
```python
mapped_models = resultset_dm.get_globals_dmtypes()
> [ 'coords:SpeceFrame', 'photdm:Filter']
row = resultset_dm.get_globals_by_type('photdm:Filter')
> [<dm-mapping:INSTANCE dmtype='photdm:Filter''] .../>, ....]
```
This operation does not tell which measure is linked with which filter. This is achieved by parsing the `Measure` instance which contains e.g. the filter reference.

Usually models do not provide specific classes for each physical quantities; the latest (in `Measure` and `Mango` at least) are identified by UCDs. To deal with this, we have to provide an API based on UCDs.

```python
mapped_models = resultset_dm.get_mapped_ucds()
> [ 'pos.eq;meta.main', 'pos.eq;meta.main', 'phot.mag']
```python
row = resultset_dm.get_row_model_view_by_ucd('phot.mag')
> <dm-mapping:INSTANCE dmtype='meas:GenericMeasure' .../>
```

Requiring clients to parse model instance with XPath, though easy,  would likely dissuade people to use models.
For the most common cases, we may provide placeholder object that facilitate working with model instances

```python
row = resultset_dm.next()
sky_position = resultset_dm.get_ap_sky_position()
```

This must be done for the most popular packages or models (Astropy, Meas, PhotDM Mango)
