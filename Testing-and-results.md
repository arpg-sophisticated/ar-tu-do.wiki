As the simulation works perfectly after a few months, we planned to start real testing in April 2020. Unfortunately this hasn't worked (you all know why ...). After a few months we found a way to do the tests anyway by only one person stays at the testing site and the others join via VPN. Additionally we get access to a conferencing system. **We would like to take this opportunity to thank all those who have supported us.** And personally: It feels a little bit like real Formula 1 when you stand aside the track, watching the car and give commands like 'Faster ... slower ... turn harder ... gooooood .... what the ....' to you teammates :)

<img src="images/bbb.png" width="1000"/>

We tested the software and setup on a small track with approx. 8x6 meters size. We calculated, that the car can reach about 7 m/s without loosing grip (this is just a very theoretical calculation as it dont pays respect to some factors, e.g. aerodynamics).

<img src="images/track-gen.png" width="1000"/>
<img src="images/track1.jpg" width="1000"/>
<img src="images/track2.jpg" width="1000"/>

During testing we raised the number of parameters that can be adjusted at runtime drastically. In the beginning we started with nearly random values ('Whats happens if I set this to ....). Later, we found the most important ones, analyzed the effects, calculated scores for a set of values and documented that. 

<img src="images/testing.png" width="1000"/>

We placed some working ones from our test sessions in the ```rqt``` directory of the project. Additionally you'll get some more configurations and information how good they were from the file ```rqt-results.ods``` in the ```doc``` directory.

Our final algorithms is ```wallfollowing5``` and we made some tests against the old ```wallfollowing2``` (The WF2 was also tweaked during tests with RQT-Reconfigure, but we didn't document that). 

Before we started the onsite tests, we did some simulations. The results below and the output from Gazebo showed, that WF5 is about 10% faster on the same simulated track:

Recorded values of simulation:
<img src="images/sim-wf2-wf5.png" width="1000"/>

Simulation output of WF2:
```
[INFO] [1594275688.339832, 1.408000]: Lap started (forward)
[INFO] [1594275693.031251, 3.811000]: checkpoint 1: 0:02.40
[INFO] [1594275711.284091, 13.218000]: checkpoint 2: 0:09.40
[INFO] [1594275724.320607, 19.940000]: checkpoint 3: 0:06.72
[INFO] [1594275729.237887, 22.771000]: checkpoint 4: 0:02.83
[INFO] [1594275729.240530, 22.773000]: Lap 1 (forward): 0:21.36
[INFO] [1594275729.242574, 22.776000]: Lap started (forward)
[INFO] [1594275732.666778, 24.757000]: checkpoint 1: 0:01.97
[INFO] [1594275749.091612, 34.142000]: checkpoint 2: 0:09.38
[INFO] [1594275760.896521, 40.919000]: checkpoint 3: 0:06.77
[INFO] [1594275765.791091, 43.747000]: checkpoint 4: 0:02.82
[INFO] [1594275765.792959, 43.749000]: Lap 2 (forward): 0:20.96, average: 0:21.16
[INFO] [1594275765.794991, 43.751000]: Lap started (forward)
[INFO] [1594275769.351884, 45.738000]: checkpoint 1: 0:01.98
[INFO] [1594275786.110364, 55.181000]: checkpoint 2: 0:09.44
[INFO] [1594275797.881617, 61.935000]: checkpoint 3: 0:06.75
[INFO] [1594275802.833039, 64.760000]: checkpoint 4: 0:02.82
[INFO] [1594275802.834389, 64.760000]: Lap 3 (forward): 0:21.00, average: 0:21.11
[INFO] [1594275802.835826, 64.761000]: Lap started (forward)
[INFO] [1594275806.365393, 66.734000]: checkpoint 1: 0:01.97
[INFO] [1594275822.729082, 76.054000]: checkpoint 2: 0:09.32
[INFO] [1594275834.549577, 82.748000]: checkpoint 3: 0:06.69
[INFO] [1594275839.539381, 85.576000]: checkpoint 4: 0:02.82
[INFO] [1594275839.540992, 85.577000]: Lap 4 (forward): 0:20.81, average: 0:21.03
[INFO] [1594275839.542454, 85.577000]: Lap started (forward)
[INFO] [1594275843.033611, 87.568000]: checkpoint 1: 0:01.99
[INFO] [1594275859.668462, 96.944000]: checkpoint 2: 0:09.37
[INFO] [1594275871.503131, 103.676000]: checkpoint 3: 0:06.73
[INFO] [1594275876.571969, 106.493000]: checkpoint 4: 0:02.81
[INFO] [1594275876.573176, 106.493000]: Lap 5 (forward): 0:20.91, average: 0:21.01
[INFO] [1594275876.574710, 106.494000]: Lap started (forward)
[INFO] [1594275880.065581, 108.443000]: checkpoint 1: 0:01.94
[INFO] [1594275896.840811, 117.825000]: checkpoint 2: 0:09.38
[INFO] [1594275908.608456, 124.524000]: checkpoint 3: 0:06.69
[INFO] [1594275913.415425, 127.343000]: checkpoint 4: 0:02.81
[INFO] [1594275913.417652, 127.345000]: Lap 6 (forward): 0:20.85, average: 0:20.98
[INFO] [1594275913.421395, 127.348000]: Lap started (forward)
[INFO] [1594275916.830016, 129.283000]: checkpoint 1: 0:01.93
[INFO] [1594275932.895731, 138.686000]: checkpoint 2: 0:09.40
[INFO] [1594275944.461135, 145.414000]: checkpoint 3: 0:06.72
[INFO] [1594275949.242562, 148.242000]: checkpoint 4: 0:02.82
[INFO] [1594275949.244600, 148.244000]: Lap 7 (forward): 0:20.89, average: 0:20.97
[INFO] [1594275949.247095, 148.246000]: Lap started (forward)
[INFO] [1594275952.668954, 150.208000]: checkpoint 1: 0:01.96
[INFO] [1594275969.147993, 159.661000]: checkpoint 2: 0:09.45
[INFO] [1594275980.600210, 166.377000]: checkpoint 3: 0:06.71
[INFO] [1594275985.448368, 169.206000]: checkpoint 4: 0:02.82
[INFO] [1594275985.449788, 169.210000]: Lap 8 (forward): 0:20.96, average: 0:20.97
[INFO] [1594275985.451282, 169.210000]: Lap started (forward)
[INFO] [1594275988.797023, 171.164000]: checkpoint 1: 0:01.95
[INFO] [1594276004.885730, 180.486000]: checkpoint 2: 0:09.32
[INFO] [1594276016.829573, 187.227000]: checkpoint 3: 0:06.74
[INFO] [1594276021.943607, 190.054000]: checkpoint 4: 0:02.82
[INFO] [1594276021.946351, 190.054000]: Lap 9 (forward): 0:20.84, average: 0:20.95
[INFO] [1594276021.947603, 190.054000]: Lap started (forward)
[INFO] [1594276025.394732, 192.001000]: checkpoint 1: 0:01.94
[INFO] [1594276042.256715, 201.402000]: checkpoint 2: 0:09.40
[INFO] [1594276054.256338, 208.138000]: checkpoint 3: 0:06.73
[INFO] [1594276059.410061, 210.992000]: checkpoint 4: 0:02.85
[INFO] [1594276059.413453, 210.994000]: Lap 10 (forward): 0:20.93, average: 0:20.95
```

Simulation output of WF5:
```
[INFO] [1594276201.728719, 1.415000]: Lap started (forward)
[INFO] [1594276205.651049, 3.473000]: checkpoint 1: 0:02.05
[INFO] [1594276221.775289, 11.958000]: checkpoint 2: 0:08.48
[INFO] [1594276233.513909, 18.068000]: checkpoint 3: 0:06.11
[INFO] [1594276238.744662, 20.734000]: checkpoint 4: 0:02.66
[INFO] [1594276238.746920, 20.734000]: Lap 1 (forward): 0:19.31
[INFO] [1594276238.748979, 20.734000]: Lap started (forward)
[INFO] [1594276242.353552, 22.561000]: checkpoint 1: 0:01.82
[INFO] [1594276258.715299, 30.943000]: checkpoint 2: 0:08.38
[INFO] [1594276270.692168, 37.055000]: checkpoint 3: 0:06.11
[INFO] [1594276275.952788, 39.724000]: checkpoint 4: 0:02.66
[INFO] [1594276275.954303, 39.725000]: Lap 2 (forward): 0:18.98, average: 0:19.15
[INFO] [1594276275.955854, 39.725000]: Lap started (forward)
[INFO] [1594276279.539232, 41.576000]: checkpoint 1: 0:01.85
[INFO] [1594276295.842257, 49.884000]: checkpoint 2: 0:08.30
[INFO] [1594276307.806666, 55.975000]: checkpoint 3: 0:06.09
[INFO] [1594276313.056283, 58.615000]: checkpoint 4: 0:02.64
[INFO] [1594276313.057639, 58.615000]: Lap 3 (forward): 0:18.89, average: 0:19.06
[INFO] [1594276313.058706, 58.615000]: Lap started (forward)
[INFO] [1594276316.741960, 60.463000]: checkpoint 1: 0:01.84
[INFO] [1594276332.991634, 68.704000]: checkpoint 2: 0:08.24
[INFO] [1594276345.160971, 74.849000]: checkpoint 3: 0:06.14
[INFO] [1594276350.342109, 77.481000]: checkpoint 4: 0:02.63
[INFO] [1594276350.343564, 77.483000]: Lap 4 (forward): 0:18.86, average: 0:19.01
[INFO] [1594276350.344833, 77.483000]: Lap started (forward)
[INFO] [1594276353.937778, 79.312000]: checkpoint 1: 0:01.82
[INFO] [1594276370.294769, 87.545000]: checkpoint 2: 0:08.23
[INFO] [1594276382.279478, 93.650000]: checkpoint 3: 0:06.10
[INFO] [1594276387.715611, 96.323000]: checkpoint 4: 0:02.67
[INFO] [1594276387.717108, 96.324000]: Lap 5 (forward): 0:18.83, average: 0:18.98
[INFO] [1594276387.718476, 96.324000]: Lap started (forward)
[INFO] [1594276391.416127, 98.166000]: checkpoint 1: 0:01.84
[INFO] [1594276408.218428, 106.626000]: checkpoint 2: 0:08.46
[INFO] [1594276420.288351, 112.759000]: checkpoint 3: 0:06.13
[INFO] [1594276425.406168, 115.365000]: checkpoint 4: 0:02.60
[INFO] [1594276425.407753, 115.366000]: Lap 6 (forward): 0:19.04, average: 0:18.99
[INFO] [1594276425.409301, 115.366000]: Lap started (forward)
[INFO] [1594276429.050460, 117.215000]: checkpoint 1: 0:01.84
[INFO] [1594276445.970334, 125.731000]: checkpoint 2: 0:08.51
[INFO] [1594276458.072095, 131.855000]: checkpoint 3: 0:06.12
[INFO] [1594276463.240980, 134.481000]: checkpoint 4: 0:02.62
[INFO] [1594276463.242250, 134.481000]: Lap 7 (forward): 0:19.11, average: 0:19.00
[INFO] [1594276463.243424, 134.482000]: Lap started (forward)
[INFO] [1594276466.961756, 136.333000]: checkpoint 1: 0:01.85
[INFO] [1594276483.286419, 144.611000]: checkpoint 2: 0:08.27
[INFO] [1594276495.376609, 150.733000]: checkpoint 3: 0:06.12
[INFO] [1594276500.638451, 153.384000]: checkpoint 4: 0:02.65
[INFO] [1594276500.640842, 153.384000]: Lap 8 (forward): 0:18.90, average: 0:18.99
[INFO] [1594276500.642395, 153.386000]: Lap started (forward)
[INFO] [1594276504.453956, 155.287000]: checkpoint 1: 0:01.90
[INFO] [1594276521.049000, 163.691000]: checkpoint 2: 0:08.40
[INFO] [1594276533.067575, 169.809000]: checkpoint 3: 0:06.11
[INFO] [1594276538.372801, 172.476000]: checkpoint 4: 0:02.66
[INFO] [1594276538.374168, 172.476000]: Lap 9 (forward): 0:19.08, average: 0:19.00
[INFO] [1594276538.378908, 172.476000]: Lap started (forward)
[INFO] [1594276542.165386, 174.359000]: checkpoint 1: 0:01.88
[INFO] [1594276558.637512, 182.711000]: checkpoint 2: 0:08.35
[INFO] [1594276570.855729, 188.801000]: checkpoint 3: 0:06.08
[INFO] [1594276576.177622, 191.471000]: checkpoint 4: 0:02.67
[INFO] [1594276576.179836, 191.472000]: Lap 10 (forward): 0:18.99, average: 0:19.00
```

When testing on the track, we observed that the car doesn't drive as fast as the telemetry states. We discovered that the factor for calculating the correct speed was 20, but should be 48 (Both values are on the website of the manufacturer, just have a look at [[ Speed in Gazebo an reality ]] if you're interested). After fixing this and some other minor issues, we got the following results:

Only current speed:
<img src="images/real-wf2-wf5-results1.png" width="1000"/>

Current speed and maximum speed calculated by algorithms:
<img src="images/real-wf2-wf5-results2.png" width="1000"/>

Results:
- WF2 has top speed of 3.15 m/s and average of 2.70 m/s
- WF5 has top speed of 6.20 m/s and average of 3.60 m/s
- The plan of the track shows, that the theoretical maximum is 7.00 m/s - therefore 6.20 m/s is near to the limit
- The speed on WF5 is very close to the maximum allowed by the algotithm (and seems to be more realistic)

The tests were done without obstacles as WF2 will fail. We tested WF5 with obstacles only up to 4.25 m/s by security reasons (we don't want to crash the car ... it's scary how fast this is, when you stand next to it).

Mission accomplished :)