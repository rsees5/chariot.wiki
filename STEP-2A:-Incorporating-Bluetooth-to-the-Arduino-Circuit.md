Once you have your Arduino working correctly through the serial cable, you can incorporate the HC-05 Bluetooth module.  

Here is a diagram of how to incorporate the chip with the circuit you built in Step 2:  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/Circuit2.JPG)  

The HC-05 connections to the Arduino are as follows:  
VCC or +5 on HC-05 **->** 5V on Arduino  
GND on HC-05 **->** GND on Arduino  
TX on HC-05 **->** RX (Pin 0) on Arduino  
RX on HC-05 **->** TX (Pin 1) on Arduino  
It's easy to mix up the TX and RX connections, so if your project isn't working, start your troubleshooting by checking these. 

You will need to enable Bluetooth through your computer settings. When the Arduino (and, consequently, the HC-05 module) is powered on, the HC-05 module should be visible to any device with Bluetooth capabilities enabled. You may need to enter a PIN to connect - the default PIN for the HC-05 is **1234**.  

Note also that the COM Port used by the HC-05 module will probably be different than the one you used when you connected to the Arduino with a serial cable. This will be important in the Unity coding section in Step 3A.