# Moving the VODML parser to the AstroPy PyVo ecosystem

Being here at the standard definition level, we do not propose to implement science applications working with models.
The target of the project is rather to figure out what a model-bases toolbox could look like.

Not taking into account any sort of naming or packaging issue, what we may propose to Pthon users an API looking like that pseudo code: 
```python
votable = parse("votable_path")
model_view  = ModelView(votable)
data_row = model_view.get_next_row()
# get the model view on the current data row
mapped_data_row = model_view.get_model_view()
# get an Astropy sky position
sky_position = mapped_data_row.get_sky_position()
.....
```

To achieve such an API, there are some bottom-to-top steps we have top tackle with: 

There are 2 types of questions we have to answer:
- What to do?
- How to do it in the Pyxxx context?

The purpose of this Wiki is to gather the responses to these questions

## Step 1

The first think we need is to enable Astropy to read/write mapping blocks in VOTables
- Agree on an API. 
  - An example has been developped in this [clone](https://github.com/lmichel/astropy)
  - see the code [here](https://github.com/lmichel/astropy/tree/VODML_readout/examples/modelmapping)
  - The API might be simplified but the basic functionalities are there.
  - There is an [issue](https://github.com/astropy/astropy/issues/12153) open on that subject.
- How to insert that proposal in the AstroPy loop?
- Which timescale?

## Step 2

Create an object able to provide a model view to data read in classical data views
- Where is better location for such an object
  - Astropy? _I think astropy core developers will be uncomfortable having too much vo-specific functionality into astropy core TD)_
  - **PyVO?**
  - A specific package? **Wouldn't be visible enough + a risk of divergence with PyVO (LM)**

## Step 3

Create Python classes matching the usual models (Meas, Coords, PhtDM...)
- Where is the location for such an object
  - Astropy? _same reason as above_
  - **PyVO**
    - See the GAIA example [here](https://github.com/ivoa/modelinstanceinvot-code/blob/merge-syntax/python/examples/example.4.astropy.py)
  - A specific package? _same reason as above_
