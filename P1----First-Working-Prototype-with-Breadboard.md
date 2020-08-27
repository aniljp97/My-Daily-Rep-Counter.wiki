# Purpose
An electronic that can count the amount of reps done accurately on a door mounted pull-up bar. It would hang at the top of the door frame, the sensor directly under the frame to detect when a users head reaches over the bar. It will only count pull-ups for the day so it will need to reset reps counted during the middle of night/morning. It will have a display to show the amount of reps made of that day showing at all times.  

# Materials
* Arduino Uno
* 3 modules: HC-SR04 Ultrasonic Sensor (for rep detection), 4-Digit 7-Segment Display (for rep amount display), RTC-DS1307 (for keeping time to know when to reset reps).
* Male-to-male wires (19+)
* CR-1216 lithium cell battery (for RTC so even when unplugged it is still keeping time)
* Breadboard

# Wiring
### Ultrasonic Sensor:
Note: In complete construction of all module wiring together, Trig and Echo are connected to pins 12 and 13, respectively. (NOT 11 and 12).
![Ultrasonic sensor wiring diagram](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/Ultrasonic%20Sensor%20wiring%20diagram.png)

### 4-Digit 7-Segment Display:
![4-digit 7-segment display wiring diagram](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/4%20Digit%207-Segment%20Display%20wiring%20diagram.png)

### Real Time Clock:
![RTC wiring diagram](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/RTC%20module%20wiring%20diagram.jpg)

### Entire Wiring:
![Entire wiring image](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/entire%20wiring%20set%20up.jpg)

# Code

<video src="https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Videos/Source%20Code%20Walk-through.mp4" poster="https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/entire%20wiring%20set%20up.jpg" width="320" height="200" controls preload></video>

[Code Video Run-through](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Videos/Source%20Code%20Walk-through.mp4)
### Global Definitions
Pins are set up for the ultrasonic sensor and digit display. Note that the digit1 variable is PWM connection for the right-most digit, digit2 the second to the far right, digit3 the second to the far left, and digit4 the left-most digit. 

The maxDistance variable defines how far the ultrasonic sensor will look in centimeters. We keep track of the number of reps and the ever changing distance read by the ultrasonic sensor.

The RTC uses the JeeLab's RTC library [RTClib](http://github.com/adafruit/RTClib) to create the RTC_DS1307 object that will keep time. The ultrasonic sensor uses the very simple to use [NewPing Library](https://bitbucket.org/teckel12/arduino-new-ping/get/master.zip)
![Code1](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/global%20def%20code%20SC.png)

### Setup
Serial is set at 9600 baud.
The only pins needed for setup at this point are all of the digit display's. We begin and set the time for the RTC using .begin() and .adjust() RTC_DS1307 methods. Note the .adjust() method is setting the current time on the RTC to the time set in the computer the code is being uploaded from at the time of compile.  

**Make sure the computer that is uploading the code is set to the correct time.**
![Code2](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/setup%20code%20SC.png)

### Loop
First is checking the current time to see if the code is needed to be reset. Currently set to be reset at 4am (hours are set as military time so it will not reset at 4pm). 

We can get the distance in cm using one method, .ping_cm() on the NewPing Object. If the distance from the sensor is past the maxDistance set (currently at 60 cm), .ping_cm() will return 0. **A rep being made is denoted by .ping_cm() returning any number other than 0 aka the head in front of the sensor as the rep is made within 60cm of it.** 

To keep the rep count from incrementing rapidly when a rep is being made (denoted by the boolean justAdded), a loop delay is implemented after a rep is just made. betweenRepDelayTime variable is the amount of loops without a rep being made needed to allow for another rep to be made. If the distance read is 0 by the sensor, it can continue to count down the time until another rep can be made. Note that if reps are being made too fast, reps could not be counted. So the amount of time delay will most likely be slightly adjusted as testing goes.

Every loop we light the current rep count on the 4 digit display.
![Code3](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/loop%20code%20SC.png)

### Display Methods
**lightNumber(int num)**
The number is converted to a string and looped through backwards as wanting the number to be right-justified, lighting each individual digit is that order (starts with digit1).
![Code4](https://github.com/aniljp97/My-Daily-Rep-Counter/blob/master/P1/Images/display%20code%20SC.png)

**lightDigit(int digitToDisplay, int digitPosition)**
A switch statement lights the correct digit and a second switch statement lights the correct segments for the corresponding digit.

A delay between lighting is made to allow for full brightness from the display as relighting the display too quickly doesn't allow the display enough time to reach full brightness.

And each segment and digit is turned off as to not display overlapping digits. 

### Miscellaneous 
A printTime(Datetime now) method is added to print the current time on the RTC to the Serial monitor at 9600 baud for checking of correctness of time.

# Conclusion
### Project State
Works well with self testing passing various objects in front of ultrasonic sensor.  RTC working properly, not losing or pausing time when unplugged from main Arduino in power supply. Time in between being able to make a rep and max distance reading of ultrasonic sensor are up for slight change as testing goes.

### Next Steps
Need encasing for entire set up with openings for the ultrasonic sensor and the digit display which both need to be facing the same way. Will most likely add Grove base shield and cables to make wiring more compact and simple. Wall outlet plug in power supply used. Also need a way of hanging the set up from the top frame of the door sill.  
