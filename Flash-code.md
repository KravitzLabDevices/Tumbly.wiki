## How to flash your Tumbly
1. Install the Arduino IDE and follow [Adafruit instructions](https://learn.adafruit.com/adafruit-feather-m0-express-designed-for-circuit-python-circuitpython/arduino-ide-setup) for configuring the M0 board
2. Open Arduino IDE
3. Click **Sketch** → **Include Library** → **Manage Libraries**
4. Search for "Tumbly"
5. Click **Install** to install the Tumbly Arduino library

<img width="200" alt="image" src="https://github.com/user-attachments/assets/b980073e-310c-41cb-a829-7d9c3e1a2b51" />


## Usage
5. Click Examples > Tumbly > Tumbly.ino
6. Double-click the button on the M0 to enter boot loader mode. Connect via microUSB.
7. Select "Adafruit Feather M0" in the Arduino IDE
<img width="200" alt="image" src="https://github.com/user-attachments/assets/a0a9602e-b9f5-4bbb-a4bf-8c812cc7041d" />  

8. Click the arrow to flash your Tumbly!  
<img width="40" alt="image" src="https://github.com/user-attachments/assets/c16998c5-c064-45a0-a1cc-0b1df94467e9" />  
<p>

      
```cpp
#include <Tumbly.h>

void setup() {
  // Optional: configure before begin()
  // setDeviceId(1);
  // setSleepTime(10);
  // setDoorTimes(20, 4);   // Open 8pm, close 4am
  // setDoorPositions(-10, 100);
  
  begin();
}

void loop() {
  ReadSensors();
  TimedDoor();
  LogData();
  UpdateDisplay();
  GoToSleep();
}
```
