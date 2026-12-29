# Distance Measurement

An ultrasonic distance meter for the ATmega32 microcontroller, written in C with a layered driver architecture. It triggers an HC-SR04 ultrasonic sensor, measures the echo pulse width with the Timer1 Input Capture Unit (ICU), converts it to centimeters, and shows the result on a 16x2 LCD.

## Features

- Distance measurement with the HC-SR04 ultrasonic sensor
- Precise echo timing with the ATmega32 Timer1 Input Capture Unit, using interrupt-driven edge capture
- Live distance display in cm on a 16x2 LCD, updated continuously
- Layered architecture: application, HAL drivers (ultrasonic, LCD), and MCAL drivers (ICU, GPIO)
- Built for an 8 MHz system clock

## Hardware Components

- ATmega32 microcontroller (8 MHz)
- HC-SR04 ultrasonic sensor
- 16x2 LCD (HD44780-compatible)

## Pin Mapping

| Signal | Pin | Description |
|---|---|---|
| Trigger | PB5 | Output: 20 µs pulse that starts a measurement |
| Echo | PD6 (ICP1) | Input: edges captured by Timer1 ICU |
| LCD RS | PB0 | Output |
| LCD E | PB1 | Output |
| LCD D0 – D7 | PA0 – PA7 | Output: 8-bit data mode |

## Software Architecture

| Layer | Module | Files | Role |
|---|---|---|---|
| Application | App | `App.c` | Main loop: reads the distance and updates the LCD |
| HAL | Ultrasonic | `ultrasonic.c / .h` | Sends the trigger pulse and calculates the distance |
| HAL | LCD | `lcd.c / .h` | Displays strings and numbers |
| MCAL | ICU | `icu.c / .h` | Timer1 input capture, edge detection, and callback |
| MCAL | GPIO | `gpio.c / .h` | Pin direction and read/write |

## How It Works

1. **Initialization:** the ICU is set up with a prescaler of F_CPU/8 and rising-edge detection. The ultrasonic driver configures PB5 as an output and registers its edge-processing function as the ICU callback.
2. **Trigger:** the driver sets PB5 high for 20 µs, then low. The sensor emits an ultrasonic burst and holds the Echo pin high while the reflection returns.
3. **Capture:** on the first rising edge, the callback clears Timer1 and switches to falling-edge detection. On the falling edge, it saves the captured timer value and switches back to rising-edge detection.
4. **Conversion:** at 8 MHz with a prescaler of 8, each timer tick is 1 µs. The echo time is converted to centimeters using the speed of sound (about 58 µs of round-trip time per cm):

   `distance (cm) = ticks / 58 + 1`

   The `+ 1` is a calibration offset.

5. **Display:** `App.c` writes the distance to the LCD on every loop iteration.

## Project Structure

```
Distance-Measurement/
└── Distance_Measurement/
    ├── Debug/               # Build output (generated)
    ├── App.c                # Application logic (main loop)
    ├── common_macros.h      # Common macros
    ├── gpio.c / gpio.h      # GPIO driver (MCAL)
    ├── icu.c / icu.h        # Input Capture Unit driver (MCAL)
    ├── lcd.c / lcd.h        # LCD driver (HAL)
    ├── std_types.h          # Standard type definitions
    └── ultrasonic.c / .h    # Ultrasonic sensor driver (HAL)
```

## Getting Started

### Prerequisites

- Eclipse IDE with an AVR toolchain (or `avr-gcc`)
- AVR programmer (e.g. USBasp)

### Build

1. In Eclipse, create a new AVR C project for the `atmega32` with a clock frequency of 8000000 Hz.
2. Add the `.c` and `.h` files from `Distance-Measurement/Distance_Measurement/`.
3. Build the project.

### Flash

Flash the build output (`.hex`, or the `.elf` in `Debug/`) to the ATmega32 with your programmer.

## Known Limitations

- `Ultrasonic_readDistance()` waits for the echo without a timeout, so the program blocks if the sensor does not respond.

