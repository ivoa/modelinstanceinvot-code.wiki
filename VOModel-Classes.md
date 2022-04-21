# VO Model class patterns

Once the model viewer is able to provide a model view on table rows, we have to design the most convenient way to use these model views.

We can consider different level.

## Level 0: Working the XML serializations of the model instance.

The model viewer build XML serializations of the model view by resolving references and gathering all components of that model. 
Such serializations can be provided as such to the client:

```python
row = mviewer.get_next_row()
row_model_view = mviewer.get_model_view(resolve_ref=False)
phot_points = mviewer.get_model_component_by_type("sed:PhotPoint")
for ele in row_model_view.xpath('.//ATTRIBUTE[@dmrole="sed:Source.name"]'):
   print(f'name is {ele.get("value")}')
   break
```

This is very simple to implement but supposes users to have a good knowledge of the models. 

## Level 1: Wrapping XPath queries in generic classes.

Starting from the above XML serialization we could use classes able to operate sequences of XPath searches in order reach model leaves in one shot:

```python
row = mviewer.get_next_row()
row_model_view = mviewer.get_model_view(resolve_ref=False)
phot_points = mviewer.get_model_component_by_type("sed:PhotPoint")
timescale = phot_points.get_attribute("coords:CoordinateCoordSys", 
                                      "coords:PhysicalCoordSys.frame", 
                                      "coords:TimeFrame.timescale").value
```