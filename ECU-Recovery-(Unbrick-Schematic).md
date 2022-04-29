### Circuit to build 
![](https://speeps.s3.amazonaws.com/unbrick_201207.png)

### PCM Connector pinouts for reference
![](https://speeps.s3.amazonaws.com/ecuHarnessPinOut.png)

Parts
- 1 x SparkFun FTDI Basic Breakout - 5V version
- 1 x 555 Timer
- 4 x 20Ω Resistor
- 2 x 1kΩ Resistor
- 1 x 47kΩ Resistor
- 1 x 510Ω Resistor
- 1 x 104pF Ceramic Capacitor
- 1 x Momentary Switch
- 1 x breadboard
- ? x lots of jumper wire (both solid core and flexible)


Power Supply
* I used an inexpensive switching DC Power Supply.

Required Software
* [Renesas Flash Development Toolkit (it's free!)](https://www.renesas.com/us/en/software-tool/flash-development-toolkit-programming-gui)
* Stock ROM Calibration (always keep a copy of your original rom)

Note: All credit is given to those who worked out the magic. The folks at Tactrix along with some good people over at the Rom Raider forum. This is pretty much an adapted version based on parts immediately available at my local electronics store. Please excuse any circuit design mistakes... I'm no EE.

Assemble as described in above schematic
* Flexible jumper wire (female to male) can connect directly to ECU pinouts, then run to breadboard.
* use short solid jumper wire to connect to ECU internally; then connect shorties to flexible jumper wire (female to male). Please see reference photo.

Verify your connections
* Multimeter time, test for continuity, blah blah blah. 
* Connect Sparkfun FTDI to computer USB and verify the 555 timer is working. Output to PB15 should be ~2.3v (seems it's really a PWM signal, but we can get away knowing the average voltage instead of frequency and duty).

Circuit built, Sparkfun FTDI connected, ECU connected w/ power OFF, now what? 
* Press momentary switch and hold
* Turn power ON to ECU
* Wait a second or two, then release the momentary switch

ECU should now be in boot mode, next!
* Launch Flash Development Toolkit
* Select "Create a new project workspace"
* Enter a workspace/project name (e.g., calibration id)
* Device And Kernal - Select "Generic BOOT Device" (bottom of list)
* Communications Port - Select COM port use by Sparkfun FTDI
* Device Setting - Use defaults
* Connection Type (Select Connection) - Select "Boot Mode" (if not selected already)
* Connection Type (Recommended Speed) - deselect "Use Default", set to 57600 (optional)
* Programming Options - Use defaults

Communications will began and FDT will erase entire ECU
* Select to Menu Option: "Tools > Simple Interface..."
* Select "Download File" Check Box
* Select "User/Data Area" Check Box
* Browse for ROM ECU is to download using the button to right of textbox
* Select "Program Flash"

~4mins later, you should be unbricked 