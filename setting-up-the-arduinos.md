# procedure:<br>
_in order to effectively emulate the i2c net necessary for basic communication between devices, plugging in at least two arduinos is necessary. ideally, you would use all three (i refer to this as "the hydra"), but this complicates port assignment and requires three usb ports for effective debugging._
1. start the arduino IDE by opening the master.ino file in explorer (or _find_ for you fruit people).
2. plug one arudino into a usb port.
3. make sure the port number is changed to that of the device you just plugged in.
4. start **another** arduino IDE by opening the slave.ino file in explorer (or _find_ for you fruit people).
5. plug an additional arudino into a usb port.
6. make sure the port number is changed to that of the device you just plugged in.\
7. for god's sake, make sure the serial monitor baud is set to the correct value. (currently **115200** in the sketches)

# configure IDE:<br>
_these steps should only be necessary once._
* make sure the board is set to "Arduino Nano."
* make sure the processor is set to "ATmega328P (Old Bootloader)"
* the [AltSoftSerial](https://github.com/PaulStoffregen/AltSoftSerial) library needs to be installed via the library manager in the IDE.