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
```

