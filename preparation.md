# 1. configure IDE:<br>
_these steps should only be necessary once._
* make sure the board is set to "Arduino Nano."
* make sure the processor is set to "ATmega328P (Old Bootloader)"
* the [AltSoftSerial](https://github.com/PaulStoffregen/AltSoftSerial) library needs to be installed via the library manager in the IDE.<br><br>
![screenshot](https://user-images.githubusercontent.com/43857093/67804563-89ad7d00-fa65-11e9-971a-39c54e72d845.png)
# 2. device setup:<br>
_in order to effectively emulate the i2c net necessary for basic communication between devices, plugging in at least two arduinos is necessary. ideally, you would use all three (i refer to this as "the hydra"), but this complicates port assignment and requires three usb ports for effective debugging._
1. start the arduino IDE by opening the master.ino file in explorer (or _finder_ for you fruit people).
2. plug one arudino into a usb port.
3. make sure the port number is changed to that of the device you just plugged in.
4. start **another** arduino IDE by opening the slave.ino file in explorer (or _finder_ for you fruit people).
5. plug an additional arudino into a usb port.
6. make sure the port number of this additional IDE is changed to that of the device you just plugged in.
7. if plugging in three devices:<br>
a. start **another** arduino IDE by opening the slave.ino file in explorer (or _finder_ for you fruit people).<br>
b. plug an additional arudino into a usb port.<br>
c. make sure the port number of this additional IDE is changed to that of the device you just plugged in.<br>
# wiring:<br>
* AltSoftSerial uses D9 as an output and D8 as an input and connects between devices in a daisy-chain configuration. Connecting an input to the master is unnecessary.
* i2c uses A4 and A5v for CLK and CLR. Connect these in **parallel**.
# 3. device communication:<br>
* to read incoming data from the serial port on the arduino, the serial monitor must be opened.<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67816731-47923480-fa81-11e9-8cb5-9fa0ba8eb73d.png)
* for god's sake, make sure the serial monitor baud is set to the appropriate value. (**115200** in this project)<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67816626-f71ad700-fa80-11e9-834a-cf7ef0f50edf.png)
* you can open one serial monitor per IDE (assuming that you opened each .ino file separately as described above.)
