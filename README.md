# RP2350 LED Controller

## Project Overview

This project involves a programmable LED control circuit using Raspberry Pi Pico 2, LEDs, resistors, and a physical push button. With the help of MicroPython and MicroPico extension in Visual Studio Code, we programmed various lighting effects and traffic light effects. This project provided us with a hands-on experience of the interaction between software and hardware.

## Completed Project Preview

<img src="docs/images/final-build/controller.jpg" width="600" alt="Completed breadboard with Pico 2, three LEDs and mode button">

<img src="docs/images/final-build/mode-switching.gif" width="600" alt="Button-controlled Pico 2 cycling through the three LED patterns">

<details>
<summary>Wiring close-ups and side views</summary>

| Pico 2 connections | LEDs and resistors |
|:---:|:---:|
| ![Pico 2 header wiring](docs/images/final-build/pico.jpg) | ![LED and resistor connections](docs/images/final-build/leds.jpg) |
| **View from the USB port** | **View from the push button** |
| ![USB end of the board](docs/images/final-build/usb.jpg) | ![Button end of the board](docs/images/final-build/button.jpg) |

</details>

## Features

## Hardware and Software Requirements

### Materials

### Hardware

| Component | Quantity | Purpose |
|---|---:|---|
| Raspberry Pi Pico 2 (RP2350) | 1 | Controls LEDs and processes button input |
| Full-size breadboard | 1 | Constructs the circuit without soldering |
| Green, yellow, and red LEDs | 3 | Displays programmed lighting patterns |
| 220 Ω resistors | 3 | Limits current through the LEDs |
| Tactile push button | 1 | Switches between lighting modes |
| Jumper wires | Various | Connects circuit components |
| Micro-USB data cable | 1 | Provides power and transfers code |
| Digital multimeter | 1 | Tests electrical connections and resistance |

### Software

| Software | Purpose |
|---|---|
| Visual Studio Code | Code development |
| MicroPico | Communication with the Raspberry Pi Pico 2 |
| MicroPython | Microcontroller programming |
| Wokwi | Circuit visualization and simulation |
| GitHub | Version control and project documentation |

<img src="docs/images/assembly/01-materials.jpg" width="480" alt="Pico 2, breadboard, jumper wires, LEDs, resistors, USB cable and multimeter">

### Software

### Skills Used

## Circuit Diagram

[Wiring diagram and schematic](docs/diagrams/README.md)

## Pin Mapping

## Circuit Design and Engineering Decisions

### Resistor Values and LED Polarity

### Button Wiring and Internal Pull-Up

## Assembly Instructions

### Pico 2 Placement

<img src="docs/images/assembly/02-pico.jpg" width="600" alt="Pico 2 mounted across the breadboard center gap">

### Single LED Test

![Blue LED on the breadboard](docs/images/assembly/03-single-led.gif)

### Traffic Light Sequence

![Green, yellow and red LEDs lighting in sequence](docs/images/assembly/04-traffic-light.gif)

## Installation and Setup


## Testing and Validation

[Test log](docs/testing.md)

## Challenges and Solutions

## Limitations and Future Improvements

## Contributors
