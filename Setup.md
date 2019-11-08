# 1. IDE:<br>
_these steps should only be necessary once._
* make sure the board is set to "Arduino Nano" under _tools_. 
* make sure the processor is set to "ATmega328P **(Old Bootloader)**" under _tools_.<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67817547-2aab3080-fa84-11e9-975c-278e86a89a73.png)
* the [AltSoftSerial](https://github.com/PaulStoffregen/AltSoftSerial) library needs to be installed via the library manager under _sketch _ -> _include library_ -> _manage libraries_...<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67817644-8675b980-fa84-11e9-826a-7e7507be39aa.png)
# 2. device:<br>
_to effectively emulate the i2c net necessary for basic communication between devices, plugging in at least two arduinos is necessary. ideally, you would use all three, but this can complicate port assignment and requires three usb ports for effective debugging._
1. start the arduino IDE by opening the **master.ino** file in explorer (or _finder_ for you fruit people).<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67817007-431a4b80-fa82-11e9-8f93-1d8bd8db0389.png)
2. plug one arudino into a usb port.
3. make sure the port number is changed to that of the device you just plugged in.<br><br>
![screenshot](https://user-images.githubusercontent.com/43857093/67817138-c3d94780-fa82-11e9-8942-26c0669e8157.png)
4. repeat 1-3 for each additional device, only opening the **slave.ino** file instead in explorer (or _finder_ for you fruit people).<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67817445-cd16e400-fa83-11e9-96f8-d8451bdb2a4c.png)
# 3. wiring:<br>
* AltSoftSerial uses D9 as an output and D8 as an input and connects between devices in a daisy-chain configuration. Connecting an input to the master is unnecessary.
* i2c uses A4 and A5v for CLK and CLR. Connect these in **parallel**.<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67818345-2fbdaf00-fa87-11e9-835d-9be81f327703.png)
# 4. communication:<br>
* to read incoming data from the serial port on the arduino, the serial monitor must be opened.<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67816731-47923480-fa81-11e9-8cb5-9fa0ba8eb73d.png)
* for god's sake, make sure the serial monitor baud is set to the appropriate value. (**115200** in this project)<br>
![screenshot](https://user-images.githubusercontent.com/43857093/67816626-f71ad700-fa80-11e9-834a-cf7ef0f50edf.png)
* you can open one serial monitor **per IDE** (assuming that you opened each .ino file separately as described above.)
