# **FINAL Working, Usable, and Installable Compact Set Up**
If running into odd problems and using errors, check [these](https://github.com/aniljp97/My-Daily-Rep-Counter/wiki/P2-FINAL-Working,-Usable,-and-Installable-Compact-Set-Up#quick-fixes) for a possible fix.

# Purpose
An electronic that can count the amount of reps done accurately on a door mounted pull-up bar. It is attached at the top of the door frame, the sensor directly under the frame to detect when a users head reaches over the bar. It will only count pull-ups for the day so it will reset reps counted to zero at 4am. It has a display to show the amount of reps made of that day showing at all times. 

Continued and improved from the P1 prototype with a breadboard, in this state of the project the prototype is made much more compact. The breadboard is removed from the setup and a Grove base shield is attached to the Arduino Uno. Most all wiring connections are now made with 4 pin Grove cables and a plastic container is used to properly hold and mount the modules and wiring.

This wiki's main purpose is to make this state of the prototype easily repeatable/recreateable with instructions and guiding of setup here.

# Materials
(each material text is also a link to purchase the material online)
* [Arduino Uno R3 ](https://www.robotshop.com/en/arduino-uno-rev3-smd.html)
* [I/O Grove Base Shield](https://www.robotshop.com/en/i-o-grove-base-shield-arduino.html)
* [Ultrasonic Sensor HC-SR04](https://www.robotshop.com/en/hc-sr04-ultrasonic-range-finder-tys.html)
* [4 Digit 7 Segment Display](https://www.newark.com/lumex/ldq-m3604ri/display-seven-segment-9-2mm-red/dp/77M0591?gclid=CjwKCAjwkJj6BRA-EiwA0ZVPVtFL59A0zVmt0MLpE29tAYmNawgBP26QkdqN6WY9h2VG_4y0m12sWRoCVV4QAvD_BwE&mckv=sgWX2yqi1_dc|pcrid|458805611931|plid||kword||match||slid||product|77M0591|pgrid|108734157353|ptaid|pla-904062948845|&CMP=KNC-GUSA-GEN-Shopping-NewStructure-Gen-Optoelectronics-Displays)
* [Grove - Universal 4 Pin Buckled 20cm Cable](https://www.robotshop.com/en/grove-4-pin-buckled-20cm-cable.html) (4 used)
* [Grove to 4 Pin 2.54 Female Jumper Wire](https://www.robotshop.com/en/grove-4-pin-female-jumper-wire.html) (4 used)
* [Clear 2-5/16" x 2-5/16" x 4-3/16" Container](https://www.amac1960.com/products/100c?variant=31339283523)
* [Industrial Strength Velcro](https://fastenation.com/velcro-brand-industrial-strength-on-a-roll/?sku=100K70519&campaign=10554885250&content=448659254077&keyword=&gclid=Cj0KCQjws536BRDTARIsANeUZ58R2dSNud9-TWDt5MBCw9wmtnGs_3Pz94IWVZJppP23fHze-4Taef8aAko-EALw_wcB) (about 1-1/4" x 2-/16" piece used)
* [Regular Velcro](https://fastenation.com/velcro-brand-adhesive-tape-on-a-roll/?sku=.50KVHLP&campaign=10554885250&content=448659254077&keyword=&gclid=Cj0KCQjws536BRDTARIsANeUZ5-VDnGJKMtJ77aZLmU8gmgxvDHqB8GgBfsavk0AcmKE32KseiMFFIkaArw_EALw_wcB) (3/8" x 2" piece, 7/8" x 1-3/4" piece, 1/8" x 1/2" piece used; sizes of pieces are estimation and not exact)
* Gorilla Super Glue Gel
* Electrical Tape
 
# Wiring
The entire wiring consists of 4 Grove Universal 4-Pin Buckled cables, 4 Grove to 4-Pin 2.54 Female Jumper Wire cables, and 4 male-to-male wires.
### Entire Basic Wiring Diagram: 
This is the connections being made between all 3 modules. Around the connections of the 4 Digit Display is what pins of the Arduino it is connected to.
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/entire%20wiring%20diagram.png)

### Entire Detailed Wiring Diagram:
This show a more accurate depiction of the actually wiring of the prototypes current state. The keys of the legend are defining specific types of wires ends. The gray rectangle indicating the wires within it are in a Grove 4-pin buckled cable end and a picture is there for identifying it. The black circles indicating a female connector end (these female ends are part of the Grove to 4 pin female jumper wire so the opposite end of them will have the Grove 4-pin buckled end). The short black lines indicating male connector ends. The small light green circles indicting a connection between 2 ends. **If copying wiring exactly with exact same types of wires, follow this carefully.**
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/entire%20wiring%20diagram%20with%20end%20indiction.png)

A picture of the entire wiring of above diagram:
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/entire%20set%20up%20connections.jpg)

### 4 Digit 7 Segment Display Grove Base Shield connections:
The 4 Digit Display takes up a large majority of the wiring and it quite clustered so here is a closer picture of its connections to the board.
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/4%20digit%20display%20connections.jpg)

# Container
A cheap clear plastic container bought from the Container Store at 2-5/16" wide (**Note the width of the box is the absolute minimum size that can fit the Arduino and I/O Shield, so do not purchase anything smaller**).  The lid is glued to a side of the main box towards the open end of the box, open side of the lid facing the box, and with half of the lid past the opening side of the box. Tape is wrapped tight around the lid and box to hold it together. The orientation is with the lid being the bottom and front of the full container.

Velcro is added to the box. A small 1/8" x 1/2" regular piece inside the box in the middle back is added to slightly hold the Arduino/Shield inside and a 7/8" x 1-3/4" regular piece is added to the middle bottom of the very front of the container on the lid to hold the ultrasonic sensor up. One more about 1-1/4" x 2-/16" piece of the industrial strength Velcro is add to the very top of the container and all the way to the front of the box to hold the entire setup to the top of the door frame.
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/made%20container.jpg)

# Code
To better understand the code in detail and why the changes below were made, refer to the [P1 Wiki Code Section](https://github.com/aniljp97/My-Daily-Rep-Counter/wiki/P1----First-Working-Prototype-with-Breadboard#code)
 
[See and compare P2 code changes from P1 code](https://github.com/aniljp97/My-Daily-Rep-Counter/commit/97e05ce00bf2995944103ce2c6d2468e8dc57115#)
### Global Definitions
The digit PWM pins were unchanged as they needed to be connected to PWM pins and there are only 5, including them, within the D pins. To fit properly on the I/O Base Shield and to avoid constant pin assignments changes within the code, a few of the display's pin were moved to Analog pins. 

The ultrasonic sensors pins were moved to allow it to be easily connected to the base shield via Grove cable. The minimum max distance for the ultrasonic sensor without affecting consistent good reads was found to be 43cm. 

The justAddedDelayCurr variable was removed as the method for delaying between reps has changed as seen in the [loop](https://github.com/aniljp97/My-Daily-Rep-Counter/wiki/P2-FINAL-Working%2C-Usable%2C-and-Installable-Compact-Set-Up/_edit#loop) of the code. The betweenRepDelayTime variable no longer defines an amount of loops, but milliseconds.
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/global%20code%20changes.png)

### Setup  
No changes were made.

### Loop
Get the distance from the ultrasonic sensor using the ping() method instead of the ping_cm() to avoid unnecessary conversion and make finding distance as quick as possible. 

The logic of a loop delay for delaying between rep is replaced with a variable defining the millis() method which defines the amount of milliseconds that has passed since the code has been uploaded. A global variable prevTime is added to hold the time (in milliseconds) when the last rep was attempted. While a rep is not being attempted, it checks if more than the set delay-between-rep-time has passed (in this case 0.5 seconds).  If it has, justAdded can be set to false and allow for more reps. This logic for between-rep-delay is better as it is more consistent as it doesn't rely on the loop to be going through at a consistent speed constantly by relying on real time. Also now if a rep is attempted too fast (within 0.5 seconds), it will reset the delay so that the full rep delay (0.5 seconds) must now pass since that last attempt.
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/loop%20code%20changes.png)

### Display Methods
No changes made.

# Installation
Insert the Arduino/Base Shield into the box resting on the bottom of with the power input facing out. For the RTC, wrap any extra wire and the module together a shove it into the lid of container so it is comfortably sitting inside that compartment. Any extra wire from the other modules can also be shoved into the same compartment. Have all the wire exit the box to one side away from the power input so it will be easy to plug and unplug. Attach the ultrasonic sensor to the Velcro in the very front of the container with its wiring wrapping around one side. Attach a about 3/8" x 2" piece of regular Velcro to the top of the Digit Display. It should look something like this:
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/entire%20set%20up%20compact.jpg)

Attach the industrial strength 1-1/4" x 2-/16" piece of Velcro to the top of the door frame on the back flat part of it (the back part of the door frame as you don't want the sensor too close). Line it up with your pull-up bar and make sure it is centered right in front of your head at the top of the motion of a rep. Plug in the power to the Arduino and make sure everything has power and the digit display is showing 0 smoothly. Attach it to the Velcro just added. Slightly shift it left and right against the Velcro to give it a stronger hold.

Now bend the Digit Display and its wires to its most natural position against the top door frame. If it is too far in front of the frame, shove more of its wires into the lid compartment.  Attach a matching regular piece of Velcro to the top door frame under Digit Display in its most natural position. Attach the display to it and the display should be directly front facing and visible.
The door frame Velcro placement should look something like this:
![](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P2/Images/velcro%20placement%20on%20door%20frame.jpg)

[Video of installed and complete set up](https://www.youtube.com/watch?v=f9utasWMcWI)

Congrats! Nothing else needs to be done. If ever its wanted to manually reset the rep count to 0, just unplug it from power and plug it back in and it should display 0. Other than that, there should be no reason to mess with it. 

[POV of installed, complete set up in use](https://www.youtube.com/watch?v=ZEm96FG8lHE)

# Quick Fixes
For best ultrasonic sensor reads, have the left eye (R) 
pointing directly at the center of head.

Make sure the computer that is uploading the code is set to the correct time.

Keep the printTime() method used for printing the RTC time to Serial commented as it may noticably slow down the time through the loop.

The I/O Base Shield can be set to 3V or 5V. Make sure it is set to 5V.

When the Ultrasonic sensor is reading over its max range (around 400cm), sometimes it takes a while for it to get that signal back. Therefore, sometimes the first rep done after not attempting any for a decent amount of time may take the sensor a while longer than usual to read.

# Conclusion
### Project State
Works great and perfect so far. Fully usable and no maintenance needed. Exceeded expectations for compactness. 

### Next Steps
Could be made more portable by having less total wiring and/or having a larger container. Note: with a second lid, could fully close the container while holding all materials in the box and lid compartment. Going to keep note of long-term stability and continue testing.  Fix lagging first rep reads.