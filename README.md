# STM32 EXTI LED Control

![Language](https://img.shields.io/badge/Language-C-blue)
![Platform](https://img.shields.io/badge/Platform-STM32-green)
![Board](https://img.shields.io/badge/Board-NUCLEO--F401RE-orange)
![Library](https://img.shields.io/badge/Library-HAL-red)
![Interrupt](https://img.shields.io/badge/Interrupt-EXTI-purple)

## Overview

This project demonstrates interrupt-driven GPIO control using the STM32 NUCLEO-F411RE development board and the STM32 HAL library.

The onboard user button (B1) generates an external interrupt through the EXTI peripheral. When the interrupt is triggered, the onboard green LED (LD2) turns on and remains active even after the button is released.

Unlike polling-based implementations, this project uses an event-driven approach, allowing the microcontroller to respond to external events without continuously checking the button state inside the main loop.

## Features

- Interrupt-driven GPIO control.
- External Interrupt (EXTI) configuration.
- Nested Vectored Interrupt Controller (NVIC) integration.
- STM32 HAL callback implementation.
- Persistent LED activation.
- Event-driven embedded programming.
- No external hardware required.

## Hardware and Software

| Component | Description |
|---|---|
| Development Board | STM32 NUCLEO-F411RE |
| Microcontroller | STM32F411RET6 |
| Processor | ARM Cortex-M4 |
| Programming Language | C |
| Development Environment | STM32CubeIDE |
| Configuration Tool | STM32CubeMX |
| Driver Library | STM32 HAL |

## GPIO Configuration

| Pin | Configuration | Function |
|---|---|---|
| PA5 | GPIO_Output | Onboard Green LED (LD2) |
| PC13 | GPIO_EXTI13 | User Button (B1) |

## Working Principle

1. The system initializes the GPIO and NVIC peripherals.
2. The microcontroller waits for an external interrupt.
3. Pressing the user button triggers an EXTI interrupt.
4. The HAL interrupt callback function is executed.
5. The LED output pin is set to HIGH.
6. The LED remains active until the system is reset or powered off.

## Interrupt Callback Implementation

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_13)
    {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
    }
}
```

The callback function identifies the interrupt source and activates the corresponding GPIO output.

## Polling vs. Interrupt

| Polling | Interrupt |
|---|---|
| Continuously checks input state | Responds to external events |
| Requires repeated CPU operations | Avoids continuous input checking |
| Input is checked inside the main loop | Events are handled through interrupt callbacks |

## Learning Objectives

This project provides practical experience with fundamental embedded systems concepts:

- GPIO input and output configuration.
- Hardware interrupts.
- EXTI and NVIC peripherals.
- HAL callback functions.
- Event-driven programming.
- ARM Cortex-M microcontroller architecture.

## Future Improvements

- Button debouncing.
- Multiple external interrupt sources.
- Timer-based LED control.
- Low-power mode integration.
- Modular GPIO driver implementation.

## Author

**Yunus Yıldız**

Embedded Systems and C Programming

