# STM32 EXTI LED Control

![Language](https://img.shields.io/badge/Language-C-blue)
![Platform](https://img.shields.io/badge/Platform-STM32-green)
![Board](https://img.shields.io/badge/Board-NUCLEO--F411RE-orange)
![Library](https://img.shields.io/badge/Library-HAL-red)
![Interrupt](https://img.shields.io/badge/Interrupt-EXTI-purple)
![Timing](https://img.shields.io/badge/Timing-Non--Blocking-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

## Overview

This project demonstrates interrupt-driven GPIO control and non-blocking timing on the STM32 NUCLEO-F411RE development board using the C programming language and STM32 HAL library.

The project combines external interrupts with software-based time management to control the onboard LED through the user button without blocking the main execution loop.

Pressing the user button activates the LED blinking mode. The LED changes its state every four seconds. Pressing the button again terminates the blinking cycle and turns the LED off.

## Project Evolution

### Version 1.0 — Interrupt-Based LED Activation

- External interrupt configuration using EXTI.
- LED activation through the onboard user button.
- Persistent LED activation after button release.
- GPIO and NVIC integration.
- HAL interrupt callback implementation.

### Version 2.0 — Non-Blocking LED Blinking

- Button-controlled blinking activation and deactivation.
- Configurable LED blinking interval.
- Non-blocking timing using HAL_GetTick().
- Shared state management using the volatile keyword.
- LED state switching using HAL_GPIO_TogglePin().
- Continuous main loop execution without HAL_Delay().

## Hardware and Software

| Component | Description |
|---|---|
| Development Board | STM32 NUCLEO-F411RE |
| Microcontroller | STM32F411RET6 |
| Processor | ARM Cortex-M4 |
| Maximum CPU Frequency | 100 MHz |
| Flash Memory | 512 KB |
| SRAM | 128 KB |
| Programming Language | C |
| Development Environment | STM32CubeIDE |
| Configuration Tool | STM32CubeMX |
| Driver Library | STM32 HAL |

## GPIO Configuration

| Pin | Configuration | Function |
|---|---|---|
| PA5 | GPIO_Output | Onboard Green LED (LD2) |
| PC13 | GPIO_EXTI13 | User Button (B1) |

The EXTI line[15:10] interrupt is enabled through the NVIC configuration.

## Working Principle

1. The system initializes the required peripherals.
2. The LED remains off in the initial state.
3. Pressing the user button generates an external interrupt.
4. The interrupt callback activates the blinking mode.
5. The main loop monitors elapsed time using HAL_GetTick().
6. The LED changes its state every 4000 milliseconds.
7. Pressing the button again disables the blinking mode and turns the LED off.

## Interrupt-Based State Management

```c
volatile uint8_t led_active = 0;
uint32_t previous_time = 0;
```

The volatile keyword ensures that changes made to the shared state variable inside the interrupt callback are observed by the main execution loop.

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if(GPIO_Pin == GPIO_PIN_13)
    {
        led_active = !led_active;
    }
}
```

The interrupt callback switches the system between active and inactive blinking modes.

## Non-Blocking Timing

```c
while (1)
{
    if(led_active)
    {
        if(HAL_GetTick() - previous_time >= LED_INTERVAL_MS)
        {
            previous_time = HAL_GetTick();

            HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
        }
    }
    else
    {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
        previous_time = HAL_GetTick();
    }
}
```

Instead of using HAL_Delay(), the application calculates elapsed time using HAL_GetTick(). This approach allows the main loop to continue executing without waiting for the blinking interval to expire.

## LED Timing Configuration

| Parameter | Value |
|---|---|
| State Change Interval | 2000 ms |
| LED ON Duration | 2 seconds |
| LED OFF Duration | 2 seconds |
| Full Blinking Period | 4 seconds |

## Blocking vs. Non-Blocking Timing

| Blocking Timing | Non-Blocking Timing |
|---|---|
| HAL_Delay() | HAL_GetTick() |
| Waits until the delay expires | Continuously checks elapsed time |
| Blocks main loop execution | Allows continuous main loop execution |
| Limited main loop flexibility | Supports additional concurrent tasks |

## Embedded Systems Concepts

This project demonstrates several fundamental embedded software development concepts:

- GPIO configuration and control.
- External Interrupts (EXTI).
- Nested Vectored Interrupt Controller (NVIC).
- Interrupt Service Routines (ISR).
- HAL callback functions.
- Volatile variables.
- Software-based timing.
- Non-blocking programming.
- Event-driven architecture.
- Basic state management.

## Future Improvements

- [ ] Software-based button debouncing.
- [ ] Hardware timer-based LED blinking.
- [ ] Timer interrupt integration.
- [ ] Short and long button press detection.
- [ ] Multiple LED operating modes.
- [ ] Finite State Machine (FSM) implementation.
- [ ] Modular embedded software architecture.
- [ ] Low-power mode integration.

## Author

**Yunus Yıldız**

Embedded Systems and C Programming

