Welcome to  GeoEnergyMath 

The LTE project is derived from [Chapter 11](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/9781119434351.ch11) and [Chapter 12](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/9781119434351.ch12). A discussion forum is [here](https://forum.azimuthproject.org/discussion/comment/22250/#Comment_22250) and a dedicated blog http://GeoEnergyMath.com and look for posts with category https://geoenergymath.com/category/wave-energy/

# Oceanic Indices

* [ENSO-related](ENSO) -- NINO34, SOI, etc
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
* [SAO](QBO)

# Geophysical measures

* [Chandler wobble](CW)
* [delta LOD](LOD) (deviations in length-of-day)
* [conventional tidal analysis](Tides)

# The use of `SPLIT_TRAINING` setting
Applying a training interval essentially means that the model is fit or trained against one interval and then tested or validated against an orthogonal interval. As a first experiment, I let the multiprocessor ENSO model run overnight and had the monitor decide which randomly seeded solver running on a training interval had the best results on a test/validation interval. The trainer would only optimize until it took the lead as best validation metric, and it would give up and reset after 100,000 cycles if it couldn't take the lead. I was impressed by the results in that the leader at the end had a training interval correlation coefficient of 0.6 and a validation interval CC of 0.4. This is the sliding correlation results, with the red dotted line showing the best correlation possible (considering noise) by comparing NINO34 against SOI.

![](https://imagizer.imageshack.com/img922/5104/VPfVYE.png)





