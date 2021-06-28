In contrast to our initial prototype design (see [here](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Concept)), I decided to add some visual output on top of the vibrotactile feedback. The reason for that is that during the final tests of the prototype, I found that the vibrotactile feedback is very weak (and cannot be nicely presented in a demo video).
 
With that in mind, we can subdivide the circuit into three main parts: one for the LED, one for the stretch sensor, and one for the vibration module.
You can download the associated Fritzing file [here](https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Fritzing/prototypeCircuit.fzz). Let's recap the circuit:
* In [this](http://www.learningaboutelectronics.com/Articles/Vibration-motor-circuit.phpa) resource, it is carefully explained how a circuit containing a vibration module should be constructed and why a diode and a capacitor may be needed. 
* To incorporate the stretch sensor into the circuit, we must be aware that the sensor gives us a variable resistance resulting in a variable voltage divider. To connect the sensor successfully to the microcontroller, connect one end to the power source and the other end to an analog input. Next, connect an additional wire T1 to this connection. T1 will be used as the voltage divider that, hence, must be connected to a resistor of 150 Ohm. The other resistor's end is connected to the ground. (If you read through the last pages carefully, this part should have felt familiar to you :-) ).
* To connect the LED, we must add a resistor in between the digital pin and the LED's anode. With that, we ensure to protect it from inappropriate voltage. The cathode is connected to the ground.

To realize the Fritzing circuit (finally!), first sketch the circuit on your sleeve. This might look as depicted below. (But be careful! If possible, use an erasable textile pen for the sketch.)

<p><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/sleevePredrawing.PNG" style="width:25%; height:auto;"></p>

Then, sew the stretch sensor in its intended position. Sew the non-elastic ends of the sensor tightly at the designated locations and the elastic part a bit more loosely on the space in between. Next, add the microcontroller, the vibe module, and the LED. Afterward, place the resistors, diode, capacitor, and transistor on their positions and stitch their metallic ends through the fabric such that they stick to their position.
Sew (or stitch) the conductive yarn according to your sketch on the **stretched** arm sleeve. Attention: It is crucial to stretch the sleeve while sewing as the conductive yarn itself is not elastic and could otherwise tear while wearing!

To connect two yarns' ends, just knot one end around the other one and make sure that this knot is tight. This already suffices for a working connection. On locations where several yarns cross each other (which might be inevitable), make sure to insulate those points, e. g., by using Sugru or carefully adding some hot glue (which is insulating as well). Ensure that there is no crossing left unisolated. 

To connect the conductive yarn to the electrical components such as resistors or the transistor, deform their small metallic pins into little loops around which you can easily knot the yarn. As the LilyPad already offers tiny holes for their I/O pins, you can easily wrap the yarns through the intended holes several times to establish a connection. Again, make sure that these connections are tight. You may fix all those connections again by carefully applying hot glue. A detailed close-up is shown below.

<p><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/hotGlueIsolation.PNG" style="width:50%; height:auto;"></p>

The resulting prototype is depicted below.

<p><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/completePrototype.PNG" style="width:50%; height: auto;"></p>
 
Next, let's consider the code of the prototype. For that, we need to find a threshold to which we can compare our sensor measurements in order to identify critical stretchings. I propose to add an initial calibration phase to the system that starts when powering the wearable. The calibration phase begins with a double vibration signaling that the user might now adjust their arm such that it is fully stretched but not yet overstretched. Simultaneously to the vibration, the LED blinks. After a five seconds time frame in which the user could adjust their elbow as desired, we measure the stretch value. This value is used as the reference value to which all further measurements are compared. There is again a double vibration and LED blinking signaling the end of the calibration phase. From that point in time, the microcontroller measures the sensor's value once in a second. If the measurement is smaller than the initially set reference value, the vibration motor vibrates until a subsequent measurement finally exceeds the reference again. In the code, I decided to add an error tolerance of +-10% to the reference value as the measurements may not always be completely accurate and slightly fluctuate around the baseline. Now, upload [this](https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Arduino%20Code/finalPrototype/finalPrototype.ino) code to your prototype and voilà!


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