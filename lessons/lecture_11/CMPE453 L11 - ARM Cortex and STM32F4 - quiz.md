---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L11 - ARM Cortex and STM32F4
type: quiz
questions: 13
---

# CMPE453 L11 - ARM Cortex and STM32F4 - quiz

Lesson note: [[CMPE453 L11 - ARM Cortex and STM32F4]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. Introduction to ARM and silicon licensing (slides 2-3)

### Q1 (slide 2)

Fill in the blanks for ARM's embedded processor architecture: ARM uses a `_____`-bit `_____` instruction set with over `_____`% embedded market share, driven by three core engineering advantages: (1) `_____`, (2) `_____`, and (3) `_____`.

> [!success]- Answer
> - **Architecture & market:** **32-bit** embedded **RISC** architecture with **>80%** overall embedded market share (>99% mobile/tablets, >75% automotive).
> - **Three core advantages:** **(1) High performance**, **(2) low power consumption**, and **(3) low system cost**.

### Q2 (slide 3)

![[cmpe453_lecture_11_lecture11_arm_p003.jpg]]

Explain why STMicroelectronics (`STM32`), NXP (`LPC`), TI (`TM4C`), Nordic (`nRF52`), and Infineon (`XMC`) all execute the same ARM Cortex-M instruction set yet have different peripheral registers, and explain how the **ESP32** differs from all of them.

> [!success]- Answer
> - **IP licensing model:** ARM designs and licenses **CPU core IP** without fabricating chips; each silicon vendor wraps the licensed Cortex-M core with its own Flash, SRAM, timers, and peripheral registers.
> - **ESP32 contrast:** ESP32 does **not** use an ARM core (it uses Xtensa or RISC-V cores) and is chosen primarily for its **built-in Wi-Fi and Bluetooth**.

## 2. STM32F407G-DISC1 board and STM32F407VGT6 package (slides 4-5)

### Q3 (slide 4)

![[cmpe453_lecture_11_lecture11_arm_p004.jpg]]

Fill in the blanks for our ARM lab platform: the board order code is `_____` (common name `_____`), the microcontroller part number is `_____`, and the suffixes `V` and `G` encode `_____` and `_____`, respectively.

> [!success]- Answer
> - **Board:** Order code **`STM32F407G-DISC1`**, commonly called **`STM32F4DISCOVERY`**.
> - **MCU & decode:** **`STM32F407VGT6`**, where **`V`** = **100 pins** (`LQFP100`) and **`G`** = **1024 KB (1 MB) Flash**.

### Q4 (slide 5)

![[cmpe453_lecture_11_lecture11_arm_p005.jpg]]

Expand the package name **`LQFP100`**, calculate how many pins sit on each side of the chip, and explain how a 100-pin MCU exposes far more than 100 peripheral signals (timers, UARTs, SPI, I2C, ADC).

> [!success]- Answer
> - **Package decode:** **`LQFP100`** = **Low-Profile Quad Flat Package, 100 pins** — flat surface-mount package with pins on all **4 perimeter sides**, giving $100 / 4 = \mathbf{25\text{ pins per side}}$.
> - **Pin multiplexing:** Software multiplexes each physical GPIO pin among multiple alternate peripheral functions (e.g., `PD12` can serve as `GPIO_Output`, `GPIO_EXTI12`, `TIM4_CH1`, or `USART3_RTS`).

## 3. Project files (`.ioc`, `.ld`), memory map, and CCM RAM (slide 6)

### Q5 (slide 6)

![[cmpe453_lecture_11_lecture11_arm_p006.jpg]]

Using slide 6's `STM32CubeIDE` project structure and `STM32F407VGTX_FLASH.ld`: (a) distinguish the roles of `.ioc` and `.ld`; (b) fill in the start address, size, and access permissions for `FLASH`, `RAM`, and `CCMRAM`, plus the total on-chip RAM.

> [!success]- Answer
> - **(a) Project files:** **`.ioc`** stores STM32CubeMX's visual pinout/clock/peripheral configuration; **`.ld`** is the linker script defining physical memory regions and placement.
> - **(b) Memory map:** **`FLASH`** = `0x08000000`, `1024 KB`, `(rx)`; **`RAM`** = `0x20000000`, `128 KB`, `(xrw)`; **`CCMRAM`** = `0x10000000`, `64 KB`, `(xrw)`.
> - **Total RAM:** $128\text{ KB} + 64\text{ KB} = \mathbf{192\text{ KB}}$ (stack top `_estack = 0x20020000`).

### Q6 (slide 6)

![[cmpe453_lecture_11_lecture11_arm_p006.jpg]]

A developer places an ADC DMA capture buffer inside **CCM RAM (`0x10000000`)** on the `STM32F407`, and every DMA transfer fails. Explain the exact hardware bus reason and state the fix.

> [!success]- Answer
> - **Hardware bus reason:** **CCM RAM** (64 KB Core Coupled Memory) sits inside the MCU wired **directly to the Cortex-M4 CPU core**, **not** to the AHB bus matrix used by DMA controllers, so **DMA cannot read or write CCM RAM**.
> - **Fix:** Relocate all DMA buffers (ADC, UART, SPI) into main **`RAM`** (`0x20000000`, 128 KB), reserving `CCMRAM` for fast CPU-only stacks or DSP scratchpads.

## 4. Board pinout: User button, LEDs, and onboard peripherals (slide 7)

### Q7 (slide 7)

![[cmpe453_lecture_11_lecture11_arm_p007.jpg]]

Complete the exact `STM32F407G-DISC1` user I/O pinout: blue User button `B1` = `_____`; four Port D user LEDs: `PD12` = `_____` (`_____`), `PD13` = `_____` (`_____`), `PD14` = `_____` (`_____`), `PD15` = `_____` (`_____`).

> [!success]- Answer
> - **Blue User button (`B1`):** **`PA0`** (`PA0-WKUP`).
> - **Port D user LEDs:** `PD12` = **`LD4` (Green)**, `PD13` = **`LD3` (Orange)**, `PD14` = **`LD5` (Red)**, `PD15` = **`LD6` (Blue)**.
> - **Watch out:** Notice the non-monotonic swap on `PD12`/`PD13` (`LD4` comes before `LD3`).

## 5. ARM Cortex profiles (M, A, R) and Cortex-M sub-families (slide 8)

### Q8 (slide 8)

![[cmpe453_lecture_11_lecture11_arm_p008.jpg]]

Match each embedded system to the appropriate ARM Cortex profile (**Cortex-A**, **Cortex-R**, or **Cortex-M**) and justify each choice: (1) a Raspberry Pi running Linux, (2) an automotive airbag / avionics hard real-time controller, and (3) an IoT microcontroller node like `STM32F407`.

> [!success]- Answer
> - **(1) Raspberry Pi / Linux $\to$ Cortex-A (Application):** includes an MMU and high throughput for rich operating systems (Linux, Android, iOS).
> - **(2) Airbag / avionics $\to$ Cortex-R (Real-Time):** deterministic, fault-tolerant hard real-time execution for safety-critical control.
> - **(3) `STM32F407` IoT node $\to$ Cortex-M (Microcontroller):** low power, deterministic NVIC interrupts, no MMU, optimized for embedded control.

### Q9 (slide 8)

State the two major hardware features that **Cortex-M4** adds over **Cortex-M3**, and confirm whether our lab `STM32F407` includes the hardware FPU.

> [!success]- Answer
> - **Cortex-M4 additions over Cortex-M3:** **(1) DSP instructions** (SIMD / single-cycle MAC) and **(2) an optional single-precision Floating-Point Unit (FPU)**.
> - **Our lab MCU:** **Yes** — the `STM32F407VGT6` is a **Cortex-M4F** that includes the hardware single-precision FPU.

## 6. Hardware peripherals on the STM32F407G-DISC1 board (slide 9)

### Q10 (slide 9)

![[cmpe453_lecture_11_lecture11_arm_p009.jpg]]

State the Flash and total RAM capacities of the `STM32F407VGT6`, and explain what dual-role capability **USB OTG FS** provides compared with a device-only USB microcontroller.

> [!success]- Answer
> - **Memory capacities:** **1 MB (1024 KB) Flash** and **192 KB total RAM** (`128 KB` main SRAM + `64 KB` CCM RAM).
> - **USB OTG FS (On-The-Go Full Speed):** Supports **dual-role operation**, letting the board act as either a **USB Host (master)** (e.g., reading a USB flash drive) or a **USB Device (slave)** (e.g., connecting as a serial/HID peripheral to a PC).

### Q11 (slide 9)

![[cmpe453_lecture_11_lecture11_arm_p009.jpg]]

The `STM32F407G-DISC1` carries **8 LEDs** (`LD1`–`LD8`) and onboard motion/audio peripherals. (a) Separate the 4 user LEDs from the 4 status LEDs (`LD1`, `LD2`, `LD7`, `LD8`) by function. (b) List the three onboard MEMS/audio hardware blocks.

> [!success]- Answer
> - **(a) LEDs:** User LEDs = **`LD3`–`LD6`** (orange, green, red, blue on `PD12`–`PD15`); status LEDs = **`LD1`** (ST-LINK USB comm), **`LD2`** (3.3 V power), **`LD7`** (USB OTG `VBUS`), **`LD8`** (USB OTG over-current).
> - **(b) Onboard MEMS & audio blocks:** **(1) MEMS 3-axis accelerometer**, **(2) MEMS omni-directional digital microphone**, and **(3) `CS43L22` audio DAC with Class-D speaker driver** (3.5 mm jack).

## 7. Connectors, ST-LINK/V2-A debugger, IDEs, and Cube software (slides 10-11)

### Q12 (slide 10)

![[cmpe453_lecture_11_lecture11_arm_p010.jpg]]

List the **three** USB re-enumeration interfaces exposed over a single USB cable by the on-board **`ST-LINK/V2-A`** debugger/programmer, and name ST's free all-in-one IDE.

> [!success]- Answer
> - **Three ST-LINK/V2-A USB interfaces:** **(1) Mass storage** (drag-and-drop flashing), **(2) Virtual COM port** (serial terminal), and **(3) Debug port** (SWD hardware breakpoints, stepping, register watch).
> - **ST's free IDE:** **`STM32CubeIDE`** (bundles CubeMX + `arm-none-eabi-gcc` + GDB; alternatives include Keil MDK-ARM and IAR Embedded Workbench).

### Q13 (slide 11)

![[cmpe453_lecture_11_lecture11_arm_p011.jpg]]

Contrast **`STM32CubeMX`** and **`STM32CubeF4`** across four criteria: (a) tool vs library, (b) STM32 family scope, (c) GUI and C code generation, and (d) which one provides `HAL_GPIO_WritePin()`.

> [!success]- Answer
> - **`STM32CubeMX`:** A **multi-family GUI tool** (spans many STM32 series) that visually configures pins/clocks/peripherals and **generates C initialization code** (`.ioc` workflow).
> - **`STM32CubeF4`:** An **STM32F4-only firmware library/package** with **no GUI** and **no code generation** that supplies the **HAL/LL driver source code** (including **`HAL_GPIO_WritePin()`**), middleware, and examples linked into the project.
