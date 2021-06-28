<h3 style="color:rgb(51,51,51);font-family:'Helvetica Neue', Helvetica, Arial, sans-serif;"><span style="color:#0431B4;"> Project Concept</span></h3>
The Hypermobile Joint Protection Assistant is a low-fi prototype of a wearable designed to support people suffering from hypermobility as well as artists and athletes that are naturally endangered of overstretched joints. The design of the wearable is chosen such that it does not affect the overall mobility, but notifies the wearer when detecting critical stretchings by triggering vibrotactile and visual feedback. Consequently, the user can fix their posture appropriately. If no overstretching is detected, the wearable is just nothing else than a usual arm sleeve. 
The main idea is illustrated below:

<p style="text-align:center;"><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/ConceptMotivation.png" alt="A motivation towards the need and use of a joint protection assistant." width="50%" height="auto"><br></p>


Let's now take a more technical viewpoint: We will base the identification of elbow overstretchings on steady measurements of a stretch sensor that is integrated on the ventral side of the sleeve. A microcontroller processes these sensor measurements and triggers the actuators iff the measured values drop below an initially determined threshold (more details on how to determine this value will be given in a later section). As soon as the user adjusts their posture appropriately, the measurements are expected to exceed this threshold again which will cause the microcontroller to stop the feedback. In turn, the microcontroller is required to periodically take and interpret the current state of the stretch sensor. 

We propose a possible design for the _Hypermobile Joint Protector_ including its main technical elements with the illustrations depicted below. Throughout the implementation of this project, we will stick to this main design concept. I suggest integrating the stretch sensor as well as the actuators in an arm sleeve that is elastic and sticks tight to the body. Such arm sleeves maintain the joint's overall mobility and will enable to user to perceive the feedback. (Note: To date, the vibrotactile feedback of my low-fi prototype is still hardly perceivable. Some further improvements must be carried out.)
<p style="text-align:center;"><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/ConceptLateral.png" alt="A lateral view on the design of the joint protection assistant." width="550" height="533" class="img-responsive atto_image_button_middle"><br></p>

<p style="text-align:center;"><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/ConceptDorsal.png" alt="A dorsal view on the design of the joint protection assistant." width="600" height="369" class="img-responsive atto_image_button_text-bottom"><br></p>

<p style="text-align:center;"><img src="https://github.com/zitos97/Hypermobile-Joint-Protector/blob/master/Media/Photos/ConceptVentral.png" alt="A ventral view on the design of the joint protection assistant." width="350" height="494" class="img-responsive atto_image_button_text-bottom"><br></p>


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