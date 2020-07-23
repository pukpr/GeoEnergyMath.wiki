Laplace's Tidal Equation modeling at GeoEnergyMath 

The LTE project is derived from [Chapter 11](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/9781119434351.ch11) and [Chapter 12](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/9781119434351.ch12). A discussion forum is [here](https://forum.azimuthproject.org/discussion/comment/22250/#Comment_22250) and a dedicated blog http://GeoEnergyMath.com and look for posts with category https://geoenergymath.com/category/wave-energy/

# Oceanic Indices

* [ENSO-related](ENSO) -- NINO34, SOI, UEP, etc
* [AMO](ENSO) 
* [PDO](ENSO) -- aka IPO
* [IOD](ENSO) -- aka DMI
* [NAO](NAO)
* [PNA](PNA)
* [AAO](NAO) -- aka SAM
* [AO](NAO)  -- aka NAM

# Atmospheric Indices

* [QBO](QBO)
* [MJO](MJO)
* [SAO](SAO)

# Geophysical measures

* [Chandler wobble](CW)
* [delta LOD](LOD) (deviations in length-of-day)
* [conventional tidal analysis](Tides)
* [sea level height](SLH)


# Cross-Validation

This is essentially a time-series modeling and cross-validation tool. In time-domain cross-validation, one interval can be used as training and then tested or cross-validated outside this interval. A naive Fourier series model will do horribly at cross-validation if the underlying behavior is not a predictably linear superposition of Fourier frequency factors ([tidal analysis](Tides) is the exception as that is linear).  So that if one tries to perform cross-validation on e.g. ENSO or IOD time-series, the training interval may appear acceptably good or even excellent but the validation interval will typical show huge over-fitting errors. In contrast, if the fitted model (see red curve below) obeys the physical behavior then the same behavioral pattern will emerge from the model on the cross-validated interval. 

![](https://imagizer.imageshack.com/img923/5066/oYcVCy.png)

Poorly cross-validated models fits, such as the dotted green lines shown above indicate that the underlying model structure is either naively simple (such as the one shown) or not close to the real mechanism. The environment variables `TRAIN_START` and `TRAIN_END`are used to specify the training end-points.



