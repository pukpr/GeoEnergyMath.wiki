* LOD - dlod.txt

Uses the `lod_opt` driver.  No impulse, but long period tides. Daily numbers since 1962 so is a large file.

delta LOD
---
![](https://imagizer.imageshack.com/img924/748/uIBabl.png)

---

Typical strength of tidal components resolved in a dLOD signal ([from post](https://geoenergymath.com/2020/04/19/length-of-day-ii/)). The red insets are amplitudes for the [ENSO](ENSO) model.

![](https://imagizer.imageshack.com/img922/3986/ehrfki.png)

From the above research article, the strongest amplitudes are in order:

 13.66, 13.63, 27.55, 9.133, 14.7, 7.09, 6.859, 13.78 ... which matches well with the following from the GEM fit over the training interval.

<pre>
Constituent (days)   Amplitude        phase
--------------------------------------------------
  13.66083077000,   0.41230075294,  -4.52253414453,
  13.63341568000,   0.10881491537,  -0.96115837934,
  27.55454988000,  -0.04208881765,  -0.83536966424,
   9.13295078100,  -0.07847884241,  -1.89891749652,
  14.76532679000,  -0.03096425832,  -5.24238121604,
   7.09581061500,  -0.02954736400, -12.02759439805,
   9.12456635500,   0.02297958269,  -0.30765692287,
  13.60611041000,  -0.02022206437,   0.70946492416,
  13.77727494000,   0.01743998577,   2.68553162680,
 182.62323100000,   0.01686180298,  -1.88253574309,
   9.55688740100,   0.01590111242,  -9.46862826469,
   6.85940288400,  -0.01106487770, -20.39693364402,
 365.24646200000,   0.00920325283,   1.13915351839,
  27.09267692000,   0.00753133495,   7.81164633877,
  31.81209136000,  -0.00480248730,  -0.00000000000,
  27.66676713000,   0.00366729955,   1.57384780641,
  27.32166155000,   0.00062108379,   2.79471867899,
3396.79209660000,   0.00038899957,   2.35314927523,
3232.43118870000,   0.00032588684,   5.03089157314,
6793.58419320000,   0.00024657125,   2.40943142942,
1616.21559435000,   0.00000000000,  -0.00000310087,
  27.21222082000,  -0.00000000000,   0.00000570169,
</pre>

The tidal constituents used in fitting dLOD/dt versus ENSO. The annual and semi-annual terms are likely not accurate for ENSO because of the annual impulse (which obscures the strength). The 9.13 term is aliased very close to 40 years so also disappears with an annual impulse. The 27.66 term is stronger in the research article than the LOD fit finds. 

![](https://imagizer.imageshack.com/img924/6130/DbQTBn.png)

other fitting parameters:
<pre>
   0.00000041078, offset
   0.00004431151, bg
  -0.14159078750, mP
  -0.06893011660, mD
   0.00034260725, shift
 107.91350557768, fB
   3.09687336948, k0
   0.06320203517, init
</pre>



# Discussion on tidal harmonics

The long period harmonics faster than monthly and fortnightly are generated through nonlinear reactions, possibly through a Newtonian gravitational model. As R is the distance of the moon to the earth, the inverse cube law of tidal gravitational forcing will create cross-terms as r(t) is slightly changed due to the interactions of the tidal constituents.

_1/(R+r(t))^3_

![f1](http://chart.apis.google.com/chart?cht=tx&chl=G\=\\frac{1}{(R-r(t))^3})

![](https://imagizer.imageshack.com/img924/9054/lLfVI4.png)

The need for the extra harmonics is based on the best fit for the dLOD/dt model. In the following chart, the delta difference between the data and model is seen in the expanded view of the lower panel, with the green difference curve showing periods on the order of 7 days and shorter. This is primarily due to the limited capability of keeping track of all the cross terms. A realistic gravitational forcing should create the nonlinear cross-terms via the inverse cube law above.

![](https://imagizer.imageshack.com/img924/7866/RYzAzn.png)

[An introduction to tides - T. Gerkema
](https://core.ac.uk/download/pdf/80950747.pdf)