# Moving the VODML parser to the AstroPy PyVo ecosystem

Being here at the standard definition level, we do not propose to implement science applications working with models.
The target of the project is rather to figure out what a model-bases toolbox could look like.
Not taking into account any sort of naming or packaging issue, what we would like to propose ti Pyxx users an API similar to that pseudo code: 
```python
votable = parse("votable_path")
model_view  = ModelView(votable)
data_row = model_view.get_next_row()
# get the model view on the current data row
mapped_data_row = model_view.get_model_view()
# get the Astropy sky position
sky_position = mapped_data_row.get_sky_position()
.....
```

To achieve this API, there are some bottom-to-top steps we have top tackle with. 

There are 2 sorts of questions we have to answer:
- What to do?
- How to do it in the Pyxxx context?

The purpose of this Wiki is to gather the responses to these questions

## Step 1

The first think we need is to enable Astropy to read/write mapping blocks in VOTables
- Agree on an API
- How to insert that proposal in the AstroPy loop?
- Which timescale

## Step 2

Create an object able to provide a model view to data read in classical data views
- Where is better location for such an object
  - Astropy?
  - PyVO?
  - A specific package?

## Step 3

Create Python classes matching the usual models (Meas, Coords, PhtDM...)
- Where is the location for such an object
  - Astropy?
  - PyVO?
  - A specific package?
