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