This requires some small soldering experience.
Assembly has limited area, so I present here the order that I could have had if I thought about it at the beginning ;)
![Overview](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/Head_Nano.png)
![Overview](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/SpiderRobot_Steckplatine_B.png)
WARNING: Description and Schematic might be still inconsistent. Checking this soon. Schematic is "right".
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
# Arduino Nano Preparation:
1. Solder 1kOhm Resistors to A0 (for EN), D10 (for RX) as shown
2. put a wire (I used brown) to connect D2+D3+D4, bend it as shown
3. put a wire (I used blue) to D9 (TX), bend as shown
4. insert a wire (i used resistor remains) into D12
![Ardiuno](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/20200117_162846.jpg)
5. add wires to the existing servo lines.
-Orange/PWM pin to D2
-Red V+ to StepUp V+
-Brown to GND and GND of StepUp
6. StepUp Vout to Nano-Vin:
StepUp Vout+ temporarily add a 1k Resistor and adjust to a voltage between 8 and 11V.
Remove Resistor and connect to Vin on Nano
7. Get a further Servo-Cable2 (or another quite flexible one)
Solder the remaining cables according to the Schematic below
Mark the connector as "Logic" that you can distinguish both cables.
Logic-Brown to GND
Logic-Red to A4
Logic-Orange to A5
![Ardiuno](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/20200118_225902.jpg)
8. Mate the boards,
There are two options, Option 1:
place them Back-to-Back as shown in the picture above
Connect the BT-GND to the shown position at the Capacitor,
Connect VCC with Brown wire,
Connect TXD with Blue wire,
Option 2:
Place the Bluetooth board to the front.
9. Connect the HC-SR02:
-SR02-VCC to A2
-SR02-Trig to D13
-SR02-Echo to A7
-SR02-GND already connected in last step.
10. check if the assembly fits into the "Jaws" Print completely.
![Ardiuno](https://github.com/kasinatorhh/BTSpidey/raw/master/Design/images/20200120_192505.jpg)
11. Insert the Servo motor, guiding the cables as shown in picture:
The "Logic" and "Power" cable has to come from the Top-edge through the backside, then the Servo has to hold them in place.
12. Now it's time for a Electrical check: connect USB and see LEDs are on.
13. Run/init-Format the Arduino Firmware in this state.
Note, Currently (January 2020) the Ultrasonic Sensor is not yet used (first want to get stable software for movement).
Set servo calibration formatting of main servos in this mode.
Further explanation to come.