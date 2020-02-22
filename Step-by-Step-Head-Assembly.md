This requires some small soldering experience.
Assembly has limited area, so I present here the order that I could have had if I thought about it at the beginning ;)
![Overview](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/Head_Nano.png)
# Head Assembly Sensor (electrically+mechanical) 
This is a bit tricky, as the space is limited.
1. check if and how the MG90-Servo is fitting into the Head.
The Servo-Axis has to be in the center of the head.
I used a hot-air-gun (SMD or Creme-Brule-Lighter) to warm up SLIGHTLY the servo holders, that the screws don't break off when trying to create the threads the first time.
2. then remove the MG90 again. You can't insert the sensor when the servo is in.
3. De-Solder the holder-pins from Ultrasonic device.
4. make sure, the HC-SR04 fits into the (support removed and cleaned)
I stick the "eyes" through the holes, then pull them out a bit until they fit into the Clamp in the top of the head. (no photos possible).
You can lift it (pull it out parrallel) until the PCB flips again over the Clamp.
5. Solder 4 wires to the HC-SR04 sensor (remember the colors of the wires vs. their funciton), no chance to see that position again unless full deassembly.
I used the Quartz-Side and guide them, two left, two right around the quartz.
6. insert the HC-SR04, put connector-side INTO the head, cables coming out quite straight, click them in again. That stays there until final "join"
# Arduino Nano V3 and Bluetooth-Device Joiner
HC-05 Bluetooth Device:
1. 2kOhm Resistors to GND (middle contact), RXD and EN as shown in picture below.
2. leave the GND wire long as shown
![Ardiuno](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/20200117_161942.jpg)
![Ardiuno](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/20200117_161948.jpg)
