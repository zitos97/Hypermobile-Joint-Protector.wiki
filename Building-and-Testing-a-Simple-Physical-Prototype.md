Below, you can see a simple circuit with which I tested how to successfully connect my crocheted stretch sensor with the microcontroller. 

<p style="text-align:center;"><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/sensorAndLilypadOnly.jpeg" alt="A representation of the circuit for the prototype consisting of the stretch sensor and the microcontroller only." width="600" height="450" class="img-responsive atto_image_button_middle"><br></p>

To do so, connect one end of the conductive thread to the power source and another one to an analog input. Connect an additional thread (or yarn) T1 to this connection (e.g., with the help of a simple but tight knot). T1 will be used as a voltage divider that is hence connected to a resistor of 150 Ohm (again, you can use a simple but tight knot around one end of the resistor that was deformed into a loop). A further thread connects the other end of the resistor to the microcontroller's ground. This completes our first physical circuit.

In an experiment, we want to check whether we can indeed measure a steady change in resistance when stretching the sensor.
For that purpose, we upload [this](https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Arduino%20Code/sensorAndLilypadOnly/sensorAndLilypadOnly.ino) code to our microcontroller and plot the outputs. 

[This](https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Videos/Prototype.mp4) video demonstrates how the values successfully evolved when the sensor is stretched.
But we can also observe that the sensor needs some seconds to get back to its initial (unstretched) state. Since the measured values regenerate accordingly slowly and might alternate around the initial baseline, I will incorporate some error tolerance (+-10%) associated with the calibrated threshold in the final program. This should stabilize the identification of overstretchings. 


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