# Ultrasonic Distance Sensor — Arduino UNO R4 WiFi

## Description
Simple project that measures distance using an ultrasonic sensor (e.g., HC\-SR04) and an `Arduino UNO R4 WiFi`. The main firmware is in `src/main.cpp` and the PlatformIO configuration is in `platformio.ini`.

## Files
- `src/main.cpp` \- main application code (trigger, read echo, compute distance, print via Serial)
- `platformio.ini` \- PlatformIO project configuration

## Hardware
- Board: Arduino UNO R4 WiFi
- Sensor: Ultrasonic distance sensor (HC\-SR04 or similar)
- Connections:
  - VCC -> 5V (or 3.3V if supported)
  - GND -> GND
  - TRIG -> digital pin 9 (`trigPin` in `src/main.cpp`)
  - ECHO -> digital pin 10 (`echoPin` in `src/main.cpp`)

Important: Many ultrasonic modules output 5V on ECHO. If the UNO R4 WiFi I/O is not 5V tolerant, use a level shifter or a voltage divider on the ECHO line to protect the board.

## Software
- Platform: PlatformIO
- Serial monitor baud: 9600 (configured in `src/main.cpp`)
- Behavior: sends a trigger pulse on `trigPin`, measures pulse duration on `echoPin`, converts to centimeters and prints `Distance: <value> cm` once per second.

## Build & Upload (PlatformIO CLI)
- Build: `pio run`
- Upload: `pio run -t upload`
- Monitor serial output: `pio device monitor --baud 9600`

Using an IDE with PlatformIO (e.g., CLion with PlatformIO plugin): open the project, build, select the correct board/port, upload, then open the serial monitor at 9600 baud.

## Troubleshooting
- Unstable/incorrect readings: check wiring and sensor orientation, ensure stable power, add small averaging in code or increase delay between readings.
- No serial output: verify correct COM port and baud rate.
- Protect board I/O: use a level shifter if sensor ECHO is 5V and board pins are 3.3V.

## License
MIT
