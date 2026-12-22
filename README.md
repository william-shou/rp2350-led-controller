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
- Multiple programmable LED lighting patterns
- Simulated traffic light sequences
- Physical push button for switching between modes
- Software-based button debouncing
- Internal pull-up resistor configuration
- GPIO-based hardware control using MicroPython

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

<img src="docs/images/assembly/01-materials.jpg" width="480" alt="Pico 2, breadboard, jumper wires, LEDs, resistors, USB cable and multimeter">

### Software

| Software | Purpose |
|---|---|
| Visual Studio Code | Code development |
| MicroPico | Communication with the Raspberry Pi Pico 2 |
| MicroPython | Microcontroller programming |
| Wokwi | Circuit visualization and simulation |
| GitHub | Version control and project documentation |

### Skills Used/Learned

- Embedded programming using MicroPython
- Breadboard circuit design and assembly
- GPIO configuration and pin mapping
- Resistor selection and LED polarity
- Button debouncing and input handling
- Electrical testing using a multimeter
- Hardware and software troubleshooting
- Circuit simulation using Wokwi
- Version control using Git and GitHub
- Technical documentation and schematic design

## Circuit Diagram

[Wiring diagram and schematic here:](docs/diagrams/README.md)

## Pin Mapping

| Component | GPIO | Physical Pin | Configuration |
|---|---|---|---|
| Green LED | GP11 | 15 | Output |
| Yellow LED | GP12 | 16 | Output |
| Red LED | GP13 | 17 | Output |
| Push button | GP15 | 20 | Input (internal pull-up) |
| Ground | GND | 3 | Ground |

## Circuit Design and Engineering Decisions

### Resistor Selection
Each LED is connected in series with a 220 Ω resistor to limit current and protect both the LEDs and the microcontroller's GPIO pins.

### LED Polarity
The anode (positive terminal) of each LED is connected to its assigned GPIO pin through a resistor, while the cathode (negative terminal) is connected to ground.

### Button Wiring
The push button is connected between GP15 and ground, allowing the user to switch between lighting modes.

### Internal Pull-Up Resistor
The internal pull-up resistor keeps GP15 HIGH when the button is released. When the button is pressed, GP15 connects to ground and reads LOW. This prevents floating inputs without requiring an external pull-up resistor.

### Power Supply
The Raspberry Pi Pico 2 is powered through its Micro-USB connection and operates using 3.3 V GPIO logic.

### Breadboard Design
A solderless breadboard was selected to allow for easy circuit modifications, component testing, and troubleshooting during development.

### Pico 2 Placement

<img src="docs/images/assembly/02-pico.jpg" width="600" alt="Pico 2 mounted across the breadboard center gap">

### Single LED Test

![Blue LED on the breadboard](docs/images/assembly/03-single-led.gif)

### Traffic Light Sequence

![Green, yellow and red LEDs lighting in sequence](docs/images/assembly/04-traffic-light.gif)

## Installation and Setup

1. Assemble the circuit according to the wiring diagram and pin mapping table.
2. Install Visual Studio Code and the MicroPico extension.
3. Install MicroPython firmware on the Raspberry Pi Pico 2.
4. Connect the Raspberry Pi Pico 2 to the computer using a Micro-USB data cable.
5. Open the project folder in Visual Studio Code.
6. Connect to the microcontroller through MicroPico.
7. Upload `main.py` to the Raspberry Pi Pico 2. (MicroPython v1.24.0 or later)
8. Run the program and test the lighting modes.

## Testing and Validation

[Test log](docs/testing.md)

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Limiting current through the LEDs | Connected a resistor in series with each LED to prevent excessive current. |
| Unstable push button input | Enabled the internal pull-up resistor to maintain a defined input state. |
| Multiple inputs from a single button press | Implemented software debouncing to prevent unintended mode changes. |
| Managing multiple lighting patterns | Used state-based programming to organize and switch between lighting modes. |
| Compilation errors in Wokwi | Corrected incompatible comment syntax in the simulation code. |

### Limitations

- LED brightness is fixed and cannot be adjusted.
- The system supports a limited number of lighting patterns.
- A single push button limits user interaction.
- Breadboard connections may become loose or disconnected.
- Lighting sequences operate at predefined speeds.

### Future Improvements

- Implement adjustable LED brightness using pulse-width modulation (PWM).
- Add more lighting patterns and customizable timing.
- Incorporate additional buttons for greater control.
- Add an OLED display to indicate the current lighting mode.

## Contributors

https://github.com/william-shou (William Shou)
https://github.com/im-mp3 (Austin Sorrell)
