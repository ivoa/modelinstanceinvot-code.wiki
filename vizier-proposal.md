In Spring 2021 Gilles Landais (Vizier) has presented his expectations for a fruitful use the annotation (based on Mango). 

The complete presentation can be found on the IVOA pages.

Below is a screenshot of the slide suggesting a possible API:
![Screenshot 2022-05-19 at 15 52 43](https://user-images.githubusercontent.com/11462648/169310041-d22f4375-9fab-4f56-901d-e0f3de21ea89.png)

## Pseudo code proposal

The code snippets below show how the Gille's proposal could be implemented with an API derived from the MIVOT reference implementation.

We suppose the VOTable to be annotated with Mango. Mango instances must be seen as open containers for MCT classes.

```python
import pyvo as vo
service = vo.dal.TAPService("http://model.enable.org/tap")
# resultset_dm overrides resultset by providing access to DM annotation 
resultset_dm = service.search("SELECT TOP * FROM mytable", dm_mapping=True)

# The model viewer allows the user to navigate through a data model view.
if resultset_dm.containsMangoInstances() is True:
    model_viewer = ModelViever(resultset_dm)
else:
     ...

# Gets the MANGO object mapping the first row (can iterate upon the whole table)
for mango_type in model_viewer.get_model_component_by_type("mango:MangoObject"):
    mango_object = MangoObject(mango_type)
    # Print out all mapped parameters
    for mango_parameter in mango_object._parameters:
        print(mango_parameter)

> #position.corrected (Source sky position) pos;meta.main=[51.3808858436 deg 2.0276946271273 deg ICRS] +/-2.121132 arcsec
> #flux.corrected (EB1 flux) phot.flux;em.X-ray=[6.737939e-16 erg/cm**2/s XMM/EPIC/EB1] +/-3.483969e-16 erg/cm**2/s
> #hardnessratio.computed (EB1/EB2 hardness ratio) phot.flux;arith.ratio=[-1.0 XMM/EPIC/EB1<>XMM/EPIC/EB2] +/-0.3543267 

```

We can for instance get both space frames and the photometric filters:

```python
print("\nData set space frame(s)")
for mango_parameter in mango_object._parameters:
    if mango_parameter.isPosition():
        print(mango_parameter.measure.coord.coordSys.label)

print("\nData set photometric filters(s)")
for mango_parameter in mango_object._parameters:
    if mango_parameter.isPhotometry():
        print(mango_parameter.measure.coord.coordSys.frame.photCal.photometryFilter)

> Data set space frame(s)
> ICRS
> 
> Data set photometric filters(s)
> == PhotometryFilter =====
>   fpsidentifier: None
>   identifier: XMM/EPIC/EB1
>   name: XMM EPIC EB1
>   bandname: EB1
>   bandwidth: == Bandwidth =====
>   ucd:instr.bandwidth;stat.fwhm
>   start-stop:[0.2 to 0.5]
>   extent: 0.3
>   unitexpression: keV

>   description: Soft
>   dateValidityFrom: None
>   dateValidityTo: None
>   == SpectralLocation =====
>   ucd:em.wl.effective
>   value:0.35 keV
>   == Bandwidth =====
>   ucd:instr.bandwidth;stat.fwhm
>   start-stop:[0.2 to 0.5]
>   extent: 0.3
>   unitexpression: keV
```

we can also build per-filter light curves. 
We assume here that both time and photometric values are bind with the parameter association proposed by MANGO.

```python
# Look for the TS to be plotted
index = 0
ts_indices = []
for mango_parameter in mango_object._parameters:
    if mango_parameter.isPhotometry():
        ts_index = {"name": mango_parameter.measure.coord.coordSys.frame.photCal
                    "param_index": index
                    "timestamps":[],
                    "photpoints":[]}
        ts_indices.append(ts_index)
    index ++

# Populated the TS data arrays
# Process TS one by one (not optimized but more informative)
for ts_index in ts_indices
    # Iterate over the data for each TS
    while model_viewer.get_next_row() is not None:
        mango_instance = model_viewer.mangoInstance()
        # Get the photometric point
        phot_point = mango_instance.parameters[ts_index["param_index"]]
        ts_index["photpoints"].append(phot_point.measure.coord.cval)
        # Let's assume that timestamps are mapped as measures associated with photometric points
        for ass_param in phot_point.get_associated_measure():
            if ass_param.isTime():
                ts_index["timestamps"].append(ass_param.measure.coord.cval)
                break
    # rewind the data iterator for the next TS
    model_viewer.rewind()

# Plot the TS
for ts_index in ts_indices:
   plot_or_do_anything_else(ts_index["name"], ts_index["timestamps"], ts_index["photpoints"], otheroptions)
```




