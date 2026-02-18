## How to flash your Tumbly
1. Open Arduino IDE
2. **Sketch** → **Include Library** → **Manage Libraries**
3. Search for "Tumbly"
4. Click **Install**

## Usage
5. Click Examples > Tumbly > Tumbly.ino
6. Flash to your Tumbly!
      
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
