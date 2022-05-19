# UVIS Time-dependent photometry

This [note book](https://www.stsci.edu/~WFC3/PhotometricCalibration/UVIS_TD_Photometry.html#UVIS-Time-dependent-photometry) shows examples of photometric data processing.

It can be used to figure out how to implement Photometric classes and especially smart classes grouping e.g. count rates and exposures in order to facilitate the normalization of the flux 

```python
> photometry = mviewer.get_photometry()    
> photometry.__class__
<MivotPhotometry>
> photometry.calibration
<PhotDM instance>
> photometry.mag
12,78
> photometry.flux
123.1e-36 erg/cm2/sec

```