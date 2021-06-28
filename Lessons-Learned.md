### ... or: Things I wish I would have known earlier.

<ul><li style="text-align:left;">
The incorporation of the vibration motor was not as easy as initially thought. The major reason for this were the voltage spikes that such a motor might generally produce. Since those spikes might damage the microcontroller, we should try to prevent them with the help of a transistor, diode, and a capacitor. </li>
<li style="text-align:left;">Based on the point above, I discovered that there is actually a large variety of transistor types. We not only differentiate between NPN and PNP transistors but between many different specific models, as well. Some of those models slightly differ in their functionality ( different voltages of the collector-emitter, collector-base, emitter-base, the collector current, the transition frequency, ...), some are just equivalent, and other ones are outdated. As the recommended transistor model for this project turned out to be difficult to acquire (2N2222 Bipolar Transistor), I needed to dive into the transistor jungle in order to find a suitable replacement. (The good news is: There is a fully complementary PNP transistor (2N2907).) </li>
<li style="text-align:left;">As I was new to crocheting, I was surprised by the various ways of how such a stretch sensors can be produced. Finding a suitable method for me was more time-consuming than expected.</li>
<li style="text-align:left;">To build a working sensor, it is important to test your material before using it. This might sound trivial to you but when I first incorporated a conductive yarn into my sensor base, I was wondering why the experiment did not work. It took some time until I found out that the problem was not the idea itself but rather the used yarn that did not show any conductive properties.</li>
<li style="text-align:left;">We must not only ensure that the incorporated conductive yarn suits the project, but it should also not tear whilst crocheting. Additionally, I also found that one of my elastic yarns tears up easily during crocheting which is very unpleasant since I had to start over and over again. So be wise and select your material carefully!</li>
<li style="text-align:left;">Another important thing to consider is the correct use of the multimeter. During some of my experiments, I was wondering why the measurements are fluctuating although I was not touching the sensor (see [this](https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Videos/misusedMultimeter.mp4) video). One reason for that may be the low quality of the multimeter. Another problem source could be eliminated by having a closer look at the alligator clips I used to connect the multimeter to the sensor. When clipping the alligator clips onto the conductive yarn, the yarn must be wrapped tightly around the clip's hollow. If not wrapped tight enough or if the upper and lower part of the clips do not fit perfectly on each other, it results in some loose connections. Consequently, you have to deal with unreliable experimental outcomes.</li></ul>

Overview:

0. [Home](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki)
1. [Background](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Background)
2. [Concept](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Concept)
3. [List of Materials](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/List-of-Materials)
4. [Material Experiments](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Material-Experiments)
5. [A First Simple Tinkercad Prototype](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/A-First-Simplified-Tinkercad-Prototype)
6. [Crocheting the Stretch Sensor](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Crocheting-the-Stretch-Sensor)
7. [Building and Testing a Simple Physical Prototype](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Building-and-Testing-a-Simple-Physical-Prototype)
8. [Constructing the Vibration Module](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Constructing-the-Vibration-Module)
9. [Putting It All Together: Construction of the Interactive Sleeve](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Putting-It-All-Together:-Construction-of-the-Interactive-Sleeve)
10. [Lessons Learned](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Lessons-Learned)