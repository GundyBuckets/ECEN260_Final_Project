# Ergonomic Workspace Companion

An STM32L476RG NUCLEO-based desk wellness monitor developed for ECEN 260. The firmware detects occupancy with a PIR motion sensor, samples ambient light, tracks continuous sitting time, and provides a visual break reminder through a PWM-controlled LED.

## Features

- Detects desk occupancy from rising-edge motion interrupts on PIR sensor output.
- Tracks continuous sitting time with a one-second TIM6 interrupt.
- Detects low-light conditions by ADC sampling of the ambient-light sensor.
- Outputs a breathing PWM LED warning after the sitting limit is reached.
- Prints live status and completed-session summaries over USART2.
- Uses the NUCLEO blue button to acknowledge a break and reset the sitting timer.

## Hardware

- Board: ST NUCLEO-L476RG (`STM32L476RGTx`)
- Debug probe: ST-LINK
- Ambient-light sensor: ADC input on `PA0`
- PIR motion sensor: interrupt input on `PB4`
- PWM alert LED: `PA1` / TIM2 channel 2
- Break/reset button: NUCLEO blue button, `PC13`
- UART telemetry: `PA2` TX and `PA3` RX, USART2

The SPI1 pins `PA5` (SCK), `PA7` (MOSI), `PB6` (`DISP_CS`), and `PC7` (`DISP_DC`) are configured in the CubeMX project, but no display driver is implemented by the current application.

| Signal | STM32 pin | Function |
| --- | --- | --- |
| Ambient light | PA0 | ADC1 channel 5 |
| Alert LED | PA1 | TIM2 channel 2 PWM |
| UART TX | PA2 | USART2 telemetry |
| UART RX | PA3 | USART2 input |
| PIR motion | PB4 | Rising-edge external interrupt |
| Blue button | PC13 | Falling-edge external interrupt |

## Firmware Behavior

The firmware is running when it sends the startup banner over UART. It reports status once per second:

- `ACTIVE`: user present in sufficient light
- `DIM LIGHT`: user present while the light ADC is below the configured threshold
- `TAKE BREAK!`: the sitting timer has reached the configured limit
- `IDLE`: no occupancy detected

Default timing and threshold values are declared in `Core/Src/main.c`:

- Low-light threshold: ADC value below `160`
- Sitting reminder: `30` seconds
- Session timeout: `10` seconds without a PIR motion event

For normal 45-minute use, change `SIT_TIME_LIMIT_SEC` to `2700`. Light thresholds may need calibration for the selected sensor and pull-down resistor.

## Build and Flash

### Requirements

- STM32CubeIDE
- A NUCLEO-L476RG board
- ST-LINK USB connection
- A serial terminal configured for the USART2 virtual COM port

### Build

1. Open STM32CubeIDE.
2. Choose **File > Import > Existing Projects into Workspace**.
3. Select this repository directory.
4. Build the project with the hammer button or press `Ctrl+B`.

The STM32CubeIDE launch configuration builds `Debug/ECEN260_Final_Project.elf` before downloading it.

### Flash and Run

1. Connect the NUCLEO board by USB.
2. Select `ECEN260_Final_Project.launch`.
3. Run or debug the project in STM32CubeIDE.
4. Open a 115200-baud serial terminal for USART2.
5. Reset the board and verify the startup banner appears.

## Serial Output

Live telemetry uses the following format:

```text
[ACTIVE    ] Active: YES | Sit: 12s / 30s | Idle:  0s | Light ADC: 2048
```

When the PIR sensor is inactive for 10 seconds, the firmware prints a session summary containing total sitting time and low-light exposure.

## Project Structure

```text
Core/
  Inc/        Application and HAL configuration headers
  Src/        Application source and generated HAL initialization
  Startup/    STM32L476RG startup assembly
Drivers/      CMSIS and STM32L4 HAL sources
Debug/        STM32CubeIDE build output
ECEN260_Final_Project.ioc  STM32CubeMX configuration
ECEN260_Final_Project.launch  STM32CubeIDE debug launch configuration
```

## CubeMX and CubeIDE

Peripheral configuration is stored in `ECEN260_Final_Project.ioc`. Open it in STM32CubeMX or STM32CubeIDE after changing clocks or pin assignments. Generated files should be reviewed before committing if new peripheral initialization is added.

