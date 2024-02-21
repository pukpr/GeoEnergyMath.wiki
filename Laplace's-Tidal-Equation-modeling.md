Laplace's Tidal Equation modeling at GeoEnergyMath ([get started read me](https://github.com/pukpr/GeoEnergyMath#readme))

The LTE project is derived from [Chapter 11](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/9781119434351.ch11) and [Chapter 12](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/9781119434351.ch12).  A discussion forum is [here](https://forum.azimuthproject.org/discussion/comment/22250/#Comment_22250) and a dedicated blog http://GeoEnergyMath.com and look for posts with category https://geoenergymath.com/category/wave-energy/.  Look at the [gist page](https://gist.github.com/pukpr/) for experimentation

This is parallel processing software which will automatically detect how many cores are available and distribute the processing among the CPUs.

<!-- This is parallel processing software, tested extensively for an N=8 core PC -- the goal is to use it on a massively parallel system using this port: https://www.codelabs.ch/cuda-ada/ -->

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

An [interesting paper from 2020](https://www.onlinescientificresearch.com/articles/on-the-determinations-of-weather-seasonal-subseasonal-and-climate-scale-variability-and-overall-trends-in-the-atmosphere-and-ocean.pdf) that ties these cyclic indices to global climate variation. 

# Cross-Validation

This is essentially a time-series modeling and cross-validation tool. In time-domain cross-validation, one interval can be used as training and then tested or cross-validated outside this interval. A naive Fourier series model will do horribly at cross-validation if the underlying behavior is not a predictably linear superposition of Fourier frequency factors ([tidal analysis](Tides) is the exception as that is linear).  So that if one tries to perform cross-validation on e.g. ENSO or IOD time-series, the training interval may appear acceptably good or even excellent but the validation interval will typical show huge over-fitting errors. In contrast, if the fitted model (see red curve below) obeys the physical behavior then the same behavioral pattern will emerge from the model on the cross-validated interval. 

![](https://imagizer.imageshack.com/img923/5066/oYcVCy.png)

Poorly cross-validated models fits, such as the dotted green lines shown above indicate that the underlying model structure is either naively simple (such as the one shown) or not close to the real mechanism. The environment variables `TRAIN_START` and `TRAIN_END`are used to specify the training end-points.

The [art of cross-validation](https://www.semanticscholar.org/paper/The-Art-of-Cross-Validation-in-Geostatistical-Clark/ab72b6037638c86ee726c89e9455d2f182820d1e) is that you need to be somewhat close in the initial model choice. If the wrong initial model is chosen and the validation regions clearly diverge, there is no reason to go on with that model. But if the model is close over all regions, then this is is a good starting point (cries of biased selection notwithstanding). Then if the selective interval training over-fits without huge degradation in the test/validation regions, then the model may have the right DOF. In the chart below, 3 orthogonal intervals have a severe case of over-fit training (set to only 40 years each) yet the surrounding validation intervals show only a modest diversion from the model.

![](https://imagizer.imageshack.com/img922/8228/SiL6Du.png)

The art of interpretation then boils down to evaluating whether -
*  The model is good and the divergence is due to over-fitting on noise 
*  The model is almost good and we are just missing some other factor(s) to account for an ideal correlation (this assumes no noise) 
*  The model is a coincidental heuristic and just the right combination of factors was chosen to allow it to fit on all the intervals, while not degrading on the others.

There are so many aspects to cross-validation, see this presentation (https://www.essoar.org/pdfjs/10.1002/essoar.10500568.1) that we did examining 6 different cross-validation approaches (including the temporal domain cross-validation described on this page).

1.  Temporal-domain cross-validation (shown)
2.  Frequency-domain cross-validation
3.  Multiple-scale validation or mixed temporal/frequency cross-validation
4.  Common-mode cross-validation of different measures, which could be at differing geospatial locations
5.  Geophysics cross-validation, such as using length-of-day or NASA ephemeris data as calibration 
6.  Out-of-band cross-validation, such as using proxy information not used for primary analysis

The final stage for many geophysical measures may be a complete temporal AND spatial cross-validation, at the expense of larger memory and computational requirements.



