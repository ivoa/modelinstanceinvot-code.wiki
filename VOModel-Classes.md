# VO Model class patterns

Once the model viewer is able to provide a model view of the table rows, we have to design the most convenient way to take the best of it.

We can consider different levels.

## Level 0: Working with the XML serializations of the model instances.

The model viewer build an XML serialization of the model view by resolving references and gathering all model components together (e.g. space frame or filter descriptors). 
These XML serializations can be provided as such to the client:

```python
row = mviewer.get_next_row()
row_model_view = mviewer.get_model_view(resolve_ref=False)
phot_points = mviewer.get_model_component_by_type("sed:PhotPoint")
for ele in row_model_view.xpath('.//ATTRIBUTE[@dmrole="sed:Source.name"]'):
   print(f'name is {ele.get("value")}')
   break
```

This is very simple to implement but supposes users to have a good knowledge of the models. 

## Level 1: Wrapping XPath queries with generic classes.

Starting from the above XML serialization we could use classes able to operate sequences of XPath searches in order reach model leaves in one shot:

```python
row = mviewer.get_next_row()
row_model_view = mviewer.get_model_view(resolve_ref=False)
phot_points = mviewer.get_model_component_by_type("sed:PhotPoint")
# Get the timescale value of photometric point 
timescale = phot_points[0].get_attribute("coords:CoordinateCoordSys", 
                                         "coords:PhysicalCoordSys.frame", 
                                         "coords:TimeFrame.timescale").value
```

This also supposes the user to have a good knowledge of the model, but the query path is easier to setup. 

## Level 2: Model specific classes:

Let's suppose the model package has placeholder objects for the classes of the most popular models. Such objects can be design to encapsulate the XML parsing:

```python
row = mviewer.get_next_row()
row_model_view = mviewer.get_model_view(resolve_ref=False)
phot_points = mviewer.get_model_component_by_type("sed:PhotPoint")
# Get a photemetric calibration instance compliant with PothDM
phot_cal = PhotCal(phot_points[0])
print(f"spec_loc = {phot_cal.photometryFilter.spectralLocation}")
```

This approach is very easy and do not require a deep knowledge of the model, but it supposes the PyVO classes to be sync with the models. It is to be noted that such classes could be automatically generated or updated from the VO-DML model serialization.

## Level 3: API specific classes:

Users are used to work with object provided by their favorite framework (e.g. Astropy). In these conditions, it is very useful to enable the model processor to directly generate instances of e,g, Astropy classes:

```python
row = mviewer.get_next_row() 
# get the astropy SkyCoord object for that row
position = mviewer.get_astropy_sky_coord()  
```

This approach ensure a great consistency between the model mapping and the end-user API. However we can loose information or consistency  if both VO and Astropy models do not match together.

## Level 4: Up to you 
