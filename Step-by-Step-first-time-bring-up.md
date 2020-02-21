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

# Step 2 Check FullScale Moves:
As you can put the Servo horns in 21 angles onto the servo, you might miss some Movement range by hammering a leg part mechanically against body or other parts.
For each servo (0. , 1, 2, ... 11):
`g 0. 100` Moves to Min-Scale
`g 0. 555` Moves to Max-Scale
`g 0. 300` Moves to something in the middle
`g 0. 0.` Poweroff the servo (when going to the next Servo)

Manually move the Legs Up. This should work without extensive power when using the servos I provided.
