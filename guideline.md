# API Guideline

## Annotation workflow

### From the user perspective

- Votable parsing
- Check whether the table is annotated
- ask for a position and get and _DM-enhanced_ `SkyCoord`

### From the user perspective

- The 

## API Components

- **XML block extractor**: read or write mapping blocks from or out VOTables. It does not operate any processing.
- **mapping explorator**: apply the mapping to a particular row and provide en points to easily identify the mapped instance
- **Model classes**: place-holder classes for the supported models (MCT/PhotDM/Mango/??)
- **Astropy Extensions**: sub-classes of the Astropy quantities thta can be instantiated from the mapping 

## Component location

| Component | location |
| --------- | -------- |
| XML block extractor | `astropy.io.votable` |
| mapping explorator | `pyvo.mivot` |
| Model classes | `pyvo.mivot.vodm` |
| Astropy Extensions | `pyvo.mivot.astropydm` |

Package names are no set for now, they are just here to show the code depth.