# STM32 Watchdog Supervision and Fault Recovery

## Overview

This project implements a simple watchdog supervision and fault recovery mechanism using the **Independent Watchdog (IWDG)** peripheral of the STM32F446RE microcontroller.

The system monitors two periodic tasks using timestamps as heartbeat indicators. A supervisor checks whether both tasks have run recently and refreshes the watchdog only when both tasks are healthy.

A simulated task failure can be triggered using the onboard pushbutton. When TaskA stops updating its timestamp, the supervisor detects the missing heartbeat and stops refreshing the watchdog. The IWDG then automatically resets the microcontroller.

After reboot, the system identifies the reset cause using RCC reset flags and reports it through UART.

## Hardware Used

- STM32 NUCLEO-F446RE development board
- STM32F446RE microcontroller
- Onboard user LED (LD2 – PA5)
- Onboard pushbutton (B1 – PC13)
- USB cable for programming and UART communication

## Software and Tools

- STM32CubeIDE
- STM32CubeMX
- Embedded C
- STM32 HAL Driver Library
- PuTTY or another serial terminal

## Peripherals Used

| Peripheral | Purpose |
|---|---|
| IWDG | Detects firmware failure and resets the MCU |
| USART2 | Sends system status and fault messages |
| GPIO | Controls the onboard LED |
| EXTI | Detects pushbutton input through an interrupt |
| SysTick | Provides timing for periodic task execution |
| RCC | Identifies the cause of the previous reset |

## Working Principle

1. The STM32 initializes its clock, GPIO and UART peripherals.
2. The firmware checks the previous reset cause using RCC flags.
3. The Independent Watchdog is initialized with an approximately 4-second timeout.
4. TaskA and TaskB execute periodically every 500 ms.
5. The supervisor checks both task timestamps every 2 seconds.
6. If both tasks are healthy, the supervisor refreshes the watchdog.
7. Pressing the onboard B1 pushbutton simulates a TaskA failure.
8. The supervisor detects the missing TaskA heartbeat and stops refreshing the watchdog.
9. The IWDG resets the microcontroller after its timeout.
10. After reboot, the system reports the reset cause through UART and resumes normal operation.

## Configuration

| Parameter | Configuration |
|---|---|
| Microcontroller | STM32F446RE |
| System Clock | 84 MHz |
| TaskA Period | 500 ms |
| TaskB Period | 500 ms |
| Supervisor Period | 2000 ms |
| Heartbeat Freshness Threshold | 1000 ms |
| IWDG Prescaler | 64 |
| IWDG Reload Value | 1999 |
| Approximate Watchdog Timeout | 4 seconds |
| UART | USART2 |
| Baud Rate | 115200 |
| UART Format | 8-N-1 |

## UART Output

Example output during normal operation and fault recovery:

```text
Reset cause: Other
System Started
Both tasks OK
Both tasks OK
FAULT INJECTED: TaskA HANG
TaskA heartbeat missing
Reset cause: IWDG
System Started
Both tasks OK
```

## How to Run

1. Clone or download this repository.
2. Open STM32CubeIDE.
3. Import the project using **File → Import → Existing Projects into Workspace**.
4. Connect the NUCLEO-F446RE board through USB.
5. Build and flash the firmware.
6. Open a serial terminal such as PuTTY.
7. Select the ST-LINK virtual COM port and configure it to 115200 baud, 8 data bits, no parity and 1 stop bit.
8. Observe the UART messages during normal operation.
9. Press the onboard B1 pushbutton to inject a simulated TaskA fault.
10. Observe the watchdog reset and automatic recovery.

## Limitations

- TaskA and TaskB simulate soil-moisture sensing and pump-control activities; no actual sensor or pump is connected.
- Only TaskA failure was tested experimentally.
- The watchdog timeout is approximate because the LSI oscillator frequency can vary.
- Both tasks execute as cooperative functions in a single main loop.

## Future Improvements

- Implement task supervision using FreeRTOS.
- Integrate actual sensors and pump-control hardware.
- Add watchdog reset counters and fault logging.
- Explore the Window Watchdog (WWDG).
- Add CAN communication for automotive applications.

## Author

Embedded Systems Mini Project

**Platform:** STM32 NUCLEO-F446RE

**Development Environment:** STM32CubeIDE

---

*This project demonstrates the use of hardware watchdog supervision for improving fault detection and automatic recovery in embedded systems.*
