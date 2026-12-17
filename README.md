# Smart Accident Detection & Emergency Alert System Using ESP32

## Project Overview

The Smart Accident Detection & Emergency Alert System is an IoT-based project developed to improve road safety and support faster emergency response during road accidents. The system uses an ESP32 microcontroller and an MPU6050 accelerometer and gyroscope sensor to monitor vehicle movement and detect sudden changes that may indicate an accident.

When the sensor readings satisfy the programmed accident-detection conditions, the ESP32 activates a buzzer and starts an alert countdown. This gives the rider an opportunity to cancel the alert if the event is caused by a road bump, sudden braking, or normal vehicle movement. A push button is provided to cancel false alerts. If the alert is not cancelled, the ESP32 sends an accident notification to a connected Android smartphone using Bluetooth Low Energy (BLE).

## Working Principle

The MPU6050 continuously provides acceleration and gyroscope readings to the ESP32. The controller processes these readings using programmed detection logic. When a possible accident is detected, the buzzer alerts the rider. After the countdown, if the alert remains active, the system communicates with the Android application through BLE.

The smartphone obtains its current GPS location with the user's permission and prepares an emergency notification. The application also searches for nearby hospitals and displays available options. The user or a helper can select a suitable hospital and open its route using Google Maps.

## Key Features

- Accident-like event detection using the MPU6050 sensor.
- Real-time motion monitoring through ESP32.
- Buzzer alert with countdown.
- Push-button facility to cancel false alerts.
- Wireless communication using Bluetooth Low Energy.
- Smartphone-based GPS location tracking.
- Nearby hospital search and selection.
- Google Maps navigation to the selected hospital.

## Hardware and Software Requirements

**Hardware:** ESP32 development board, MPU6050 sensor, active buzzer, push button, jumper wires and Android smartphone.

**Software and Technologies:** Arduino IDE, Embedded C/C++, Bluetooth Low Energy, Android application, GPS services, Google Places API and Google Maps.

## Project Domain

Internet of Things (IoT), Embedded Systems, Sensor Technology and Electronics and Communication Engineering.

This project combines embedded hardware with smartphone-based services to provide an affordable academic prototype for accident detection and emergency assistance. Its performance depends on sensor calibration, software implementation, smartphone permissions and network availability. The system is intended to support emergency response, not replace official emergency services.
