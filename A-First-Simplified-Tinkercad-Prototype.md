Before implementing your hardware, it might make sense to plan and test your circuit beforehand, e.g., by using tools such as Fritzing and Tinkercad.

The following Tinkercad prototype consists of a simplified hardware circuit on which I can build when constructing the physical prototype. As Tinkercad does not offer a stretching sensor, I replaced it with a potentiometer (in its spirit, its similar to our stretch sensor). The proposed simplified circuit looks as follows:
<p style="text-align:center;"><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/TinkercadPrototypeCircuit.png" alt="A first prototype for the Joint Protection Assistant in Tinkercad. The stretch sensor is replaced by a potentiometer." width="50%" height="auto" class="img-responsive atto_image_button_middle"><br></p>

The NPN transistor that is used in the circuit above (the component inscribed with 'N') serves as a switch/control to power on the vibration module if its base (middle) pin gets the corresponding impulse from the digital pin 3. This impulse is controlled by the microcontroller. The collector of the transistor (left side) is connected to the positive power supply of our microcontroller. The emitter (right-hand-side pin of the transistor) is connected to the vibration module such that the motor gets powered on via the emitter if the base pin of the transistor is supplied with power via digital pin 3. Consequently, the second (remaining) pin of the vibration motor must be connected to the ground.

The following video demonstrates the working principle of the prototype. Note that the first double vibration that can be observed at the beginning of the video signals that we may now adjust the potentiometer such that we can use the chosen value as a reference value to which all further measurements will be compared. After a five seconds time frame in which we could determine our reference value, there is again a double vibration signaling the end of the initialization/calibration phase. After that, we may change the potentiometer measurements as we wish. Once in a second, the microcontroller measures its state. If the measurement exceeds the initially set reference value, the vibration motor is triggered until a next measurement falls back below the reference value.
<p style="text-align:center;">&nbsp;&nbsp;&nbsp;</p><video width="800" controls="" loop="" muted=""><source src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/TinkercadPrototypDemo.mp4">https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/TinkercadPrototypDemo.mp4</video>

The code for this prototype can be found <a href="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Arduino%20Code/tinkercadPrototype/tinkercadPrototype.ino">here</a>&nbsp;(.ino file).


Overview:

0. [Home](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki)
1. [Background](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Background)
2. [Concept](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Concept)
3. [List of Materials](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/List-of-Materials)
4. [Material Experiments](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Material-Experiments)
5. [A First Simple Tinkercad Prototype](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/A-First-Simplified-Tinkercad-Prototype)
6. [Crocheting the Stretch Sensor](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Crocheting-the-Stretch-Sensor)
7. [Building and Testing a Simple Physical Prototype](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Building-and-Testing-a-Simple-Physical-Prototype)
8. [Constructing the Vibe Module](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Constructing-the-Vibe-Module)
9. [Putting It All Together: Construction of the Interactive Sleeve](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Putting-It-All-Together:-Construction-of-the-Interactive-Sleeve)
10. [Lessons Learned](https://github.com/zitos97/Hypermobile-Joint-Protector/wiki/Lessons-Learned)

