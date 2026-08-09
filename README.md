# ESP32 LED Blinking using ESP-IDF

## Description

This project demonstrates LED blinking using an ESP32 Development Board programmed with the ESP-IDF framework in the Wokwi Simulator. The LED connected to GPIO 2 blinks continuously every second.

## Components Required

* ESP32 Development Board
* LED
* 220Ω Resistor

## Circuit Diagram

![Circuit Diagram](circuit.png)

## Connections

| ESP32 Pin | Component                   |
| --------- | --------------------------- |
| GPIO 2    | LED (through 220Ω resistor) |
| GND       | LED Cathode (-)             |

## Working

The ESP32 configures GPIO 2 as an output pin using the ESP-IDF GPIO driver. Inside the `app_main()` function, the LED is turned ON for one second and OFF for one second continuously. The LED status is also displayed on the serial monitor..

## Output

* LED ON
* LED OFF

(repeats every second)

## Software Used

* Wokwi Simulator.
* ESP-IDF Framework

## Files

* `main.c`
* `diagram.json`
* `wokwi.toml`
* `CMakeLists.txt`
* `circuit.png`
