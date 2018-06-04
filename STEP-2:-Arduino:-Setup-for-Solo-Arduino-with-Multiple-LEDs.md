1) Open the Arduino IDE and the sketch from [this repository](https://github.com/rsees5/chariot/tree/master/arduino/solo) to download onto your Arduino. The code is commented to help you understand what it's doing.  

2) Build your integrated circuit using the Arduino, resistors, LEDs, breadboard, and jumper cables called out in Step 1. It should look something like this:  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/Circuit1.JPG)  

Note that the LEDs are connected to pins 10 (green), 11 (yellow), and 12 (red). You can change these output pins in the code if you want, but for now we'll use what's been written.

2) Plug your Arduino in to the computer using your USB cable. You should see the Arduino's onboard LED flick on and off to show that it's powered on.

3) Check that your IDE is set up to write to your Arduino by choosing the correct board and COM port options from the Tools menu.  
![](https://github.com/rsees5/chariot/blob/master/wiki_images/ArduinoBoard.jpg)

4) Compile and upload the sketch onto the Arduino. If there are no issues, it should be ready to run, and your LEDs should all be on to start. You can test that your code is working correctly by sending values (r, y, or g) to your Arduino through the Serial Monitor - the corresponding LED should turn off, and back on again if you resend the value.  