Below, you can see a simple circuit with which I tested how to successfully connect my crocheted stretch sensor with the microcontroller. 

<p style="text-align:center;"><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/sensorAndLilypadOnly.jpeg" alt="A representation of the circuit for the prototype consisting of the stretch sensor and the microcontroller only." width="600" height="450" class="img-responsive atto_image_button_middle"><br></p>

To do so, connect one end of the conductive thread to the power source and another one to an analog input. Connect an additional thread (or yarn) T1 to this connection (e.g., with the help of a simple but tight knot). T1 will be used as a voltage divider that is hence connected to a resistor of 150 Ohm (again, you can use a simple but tight knot around one end of the resistor that was deformed into a loop). A further thread connects the other end of the resistor to the microcontroller's ground. This completes our first physical circuit.

In an experiment, we want to check whether we can indeed measure a steady change in resistance when stretching the sensor.
For that purpose, we upload [this](https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Arduino%20Code/sensorAndLilypadOnly/sensorAndLilypadOnly.ino) code to our microcontroller and plot the outputs. 

The first of the two videos below shows how the values change immediately when stretching the sensor.&nbsp;</p><p>The second video is a screen record of the experiment which gives a closer insight on the development of the measured values (but I am still sorry for the bad image/video resolution).</p><p>&nbsp;</p><video width="500" controls="" muted=""><source src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Videos/Prototype.mp4">https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Videos/Prototype.mp4</video>&nbsp;<br><p><br></p><p><br></p><p><br></p><p>&nbsp;</p><video width="600" controls="" muted=""><source src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Videos/screenSensorAndLilypadOnly.mp4">https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Videos/screenSensorAndLilypadOnly.mp4</video>&nbsp;<br><p><span style="color:rgb(4,49,180);font-family:inherit;font-size:24px;font-weight:700;"><br></span></p><p>As we can see in the experiment above, the sensor needs some seconds to get back to the inital unstretched measured value. As it needs some time to fully regenerate from stretching, I should probably incorporate some error tolerance in the final program w.r.t. the comparison to the reference value (e.g. an error tolerance of +-5%). This should give a bit&nbsp; more stability to the decision when the arm is overstretched. Nevertheless, I am satisfied with the experimental results and I think I found a good way to construct a reliable stretch sensor. Now, the next step will be the construction of the vibe module and its incorporation in the circuit.</p><p><i><br>In the following, the progress of the new week is described.</i><br></p>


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