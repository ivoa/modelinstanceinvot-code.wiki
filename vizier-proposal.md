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
resultset_dm = service.search("SELECT TOP 1 * FROM ivoa.obscore", dm_mapping=True)

# The model viewer allows the user to navigate through a data model view.
if resultset_dm.containsMangoInstances() is True:
    model_viewer = ModelViever(resultset_dm)
else:
     ...

# Gets the MANGO object mapping the first row (can iterate upon the whole table)
for mango_type in self.model_viewer.get_model_component_by_type("mango:MangoObject"):
    mango_object = MangoObject(mango_type)
    # Print out all mapped parameters
    for mango_parameter in mango_object._parameters:
        print(mango_parameter)

> #position.corrected (Source sky position) pos;meta.main=[51.3808858436 deg 2.0276946271273 deg ICRS] +/-2.121132 arcsec
> #flux.corrected (EB1 flux) phot.flux;em.X-ray=[6.737939e-16 erg/cm**2/s XMM/EPIC/EB1] +/-3.483969e-16 erg/cm**2/s
> #hardnessratio.computed (EB1/EB2 hardness ratio) phot.flux;arith.ratio=[-1.0 XMM/EPIC/EB1<>XMM/EPIC/EB2] +/-0.3543267 

```

