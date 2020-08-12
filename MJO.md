* MJO - mjo.txt

This uses the `enso_opt` driver but needs tuning for a daily data set.

`export IMPA=399`
`export IMPB=400`
`export IMPULSE=SIN`
`export CLIMATE_INDEX=mjo.txt`
`export SAMPLING=365.0`
`export THRESHOLD=90`
`export THRESHOLD=99`
`export THRESHOLD_ACTION=CATCHUP`
`export METRIC=RMS`
`export METRIC=CC`
`export SPREAD_MIN=0.0000001`
`export SPREAD_MAX=0.1`
`export MAXLOOPS=100000`


![](https://imagizer.imageshack.com/img922/5086/7VUrwn.png)

As the details are finely resolved, it may make sense to train on a subset of the data

![](https://imagizer.imageshack.com/img923/8518/1nmmLL.png)

![](https://imagizer.imageshack.com/img923/7449/JeZXG0.png)

![](https://imagizer.imageshack.com/img923/1572/UsIlE1.png)

---

Explore split training, which is training on 1/2 the data and threads submitting metrics on the other 1/2. Thus, the training and validation are somewhat separated.

`export SPLIT_TRAINING=1`
`unset SPLIT_TRAINING`

---
Very good correlation using expanded harmonics approach

![](https://imagizer.imageshack.com/img923/4081/k746I0.png)

![](https://imagizer.imageshack.com/img922/9681/PKFuF9.png)

![](https://imagizer.imageshack.com/img922/3151/phzHgQ.png)

