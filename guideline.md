# API Guideline

## Annotation workflow

### From the user perspective

- Votable parsing
- Check whether the table is annotated
- ask for a position and get and _DM-enhanced_ `SkyCoord`

### From the Python perspective

- Extracting the XML block
- for each row: building an XML model view of the row
- building model objects from the XML view
- building Astropy objects from the model object

These different steps are under the user control.

## API Components

- **XML block extractor**: read or write mapping blocks from or out VOTables. Does not operate any processing.
- **mapping explorator**: apply the mapping to a particular row and provide endpoints to easily identify the mapped instance
- **Model classes**: place-holder classes for the supported models (MCT/PhotDM/Mango/??)
- **Astropy Extensions**: sub-classes of the Astropy quantities that can be instantiated from the mapping 

## Component location

| Component | location |
| --------- | -------- |
| XML block extractor | `astropy.io.votable` |
| mapping explorator | `pyvo.mivot` |
| Model classes | `pyvo.mivot.vodm` |
| Astropy Extensions | `pyvo.mivot.astropydm` |

Package names are no set for now, they are just here to show the code location depth.

### Native Astropy classes vs extended classes

- All native features are kept
- New constructor with DM related parameters
- Accessor returning the coordinate frame 
- Accessor returning the associated error 
- Accessor returning associated quantities
- Accessor returning extra meta-data (UCD, vocab...) 

**Implementation note**: It could be worth to extend Astropy quantities by using the [delegation](https://refactoring.guru/fr/replace-inheritance-with-delegation) design pattern instead of using inheritance. The would allow to factorize all common DM related functions in one `pyvo.mivot.astropydm` super class while all Astropy functions  are operated by delegated methods.