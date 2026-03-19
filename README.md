# Arduino Health Monitoring System (MAX30100)

## Overview

This project is a health monitoring system built using Arduino Uno and the MAX30100 pulse oximeter sensor. It measures heart rate (BPM) and blood oxygen level (SpO2) and displays the output on a 16x2 I2C LCD and Serial Monitor.

## Features

* Real-time Heart Rate Monitoring (BPM)
* Blood Oxygen Level (SpO2) Measurement
* LCD Display Output
* Serial Monitor Output for debugging

## Components Used

* Arduino Uno
* MAX30100 Pulse Oximeter Sensor
* 16x2 I2C LCD Display
* Jumper Wires
* Breadboard

## Circuit Diagram

(Add your circuit diagram image here)

## Project Images

(Add your project images here)

## Working

The MAX30100 sensor detects pulse and oxygen saturation levels using infrared and red LEDs. The Arduino processes this data and displays it on the LCD and Serial Monitor.

## Code

The main Arduino code is available in:

```
/code/main.ino
```

## Output

* LCD displays BPM and SpO2 values
* Serial Monitor shows continuous readings for analysis

## Team Members

* Aviral
* Aviral Pandey

## Contributions

This project was developed collaboratively by both team members, including:

* Arduino programming
* Circuit design
* Testing and debugging
* Documentation

## Future Improvements

* Add Bluetooth module for mobile connectivity
* Store data on cloud or mobile app
* Improve accuracy with filtering algorithms
* Add battery-powered portability

## Demo Video

(Add your video link here)

## License

This project is open-source and free to use.
