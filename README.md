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


![PULSE OXIMETER](https://github.com/user-attachments/assets/7a43782b-6863-4b7b-b957-33d9d2b83b0d)


## Project Images

![Before Reading](https://github.com/user-attachments/assets/2eec4dd8-8b60-4795-a71b-32aab301b093)
![After Reading](https://github.com/user-attachments/assets/c6696f8c-d526-47ca-94c7-9e920d330d01)


## Working

The MAX30100 sensor detects pulse and oxygen saturation levels using infrared and red LEDs. The Arduino processes this data and displays it on the LCD and Serial Monitor.

## Code

The main Arduino code is available in: main.ino

## Output

* LCD displays BPM and SpO2 values
* Serial Monitor shows continuous readings for analysis

## Team Members

* Aviral Singh 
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

![DEMO](https://drive.google.com/file/d/1iji2zgK_q7ZMIRhbOcuplZ-iIt9bmrTb/view?usp=drive_link)


## License

This project is open-source and free to use.
