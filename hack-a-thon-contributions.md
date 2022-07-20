# Hack-a-Thon, April 28 - User Contributions

### Astropy classes to map:

* astropy.coordinates.SkyCoord
* astropy.time.Time
* fluxes? magnitudes?
*  class deals with energies, able to translate between wavelengths, energy?
*  Quantity?  Just create the quantity and specify the proper units.
*  SpectralQuantity appears to be a specialization on Quantity for spectral cases:
*  "The advantage of using this class over the regular    `~astropy.units.Quantity` class is that in `SpectralQuantity`, the    ``u.spectral`` equivalency is enabled by default (allowing automatic    conversion between spectral units), and a preferred Doppler rest value and    convention can be stored for easy conversion to/from velocities."
* driven by specutils
* None of these include errors.

Erik T. : spec utils package ? for specific spectral qties ?
https://specutils.readthedocs.io/en/latest/
several aliases on specific qties?
Flux magnitudes ?Erik: To give you one link about what I was just talking about in gathertown - https://github.com/astropy/astropy/blob/main/astropy/units/function/logarithmic.py#L397 is how the Magnitude is implemented and you can see it's quite litertally two lines of code, with all the "real" work in the logquantity class

And https://docs.astropy.org/en/stable/units/logarithmic_units.html#arithmetic-and-photometric-applications is a more clear version of the stuff I was saying about calibration

The API itself:
    
Next steps:

* Report on github wiki. (https://github.com/ivoa/modelinstanceinvot-code/wiki)
* Answer questions
* which classes to implement; see discussion above
* which options should there be when creating an instance (e.g., require PM)
* Are there good examples of science uses that drive the API, i.e., how would we like that code to change?
* Schedule next meeting in a couple weeks.

### Homework:  
* find examples described above
* Work together to write (pseudo)code for the example.  
* That should drive the next steps for implementing/defining the API

Below are some pages each focused on case:
* Vizier [proposal](vizier-proposal)
* UVIS [time dependent photometry](time-dependent-photometry)
* About using [data grouping](data-grouping)

Follow-up meetings:
* 21/07/2022 [note](hack-a-thon-contributions/21_07_22)