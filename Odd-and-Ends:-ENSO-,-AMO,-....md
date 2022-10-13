
![image](https://user-images.githubusercontent.com/2855758/192016066-4d2af940-5987-407b-bc86-52d1bd55a753.png)


![image](https://user-images.githubusercontent.com/2855758/189455508-5a8e1db5-a068-4cc6-9275-a9d8929cda78.png)
Series1 is AMO, Series2 is ENSO
![image](https://user-images.githubusercontent.com/2855758/189455682-49fec93c-6e91-4494-aeb7-4a99ff494e5c.png)

![image](https://user-images.githubusercontent.com/2855758/189455703-515df040-7835-47b1-8c2c-a2d79aee2059.png)

![image](https://user-images.githubusercontent.com/2855758/189455776-a8c71afa-f1db-4981-805f-85e98ea2d3f7.png)

![image](https://user-images.githubusercontent.com/2855758/189455820-97ca1a4a-ba42-4dca-b03f-c0940ce894e9.png)

The relationship between the LTE modulation of AMO and ENSO is 13/9. In other words, the modulation ration of AMO to ENSO is 13/9, indicating approximately the main wavenumber ratio.

***

Cross-validation https://geoenergymath.com/2022/09/12/cross-validation/comment-page-1/#comment-3647

![image](https://user-images.githubusercontent.com/2855758/189902305-929a9286-ed81-445b-86a6-6b6faeb424f9.png)

Now peek at what is before 1880

![image](https://user-images.githubusercontent.com/2855758/189902965-3c09cf82-de48-4f22-a040-4921cd2bcb07.png)

try a later excluded region
![image](https://user-images.githubusercontent.com/2855758/189939041-d3b739e7-6208-4853-a4c8-494c9b3b6582.png)

this is a CC=0.19 in the excluded region
![image](https://user-images.githubusercontent.com/2855758/189947169-851c7f49-4c74-4d32-a5a5-15fe747a606b.png)

CC=0.268
![image](https://user-images.githubusercontent.com/2855758/189947766-81a4864c-2a06-4669-b538-c16cf123c65e.png)

this is a CC=0.34, note how all the El Nino peaks register
![image](https://user-images.githubusercontent.com/2855758/189960633-feefe873-2897-462b-aa0c-9bb40e73d214.png)

identifies the strong 1878 El Nino peak
![image](https://user-images.githubusercontent.com/2855758/189961575-86401f10-e7d8-4d79-843c-e1e46fbc319e.png)

from 1882 to 2005
![image](https://user-images.githubusercontent.com/2855758/189998757-1a942760-add7-412f-811c-fc02c1d3e9fa.png)

Taking the SOI CC=0.307
![image](https://user-images.githubusercontent.com/2855758/190057700-6a6f55ba-979a-4d81-8c98-889d989a0138.png)

This is amazing, at least for the 1850 to 1880 AMO cross-validation, which is truly out-of-band since I hadn't looked at it until this morning (9/15/2022)

![image](https://user-images.githubusercontent.com/2855758/190467033-6bc19cfc-fd17-4f49-b72c-cf0db7320578.png)

Not as good 
![image](https://user-images.githubusercontent.com/2855758/190523462-532a6a45-ae3d-425b-aa40-346ad331370a.png)

Peeking 👏
![image](https://user-images.githubusercontent.com/2855758/190611562-167fc5a7-314b-4520-910f-4a0d94c30fb2.png)

***
AMO Resp file
``
REF_TIME                       0.000
ALIAS                          FALSE
CAL                            true
CLIMATE_INDEX2                  amo_long.dat
CLIMATE_INDEX                  amo_short.dat
CLIMATE_INDEX1                  amo_avg.dat
DLOD_REF                       true
FILTER                         0.3
FLIP                           0.001
FORCING                        FALSE
FSTEP                          0.18
F9                             0
IMPA                           9.03
IMPB                           9
IMPC                           -1
IMPD                           -1
IMPULSE                        DELTA
IR                             0.0
MAXH                           10000
MAXLOOPS                       10000
MERMS                          FALSE
METRIC                         CC
MLR                            FALSE
NH                             "1 1 1 1 1 1"
NM                             2
PARETO                         false
RESET                          FALSE
SAMPLING                       12.0
SCALING                        1.0
SINPOW                         0
SPLIT_LOW                      FALSE
SPLIT_TRAINING                 FALSE
SPREAD_CYCLE                   100.0
SPREAD_MIN                     0.0000000001
SPREAD_MAX                     0.15
STARTING_METRIC                0.001
STEP                           false
THRESHOLD                      99
THRESHOLD_ACTION               CATCHUP
-TRAIN_END                      1945
TRAIN_START                    1975
TRAIN_END                      2010
-TRAIN_START1                    1945
TREND                          FALSE
-YEAR                           0.0000000
-IMPAVALUE                      9.03
-IMPBVALUE                      0.25
-BG                             55.0
``
Par file
``
offs   -0.00001711551
bg      0.00020030315
impA   -0.00000102529
impB   -0.00000009551
impC   -0.00002372596
delA   17.11980788666
delB    0.23350727003
asym   -0.21240969258
ann1    0.02930321102
ann2    9.06845612020
sem1    0.00824587676
sem2   -0.93170523013
year   -0.00001326091
IR      0.00994075386
ma     -0.00008581213
mp     -0.00026765864
shfT    0.02018035163
init  -23.47378548700
   9.10846048930   0.00097635750  -2.49459255430
  29.53064711857   0.00552018076   1.56262479778
  27.09261953873   0.00440782459   1.81523716493
   7.08840404136   0.00699233383   2.86823717042
   6.85248206692   0.00665998355   2.75973268238
  13.60611041000   0.01388816107  -0.33375338018
  13.66081618500   0.31587420751  -2.25408570419
3397.64080307470   0.00630059390   0.78695048661
   9.12068594402   0.03807358120  -2.66666397699
  13.77727494000   0.01207817394   1.50206944761
6795.28160614939   0.00618382296  -4.86384085163
  27.55454988000   0.08192907193   2.07477742518
  27.66673720859   0.00562770233  -2.31950118599
  27.44326870576   0.00941016696   0.19108206970
1616.09851046018   0.00312140027   1.46292447570
   6.85939920631   0.01481120922   2.15828222262
   7.09580593320   0.02084236146   1.60581626419
   9.55687890877   0.02256679762   2.20248413928
   9.13294426107   0.09097468174   2.99339888156
  27.32163237000   0.00018604768  -1.80649248350
  27.21222082000   0.00401222285   0.63741915106
   9.18484996000   0.00267018427   1.80251409686
  14.76532355928   0.02461059076   0.61981338588
  31.81207637631   0.01411837676   1.56096106956
   9.54345699807   0.01137010914  -2.31962528936
  13.63340841926   0.12835184690  -1.28549688204
  26.98503088862   0.00202746424   1.72006729046
ltep   -1.31072199963
ltep    0.72899654672
ltep    0.27337084755
ltep   -1.48421343910
ltep   -2.44038649532
ltep   -6.65995487211
ltep   -0.88861900129
ltep    4.36123851719
ltep   -0.51022384015
ltep   11.30620082264
ltep   24.79533049773
harm  1904
harm  3
harm  1261
harm  15
harm  387
harm  159
harm  5041
harm  43467
harm  21297
harm  10025
harm  4537
harm  0
``
other training intervals (not from scratch but evolved)

![image](https://user-images.githubusercontent.com/2855758/190839918-7bd5651d-594e-437b-93a0-aa3f50d54ad7.png)

![image](https://user-images.githubusercontent.com/2855758/190870154-15a160d9-63a0-47f1-8d11-786d4473ac0e.png)

![image](https://user-images.githubusercontent.com/2855758/190870363-83ebad3e-559c-405b-8d91-154721b356ea.png)


# IOD
![image](https://user-images.githubusercontent.com/2855758/190921748-e4cdc920-38f1-4144-8fc1-26a97571b0d1.png)

this is from scratch, the CC=0.999 contrasted to a .985 above.  Relaxing the CC may be the key
![image](https://user-images.githubusercontent.com/2855758/190929439-4a5936ee-bc30-4b7e-a3c1-a313307d3939.png)

this updated from an ENSO NINO34
![image](https://user-images.githubusercontent.com/2855758/191093343-ea0f5ad7-0632-4b8a-9b10-d21543b29a28.png)

alternate
![image](https://user-images.githubusercontent.com/2855758/191342999-e282e290-95da-4467-a15f-fecd627dbcd5.png)



# PDO
![image](https://user-images.githubusercontent.com/2855758/191342869-5422eaf3-cd19-4d58-b910-a491d4558dd7.png)

 enso_opt.exe.par.exclude1970-2005

![image](https://user-images.githubusercontent.com/2855758/191352134-dae7f845-d145-4a71-8ecc-35c1709d73d7.png)

# SOI

CC =0.845 on training

![image](https://user-images.githubusercontent.com/2855758/192319172-65904d30-3f6a-4b6e-be76-7883b296337a.png)

This is interesting because I started with a fundamental LTE of 0.05 and allowed 8 harmonics to rearrange with a max of 500. CC = 0.75 after also providing a value of LTE=0.78 to the mix as that appeared in the spectrum

![image](https://user-images.githubusercontent.com/2855758/192345546-51bf3298-8838-4e21-8c9c-5d6fa87f1e8c.png)

`   0.00000000000 :trend:
  -0.01244978615 :K0:
  -0.07709815026 :level:
  -0.75431809798,    0.15353400299,    0.14426134431-15
   0.04997762100,    0.14549398125,   -0.89245693398 1
   9.69565847418,    0.15543938462,   -3.02455667799 194
  31.93569981960,    0.20227672416,    0.16227458048 639
  24.18916856445,    0.37957225321,   -1.22043490703 484
  15.79292823630,    0.18105129940,   -1.44287317147 316
   4.84782923709,    0.15311203212,    1.33223493951 97
  37.73310385571,    0.29352511731,   -2.14270299658 755
   6.24720262512,    0.17230685511,    3.13197749730 125
  47.87856091890,    0.66820841495,    2.60340581051 958
EXITING
CC   0.7493349261   0.0000000000   2 1
   0.99990136692:dLOD:`

# AMO

![image](https://user-images.githubusercontent.com/2855758/193040101-d14b16fc-1f91-412d-a9f3-8b00202e57e5.png)

# SOI DARWIN

![image](https://user-images.githubusercontent.com/2855758/193474922-202823b8-e57f-49ce-8be3-428c44aea81c.png)
(wrong excluded training)

`offs   -0.00001022478
bg      0.00000208019
impA    0.00000107657
impB    0.00002359465
impC   -0.00000000000
delA   17.23410233011
delB    0.25557128288
asym   -0.17471435967
ann1   -0.10458144328
ann2    0.85844059543
sem1    0.06484087550
sem2   -1.36730053695
year   -0.00000157389
IR     -0.00215347288
ma      0.00000030559
mp      0.00000000000
shfT    0.01971794503
init    0.00000000000
   9.10846048930   0.00367712457  -2.32782487817
  29.53064704217   0.00338465652   4.73213813531
  27.09261953873   0.00390306379   1.76960960538
   7.08840403256   0.00995097622   2.99132142446
   6.85248206692   0.00822678798   3.55148735457
  13.60611041000   0.01025941469  -0.43879765473
  13.66081618500   0.30149044103  -2.28477651851
3397.64080307470   0.00119961816   0.00043082258
   9.12068594402   0.03280720261  -2.76167109712
  13.77727494000   0.01440808513   1.59186405623
6795.28160614939   0.00064068759  -5.19266937047
  27.55454988000   0.07850150743   2.10941398425
  27.66673720859   0.00544473971  -2.45898204264
  27.44326870576   0.00699158572   0.25188620259
1616.09851046018   0.00186989439  -2.80644269842
   6.85939920631   0.01764087210   2.15455156816
   7.09580592438   0.01993658567   1.72846566163
   9.55687889277   0.01475333907   2.46519621493
   9.13294426107   0.08680351326   2.93723462226
  27.32163237000   0.00327283931   3.26463800007
  27.21222082000   0.00204206447   1.05790218261
   9.18484996000   0.00391135911   0.20746567480
  14.76532352108   0.02191410672   0.50632788162
  31.81207619900   0.01723709417   1.81508274553
   9.54345698211   0.00660889819  -2.61815148807
  13.63340841926   0.12511831465  -1.30251009608
  26.98503088862   0.00507668048   1.70311815501
ltep    2.23764224937
ltep    0.70957712065
ltep    0.21847641827
ltep  -23.00082842094
ltep -201.25715676336
ltep    2.63021173963
ltep    0.22705702494
ltep   -0.62343867412
ltep   16.46398754859
ltep   -9.09501054943
ltep   -0.00436425729
harm  7
harm  1798
harm  109
harm  1538
harm  13491
harm  33802
harm  6077
harm  17020
harm  43467
harm  9461
harm  18621
harm  10
harm  0
`
cc=0.84
![image](https://user-images.githubusercontent.com/2855758/193475135-8e2ac30a-8ce4-4b69-8b0a-a24561f447bb.png)

# Tahiti

cc=0.736 (reverse)
![image](https://user-images.githubusercontent.com/2855758/193574272-176487a9-d7ac-4f11-ad5a-36429e5b0a23.png)

cc=0.8 (not-reversed)
![image](https://user-images.githubusercontent.com/2855758/193580559-837ca3aa-0fa3-4d29-bba5-bb19cc27e911.png)

cross-validation
![image](https://user-images.githubusercontent.com/2855758/193658222-3c61c69a-f03f-4603-a71f-8273656778e3.png)

Back to DARWIN
![image](https://user-images.githubusercontent.com/2855758/193658616-debbc25e-5b91-4045-8a96-09f15ed2d405.png)

# SOI check
![image](https://user-images.githubusercontent.com/2855758/193728965-83168550-377c-4f29-8aac-46626de50460.png)

# Darwin 
`   0.00000000000 :trend:

  -0.01963754576 :K0:

   0.36583450104 :level:

  -2.24659293816,    0.19625410385,    1.01355077095 10

  -0.59679399143,    0.16664773771,    1.93053180169 3

  23.81338660204,    0.83159038559,   -2.18850922556-101

  -0.23642121209,    0.19255849647,   -0.52880629447 1`

![image](https://user-images.githubusercontent.com/2855758/193857165-11564827-69c8-410f-8079-5c8b8ec6e568.png)

12 high harmonics
![image](https://user-images.githubusercontent.com/2855758/193972315-b971f1a1-5725-4abf-a1dc-5933e48d9df1.png)

![image](https://user-images.githubusercontent.com/2855758/194061758-fa3eff0d-3c7d-4a4f-88a2-09a069da9332.png)

![image](https://user-images.githubusercontent.com/2855758/194085422-78e562ac-7547-4942-a971-0763a7daa6a0.png)

Tahiti
![image](https://user-images.githubusercontent.com/2855758/194213303-e12a0fe5-ee19-4974-a440-e7a4a379dbdd.png)

Darwin
![image](https://user-images.githubusercontent.com/2855758/194328931-407fcabb-d294-4ae1-ac16-9ae39cf7278e.png)

![image](https://user-images.githubusercontent.com/2855758/194333902-167b7fce-9456-4b90-b236-8794b5042cb5.png)

Tahiti
![image](https://user-images.githubusercontent.com/2855758/194337646-3b02d8ab-05e5-4e54-8ff4-394a82a12313.png)

![image](https://user-images.githubusercontent.com/2855758/194344707-5e03d385-fe03-4b45-bb20-f4dbef201472.png)

![image](https://user-images.githubusercontent.com/2855758/194358981-a4a2b3fb-1e61-49fb-8158-91016c22ab32.png)

Darwin
![image](https://user-images.githubusercontent.com/2855758/194359216-1bb25483-c775-4b74-8c87-e1bab364c78f.png)

Only 4 LTE 0.24, 23.8, 0.6, 2.2
![image](https://user-images.githubusercontent.com/2855758/194360365-cb4066f8-5688-4c4d-8e73-523150686125.png)

3 extra harmonics
![image](https://user-images.githubusercontent.com/2855758/194371796-21c09824-a4eb-4e22-a550-398af5dd2b25.png)

Tahiti (from Darwin)
![image](https://user-images.githubusercontent.com/2855758/194402357-b2ecda0d-9d6c-4df2-b2a9-c899bff43ed0.png)

Darwin (12 harmonics) stiff solution, very good, need to recover
![image](https://user-images.githubusercontent.com/2855758/194548221-5af3f1a7-16d0-4a3d-8ddd-f512e023e61e.png)

![image](https://user-images.githubusercontent.com/2855758/194567423-0fd2cd82-589d-4903-8ae1-b43e9e71faf9.png)

tried to recover, not as good
![image](https://user-images.githubusercontent.com/2855758/194631841-2ef1fc79-af74-4ecf-81bf-997cbf7e67af.png)

middle
![image](https://user-images.githubusercontent.com/2855758/194638747-90a6ced5-db90-44b4-9000-831d9c1af95c.png)

![image](https://user-images.githubusercontent.com/2855758/194679417-e15b3b46-3c53-468b-9a48-4c1bf4e75223.png)

Darwin tweet?
![image](https://user-images.githubusercontent.com/2855758/194783176-d60e4ba1-9b8b-4387-b867-c64be7bbd839.png)


Tahiti exclude w/trend  lower fit
![image](https://user-images.githubusercontent.com/2855758/194783230-b79064ec-2f63-4b9a-a396-dec0a91f48ec.png)

upper fit overcompensates the trend
![image](https://user-images.githubusercontent.com/2855758/194783341-55f91648-7b09-404e-bf4c-0be54e269ad2.png)


![image](https://user-images.githubusercontent.com/2855758/194791162-bdc815c4-3fd8-44a5-9b92-a1ac444de55b.png)

# Darwin

![image](https://user-images.githubusercontent.com/2855758/195609092-16189d6d-b38d-4a48-932c-6daad0b0d887.png)

