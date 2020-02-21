# Step 0 Connect via USB
The Code as it is responds to 115200 Baud.
Once you connect, you should receive a message:<br>
`Welcome to Spider Bot`<br>
`<lot of startup text>`<br>
`Ready for Command`

# Step 1 Setup Bluetooth
After connect via USB, you should setup the Bluetooth connection, as it enables to operate the Robot more freely, without the risk of breaking the spiders neck.
To do so, type `q` and enter.
This starts the routine FormatBlueTooth() that Powercycles the Bluetooth HC-05 interface in Setup Mode.
It programs the Bluetooth device:
1. Reset to Factory Defaults
2. UART to 57600 Baud
3. Bluetooth name to "SPIDEY"

# Step 2 Check FullScale Angles (RAW Control):
As you can mount the Servo Horns in 21 angles on the servo, you might loose some Movement range by hammering a leg part mechanically against body or other parts.
So this part is to check if you need to remount the servo horn in a different angle to the servo:
For each servo (0. , 1, 2, ... 11):<br>
`g 0. 100` Moves to Min-Scale<br>
`g 0. 555` Moves to Max-Scale<br>
`g 0. 300` Moves to something in the middle<br>
`g 0. 0.` Poweroff the servo (when going to the next Servo)<br>
Note: The Thibia should move as on the picture on Thingyverse overview, and 90° down. That is the only servo that might not hit against the body.

# Step 3 Unprotect EEPROM updates:
Communication when going through the noise of the Servo Environment, and collecting the UART bits via Interrupt Service Routines, the communication might be corrupted. So I installed a write protection mechanism to not loose all the values you record in the next part, when using "dumb" remote controlls.<br>
Type in `UNPROTECT`. This removes Write Protection from EEPROM.

# Step 4 Find Calibration Values:
If you can have enough movement capability between the mechanical endstops, you should Calibrate the servos.<br>
So type in: <br>
`g 0. 120`<br>... until you find a value reflecting on of these conditions:
* Mechanical Endstop
Select a value that the parts NOT YET collide.
If it's in the range of 100/200, save this by N <servonumber> <Value found>, e.g. `N 0. 120`<br>
If it's in the range of 400/500, save this by M <servonumber> <Value found>, e.g. `M 4 451`<br>
* Reference Angles
The Software uses two Reference Angles: 0° and 90°.<br>
All 0° of the Servos are shown on the picture on thingyverse. <br>
If you found a 0° angle, save it by sending r <servonumber> <value found>, e.g. `r 2 230`<br>
90° angles are:<br>
Coxa: when moving rectangular to front or back.<br>
Thibia: showing straight DOWN<br>
Femur: reaching out, directly before hitting the Thibia with the short horn<br>
If you found a 90° angle, save it by sending R <servonumber> <value found>, e.g. `R 2 450`<br>

Go through all servos. Don't forget to send the `g <servonumber> 0` to disable it.
Note: Some servos move up, some move down. This is normal and compensated by the Servocalibration as you teach the right Servo timings vs. expected angle. This way we cancel out nonlinearity of Servos and direction differences.

# Step 5 try simultaneous moves
`y <Axis> <Value>`
Axis:
* `0` Coxa
* `1` Thibia
* `2` Femur<br>
Value:
* `-90` Minus 90° 
* `0` Reference Position
* `90` Plus 90°

# Step 6 Try your first moves 
* `O` Stand up
* `o` Sit down
* `l` turn left
* `m` turn right
* `f` step forward
* `p` step backward
* `#` Dump the calibration values (back it up)
* `W 1 <speed>` Set Movespeed in %, 10 is Slow, 500 is fast :) This speed applies for a complete move<br>
other moves are shown on the connect string or when a unknown command was sent.
# Step 7 Protect your values
After the values are working nice, protect them from accidential overwrites by sending `PROTECT` to the Spider.
If something gets broken and you replace a servo, repeat the steps for the new servo.
