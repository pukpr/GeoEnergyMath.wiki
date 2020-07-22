* ENSO- nino34_soi.txt
* AMO - amo.txt
* PDO - pdo.txt 
* IOD - iod.txt
* SOI - soi.txt
* UEP - uep.txt

These all use the `enso_opt` driver exec with the default settings, which are tuned for ENSO. 
Thus, the no-ENSO datasets will take some time to find a solution.  
All rely on an annual delta-like impulse `IMPULSE=DELTA`.

ENSO training interval
---
![](https://imagizer.imageshack.com/img922/8703/tLQ7VI.png)

AMO
---
![](https://imagizer.imageshack.com/img922/8392/j2Pizc.png)

PDO
---
![](https://imagizer.imageshack.com/img924/1373/j7Ad9l.png)

IOD training interval
---
![](https://imagizer.imageshack.com/img922/4661/dmrf0h.png)

That's with a poor initial LTE modulation. Instead, start with low modulations and gradually add higher wavenumber values

![](https://imagizer.imageshack.com/img923/786/OxseXK.png)

Then the cross-validation on a narrow training interval is stronger, i.e. need a reasonable fit before trying cross-val.

![](https://imagizer.imageshack.com/img922/234/53v9FV.png)

SOI training interval
---
![](https://imagizer.imageshack.com/img924/8756/beMTPh.png)

UEP - Universal ENSO Proxy
---
![](https://imagizer.imageshack.com/img924/8014/mT3BKx.png)

This extends back to 1650 and requires the impulse to be set to zero, since the sampling resolution is only once per year. Start with only a low modulation LTE parameter and then add the higher-K values. The tidal factors used for ENSO and UEP are nearly the same, suggesting that the model is stationary prior to 1880 for at least 200 years.

EMI - El Nino Modoki Index
---
This is related to ENSO but concentrates on a higher-K standing wave mode. This blog post describes an experiment using this LTE software 👍  https://geoenergymath.com/2020/07/17/el-nino-modoki/

![](https://imagizer.imageshack.com/img923/3107/eP9btU.png)

---
# The use of `SPLIT_TRAINING` setting
Applying a training interval essentially means that the model is fit or trained against one interval and then tested or validated against an orthogonal interval. As a first experiment, I let the multiprocessor ENSO model run overnight and had the monitor decide which randomly seeded solver running on a training interval had the best results on a test/validation interval. The trainer would only optimize until it took the lead as best validation metric, and it would give up and reset after 100,000 cycles if it couldn't take the lead. I was impressed by the results in that the leader at the end had a training interval correlation coefficient of 0.6 and a validation interval CC of 0.4. This is the sliding correlation results, with the red dotted line showing the best correlation possible (considering noise) by comparing NINO34 against SOI.

![](https://imagizer.imageshack.com/img922/5104/VPfVYE.png)

