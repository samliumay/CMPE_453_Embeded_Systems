---
course: CMPE 453 Embedded Systems
lecture: 11
title: "ARM Cortex and STM32F4: Cortex-M4 architecture, STM32F407G-DISC1 and Cube tools"
tags: [cmpe453, lecture]
slides: lectures/lecture_11/Lecture11_ARM.pdf
---
# CMPE 453 · Lecture 11 · ARM Cortex and STM32F4

> [!summary] In short
> - **ARM** designs and licenses 32-bit embedded **RISC** processor cores (>80% of the embedded market, >99% of mobile phones/tablets, >75% of automotive). Silicon vendors such as **STMicroelectronics (STM32)**, NXP, TI, Nordic, and Infineon license ARM cores and wrap their own memory and peripherals around them. (**ESP32** is not ARM; it stands out for built-in Wi-Fi and Bluetooth.)
> - The ARM Cortex family splits into three profiles: **Cortex-M** (Microcontrollers, our lab board), **Cortex-A** (Application processors running Linux/Android), and **Cortex-R** (Hard real-time safety-critical systems like avionics and automotive safety).
> - Within Cortex-M (**M0** small/low-cost, **M3** general-purpose, **M4** DSP instructions + optional FPU), our lab board uses a **Cortex-M4 with FPU**.
> - Our board is the **STM32F407G-DISC1** (**STM32F4DISCOVERY**), built around the **STM32F407VGT6** in an **LQFP100** package (Low-Profile Quad Flat Package, 4 sides, 100 pins = 25 per side), featuring **1 MB Flash** and **192 KB RAM** (`128 KB` main SRAM + `64 KB` **CCM RAM**).
> - **CCM RAM** (Core Coupled Memory, at `0x10000000`) is physically inside the STM32F407 and tied directly to the CPU core, not to all system buses, so **DMA cannot access CCM RAM**.
> - Key board pins: **Blue User button (`B1`)** on **`PA0`**, and four user LEDs on Port D: **`PD12` = `LD4` (green)**, **`PD13` = `LD3` (orange)**, **`PD14` = `LD5` (red)**, **`PD15` = `LD6` (blue)** (8 LEDs total on the board).
> - The board includes **USB OTG FS** (dual-role Host or Device), a MEMS 3-axis accelerometer, a MEMS digital microphone, an audio DAC with Class-D speaker driver, and an on-board **ST-LINK/V2-A** debugger (mass storage, Virtual COM port, and debug port).
> - **STM32CubeMX** is the GUI configuration and C code-generation tool (covers many STM32 families, `.ioc` file); **STM32CubeF4** is the STM32F4-specific firmware library package (HAL, LL drivers, middleware, examples; no GUI) called by CubeMX-generated code.

## 1. Introduction to ARM and silicon licensing (slides 2-3)
![[cmpe453_lecture_11_lecture11_arm_p002.jpg]]
![[cmpe453_lecture_11_lecture11_arm_p003.jpg]]

**Notes.** For Lectures 0 through 10, this course focused on 8-bit **AVR** microcontrollers (ATmega328P / Arduino Uno). Starting in Lecture 11, we move up to 32-bit **ARM Cortex-M** microcontrollers (STM32F4).

**Why ARM dominates embedded computing (slide 2).** ARM is the leading provider of **32-bit embedded RISC** (Reduced Instruction Set Computer) processor architectures:
- Market share: **>80%** overall in 32-bit embedded RISC (**>99%** of smartphones and tablets, **>75%** in automotive).
- Core engineering strengths: **high performance**, **low power consumption**, and **low system cost**.
- Target domains:
  - Embedded real-time systems.
  - Automotive (**CAN** bus support), industrial control, and networking.
  - Secure applications (smartcards, SIM cards).
  - Open platforms running full operating systems (Linux, Android).

**ARM's IP licensing business model (slide 3).** ARM does **not** manufacture silicon chips itself. Instead, ARM designs the CPU core (instruction set, pipeline, interrupt controller) and licenses that core to semiconductor manufacturers, who build complete MCUs by adding Flash, SRAM, timers, ADCs, and communication peripherals:

| Manufacturer | ARM Cortex-M MCU families | Note |
|---|---|---|
| **STMicroelectronics** | **STM32** | Used in our lab (`STM32F407`) |
| **NXP** | LPC, i.MX RT | Formerly Philips Semiconductors |
| **Texas Instruments (TI)** | TM4C, MSPM0 | Industrial and low-power lines |
| **Nordic Semiconductor** | nRF52, nRF53 | Wireless / BLE SoCs |
| **Infineon** | XMC series | Industrial and power control |

**What about ESP32? (slide 3).** Espressif's popular **ESP32** does **not** use an ARM core (classic ESP32 / S2 / S3 use Tensilica **Xtensa** cores, and newer ESP32-C3 / C6 / H2 use **RISC-V** cores). Its main appeal in IoT projects is having **built-in Wi-Fi and Bluetooth** on the same chip.

> [!warning] Watch out
> Bullet 1 of slide 2 states *"Current low-end ARM core (ARM Cortex-M or ARM Cortex-R) are for applications like digital mobile phones."* In modern smartphones, the **main application processor** running Android or iOS is actually **Cortex-A** (as slide 8 correctly shows). Inside a phone, **Cortex-R** is used in the cellular baseband/modem for hard real-time radio timing, and **Cortex-M** runs low-power sensor hubs and power management.

> [!question]- Check (slide 2): (a) What kind of processor architecture is ARM (bit width and ISA style), and what are its three main engineering advantages listed on slide 2? (b) Inside a modern smartphone, which Cortex profile runs the main OS (Android/iOS) versus the cellular modem and sensor hub?
> (a) **32-bit RISC** architecture. Three main advantages: **high performance**, **low power consumption**, and **low system cost**.
> (b) **Cortex-A** runs the main smartphone OS (Android/iOS), **Cortex-R** handles hard real-time tasks like the cellular baseband modem, and **Cortex-M** handles low-power helper tasks like sensor hubs and power management.

> [!question]- Check (slide 3): (a) Why do companies like STMicroelectronics, NXP, TI, Nordic, and Infineon all sell ARM Cortex-M microcontrollers with different peripheral sets? (b) Does the ESP32 use an ARM Cortex-M core, and what built-in hardware makes it popular?
> (a) ARM does not fabricate chips; it **licenses the CPU core** to semiconductor vendors, who combine that standard Cortex-M core with their own Flash, RAM, and custom peripherals.
> (b) **No**, the ESP32 does not use an ARM core (it uses Xtensa or RISC-V). It is popular because it integrates **built-in Wi-Fi and Bluetooth**.

## 2. STM32F407G-DISC1 board and STM32F407VGT6 package (slides 4-5)
![[cmpe453_lecture_11_lecture11_arm_p004.jpg]]
![[cmpe453_lecture_11_lecture11_arm_p005.jpg]]

**Notes.** Our ARM hardware platform for the course is the **STM32F407G-DISC1** development board, widely known as the **STM32F4DISCOVERY** board (slide 4). At the center of the board sits the square black microcontroller: **`STM32F407VGT6`**.

**Package type: `LQFP100` (slide 5).**
- **LQFP** stands for **Low-Profile Quad Flat Package**.
- **Low-profile / Flat:** thin surface-mount package that lies flat on the PCB.
- **Quad:** pins extend along all **4 sides** of the square chip.
- **`100`:** **100 pins total** (**25 pins per side**).

Look at the popup menu on pin **`PD12`** in the bottom-right corner of slide 5 (from STM32CubeMX). Just like AVR pins (where `PD6` can be GPIO or `OC0A` or `PCINT22`), each STM32 GPIO pin is **heavily multiplexed** and can be configured for one of many roles: `GPIO_Input`, `GPIO_Output`, `GPIO_Analog`, `GPIO_EXTI12`, `TIM4_CH1` (timer PWM channel), `USART3_RTS`, `FSMC_A17`, `EVENTOUT`, and more. Around the chip you also see power and system pins: `VDD`/`VSS` (digital power/ground), `VDDA`/`VSSA` (analog power/ground), `VBAT` (backup battery for RTC), `NRST` (active-low reset), `BOOT0` (boot mode selector), and `VCAP` (internal voltage regulator decoupling capacitors).

> [!info] Decoding the part number `STM32F407VGT6` (beyond the slides)
> Every character in an STM32 part number encodes a hardware spec:
> - **`STM32`**: 32-bit ARM Cortex-M MCU from STMicroelectronics
> - **`F4`**: High-performance Cortex-M4 foundation line (up to 168 MHz on F407)
> - **`07`**: Product line (adds Ethernet MAC, USB OTG HS/FS, camera interface)
> - **`V`**: Pin count = **100 pins** (`C` = 48, `R` = 64, `V` = 100, `Z` = 144)
> - **`G`**: Flash size = **1024 KB (1 MB)** (`E` = 512 KB, `G` = 1 MB)
> - **`T`**: Package = **LQFP**
> - **`6`**: Temperature range = industrial (**-40 °C to +85 °C**)

> [!question]- Check (slide 4): What are (a) the official board order code and common name of our ARM lab board, and (b) the exact part number of the microcontroller at the heart of the board?
> (a) Official order code: **`STM32F407G-DISC1`**; common name: **`STM32F4DISCOVERY`**.
> (b) Microcontroller part number: **`STM32F407VGT6`**.

> [!question]- Check (slide 5): (a) Expand `LQFP100` and state how many sides have pins and how many pins sit on each side. (b) Using the `PD12` popup on slide 5, explain why a 100-pin MCU can still support dozens of timers, UARTs, SPI, I2C, ADCs, and memory buses.
> (a) **Low-Profile Quad Flat Package, 100 pins**: pins sit on all **4 sides**, with $100 / 4 = \mathbf{25\ \text{pins per side}}$.
> (b) Almost every GPIO pin is **multiplexed** with multiple alternate functions (for example, `PD12` can serve as `GPIO_Output`, `GPIO_Input`, `GPIO_EXTI12`, `TIM4_CH1`, `USART3_RTS`, or `FSMC_A17`), and software selects which function is connected to the pin.

## 3. Project files (`.ioc`, `.ld`), memory map, and CCM RAM (slide 6)
![[cmpe453_lecture_11_lecture11_arm_p006.jpg]]

**Notes.** Slide 6 shows two critical non-C files inside an STM32CubeIDE project (`Blink_forMCU`):

1. **`.ioc` file (I/O Configuration file)**, e.g., `Blink_forMCU.ioc`:
   - Stores your graphical pinout, clock tree, and peripheral settings from STM32CubeMX. Re-opening `.ioc` lets you change pins or clocks and regenerate initialization C code without rewriting everything by hand.
2. **`.ld` file (Linker Description / Linker Script)**, e.g., `STM32F407VGTX_FLASH.ld` and `STM32F407VGTX_RAM.ld`:
   - Tells the linker **where in the MCU's 32-bit address space** to place program instructions (`.text`), constants (`.rodata`), variables (`.data`, `.bss`), the heap, and the stack.

Look at the `MEMORY` block of `STM32F407VGTX_FLASH.ld` on slide 6:

```ld
_estack = ORIGIN(RAM) + LENGTH(RAM);    /* end of "RAM" Ram type memory */
_Min_Heap_Size  = 0x200;                /* required amount of heap  (512 B)  */
_Min_Stack_Size = 0x400;                /* required amount of stack (1024 B) */

/* Memories definition */
MEMORY
{
  CCMRAM (xrw) : ORIGIN = 0x10000000, LENGTH = 64K
  RAM    (xrw) : ORIGIN = 0x20000000, LENGTH = 128K
  FLASH  (rx)  : ORIGIN = 0x8000000,  LENGTH = 1024K
}
```

| Region | Permissions | Start address (`ORIGIN`) | Size (`LENGTH`) | Role |
|---|---|---|---|---|
| `CCMRAM` | `xrw` (exec, read, write) | `0x10000000` | `64 KB` | Core Coupled Memory RAM (CPU-only, zero bus contention) |
| `RAM` | `xrw` (exec, read, write) | `0x20000000` | `128 KB` | Main SRAM (accessible by both CPU and DMA; holds stack/heap by default) |
| `FLASH` | `rx` (read, execute) | `0x08000000` | `1024 KB` (`1 MB`) | Non-volatile program memory (code + constant data) |

Notice how the memory sizes add up to slide 9's datasheet headline:
- **Total Flash** $= 1024\ \text{KB} = \mathbf{1\ \text{MB}}$.
- **Total RAM** $= 128\ \text{KB} + 64\ \text{KB} = \mathbf{192\ \text{KB}}$.
- `_estack` starts at the top of `RAM` (`0x20000000 + 0x20000 = 0x20020000`) because the ARM Cortex-M stack grows **downward** toward lower addresses.

**Why DMA cannot access CCM RAM (slide 6).**
- **CCM RAM (Core Coupled Memory RAM)** is physically inside the STM32F407 MCU, wired directly to the Cortex-M4 core's data bus for fast, wait-state-free CPU access without competing with peripherals.
- However, CCM RAM is **not connected to all of the MCU's internal buses** (specifically, it is not on the AHB bus matrix reachable by the DMA controllers).
- Therefore, **DMA cannot read from or write to CCM RAM**. Any buffer used with DMA (such as UART, SPI, I2S audio, or ADC DMA buffers) **must** be placed in main **`RAM`** (`0x20000000`), whereas CPU-only structures (like stacks, lookup tables, or DSP scratchpads) are ideal candidates for CCM RAM.

> [!info] STM32F407 vs ATmega328P memory scale (beyond the slides)
> Compare what we are upgrading from:
> | Spec | ATmega328P (Arduino Uno) | STM32F407VGT6 (Discovery) | Scale factor |
> |---|---|---|---|
> | CPU width & clock | 8-bit AVR, 16 MHz | 32-bit ARM Cortex-M4F, up to 168 MHz | 4x width, ~10.5x clock |
> | Flash | 32 KB | 1024 KB (1 MB) | 32x |
> | SRAM | 2 KB | 192 KB (128 KB SRAM + 64 KB CCM) | 96x |
> | Hardware FPU | None | Single-precision FPU | Hardware `float` |

> [!question]- Check (slide 6, project files): Using the linker script on slide 6: (a) What is the difference between a `.ioc` file and a `.ld` file? (b) Compute the total on-chip RAM (`RAM + CCMRAM`) and explain why `FLASH` has permissions `(rx)` instead of `(xrw)`.
> (a) The **`.ioc`** file stores the graphical CubeMX hardware/pin/clock configuration used to generate C init code. The **`.ld`** linker script tells the linker the exact memory addresses and sizes (`ORIGIN`, `LENGTH`) where code, data, heap, and stack must be placed in memory.
> (b) Total RAM $= 128\ \text{KB} + 64\ \text{KB} = \mathbf{192\ \text{KB}}$. `FLASH` is marked `(rx)` (read + execute, no normal write) because program code and constants live in non-volatile Flash that cannot be overwritten by ordinary C variable stores during runtime.

> [!question]- Check (slide 6, CCM RAM and DMA): A student places an ADC capture buffer in `CCMRAM` (`0x10000000`) and configures DMA to fill it automatically from the ADC peripheral. Why does this fail, and how should the student fix it?
> **CCM RAM is not connected to all of the MCU's buses** (specifically the bus matrix used by the DMA controller), so **DMA cannot access CCM RAM**. Fix: place the DMA buffer in main **`RAM`** (`0x20000000`, 128 KB), and reserve `CCMRAM` for CPU-only data (such as stack or fast computation variables).

## 4. Board pinout: User button, LEDs, and onboard peripherals (slide 7)
![[cmpe453_lecture_11_lecture11_arm_p007.jpg]]

**Notes.** Slide 7 shows the STM32CubeMX pinout pre-configured for the **STM32F407G-DISC1** board. Memorize the two things you use in almost every starter lab:

1. **Blue User Push Button (`B1`):** connected to **`PA0`** (`PA0-WKUP`), shown in green as `GPIO_EXTI0` (can be read as a regular `GPIO_Input` or used as external interrupt line 0 / wakeup pin).
2. **Four User LEDs (`LD3` to `LD6`)** arranged in a compass diamond on Port D (`PD12` to `PD15`):

| Pin | Board LED label | Color | Compass position (board view) |
|---|---|---|---|
| **`PD12`** | **`LD4`** | **Green** | West / left |
| **`PD13`** | **`LD3`** | **Orange** | North / top |
| **`PD14`** | **`LD5`** | **Red** | East / right |
| **`PD15`** | **`LD6`** | **Blue** | South / bottom |

Also visible on the slide 7 CubeMX pinout are the pins reserved for onboard peripherals (avoid reassigning them if you use those peripherals):
- **3-axis MEMS accelerometer (`LIS302DL` / `LIS3DSH`):** `SPI1` on `PA5` (`SCK`), `PA6` (`MISO`), `PA7` (`MOSI`), chip select `PE3`, interrupt `PE1`.
- **Digital MEMS microphone (`MP45DT02`):** `PB10` (`CLK_IN`), `PC3` (`PDM_OUT`).
- **Audio DAC (`CS43L22`):** `I2C1` control on `PB6` (`SCL`), `PB9` (`SDA`), reset `PD4`; `I2S3` audio stream on `PA4`, `PC7`, `PC10`, `PC12`.
- **USB OTG FS:** `PA9` (`VBUS`), `PA10` (`ID`), `PA11` (`DM`), `PA12` (`DP`), power switch `PC0`, over-current `PD5`.
- **SWD debugger (ST-LINK):** `PA13` (`SWDIO`), `PA14` (`SWCLK`), `PB3` (`SWO`).

> [!warning] Watch out
> Look closely at the numbering of `PD12` and `PD13`: **`PD12` is `LD4` (Green)** and **`PD13` is `LD3` (Orange)**! The LED numbers (`LD4`, `LD3`, `LD5`, `LD6`) are **not** in strictly increasing order from `PD12` to `PD15`. Double-check the pin-to-color mapping before writing `HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12, ...)`.

> [!question]- Check (slide 7): Using the STM32F407G-DISC1 CubeMX pinout on slide 7: (a) Which GPIO pin is wired to the blue User push button `B1`? (b) Match all four Port D pins (`PD12`, `PD13`, `PD14`, `PD15`) to their exact LED label (`LD3` to `LD6`) and color.
> (a) **`PA0`** (`PA0-WKUP`, configurable as `GPIO_Input` or `GPIO_EXTI0`).
> (b) `PD12` = **`LD4` (Green)**, `PD13` = **`LD3` (Orange)**, `PD14` = **`LD5` (Red)**, `PD15` = **`LD6` (Blue)** (notice `LD4` and `LD3` are swapped relative to pin number!).

## 5. ARM Cortex profiles (M, A, R) and Cortex-M sub-families (slide 8)
![[cmpe453_lecture_11_lecture11_arm_p008.jpg]]

**Notes.** ARM divides its Cortex processor lineup into **three distinct architectural profiles**:

| Profile | Stands for | Typical applications | Key architectural trait (beyond the slides) |
|---|---|---|---|
| **Cortex-M** *(our board)* | **Microcontroller** | Embedded systems, IoT, industrial control, automotive, consumer electronics | Low power, fast deterministic interrupts (NVIC), no MMU |
| **Cortex-A** | **Application** | Smartphones, tablets, Linux systems, Raspberry Pi-class devices | Full **MMU** (virtual memory) to run rich OSes (Linux, Android) |
| **Cortex-R** | **Real-time** | Hard real-time systems: automotive safety (ABS, airbags), hard disk controllers, avionics, defence | Deterministic response + high reliability (ECC memory, dual-core lockstep) |

**Inside the Cortex-M family (slide 8):**
- **Cortex-M0:** Smallest, lowest-cost, ultra-low-power microcontrollers (minimal gate count and instruction set).
- **Cortex-M3:** General-purpose 32-bit microcontrollers (full Thumb-2 instruction set, hardware divide, bit-field ops).
- **Cortex-M4:** Builds on Cortex-M3 by adding **DSP (Digital Signal Processing) instructions** (single-cycle MAC, SIMD) and an **optional hardware FPU (Floating Point Unit)**.
- **Our `STM32F407` includes the hardware FPU** (often written **Cortex-M4F**). That means single-precision `float` arithmetic runs directly in hardware instructions instead of slow software emulation libraries.

> [!question]- Check (slide 8, profiles): Match each target system to the most suitable ARM Cortex profile (`Cortex-M`, `Cortex-A`, or `Cortex-R`): (a) a Raspberry Pi running Debian Linux, (b) an aircraft flight-control / automotive airbag controller requiring hard real-time safety guarantees, and (c) a battery-powered IoT sensor node or our STM32F4DISCOVERY board.
> (a) **Cortex-A** (Application profile, built for rich OSes like Linux).
> (b) **Cortex-R** (Real-time profile, built for hard real-time safety-critical systems like avionics and automotive safety).
> (c) **Cortex-M** (Microcontroller profile, built for embedded/IoT control).

> [!question]- Check (slide 8, Cortex-M sub-families): How does **Cortex-M4** extend **Cortex-M3**, and does our **STM32F407** chip include the optional hardware FPU?
> Cortex-M4 adds **DSP instructions** and an **optional Floating Point Unit (FPU)** on top of Cortex-M3's general-purpose core. **Yes**, our STM32F407 includes the hardware **FPU** (single-precision floating point in hardware).

## 6. Hardware peripherals on the STM32F407G-DISC1 board (slide 9)
![[cmpe453_lecture_11_lecture11_arm_p009.jpg]]

**Notes.** Slide 9 summarizes everything soldered onto the STM32F407G-DISC1 board:

- **MCU:** `STM32F407VGT6`, 32-bit Arm Cortex-M4 with FPU, **1 MB Flash**, **192 KB RAM** (128 KB main SRAM + 64 KB CCM RAM).
- **USB OTG FS (On-The-Go Full Speed):** supports **dual-role** operation. Depending on the cable/peripheral plugged into the Micro-AB connector, the STM32F407 can act either as a **USB Host (master)** (e.g., reading files from a USB thumb drive) or as a **USB Device (slave)** (e.g., presenting itself to a PC as a USB mouse, keyboard, or serial device).
- **Onboard sensors and audio:**
  - **MEMS 3-axis accelerometer** (motion / tilt / tap sensing).
  - **MEMS omni-directional digital microphone** (PDM audio input).
  - **Audio DAC with integrated Class-D speaker driver** (`CS43L22`, driving the 3.5 mm stereo jack).
- **Push buttons (2):** **User** button (blue, `PA0`) and **Reset** button (black, `NRST`).
- **Eight LEDs (`LD1` through `LD8`):**

| LED(s) | Color(s) | Function |
|---|---|---|
| **`LD1`** | Red / Green | ST-LINK USB communication status |
| **`LD2`** | Red | 3.3 V power-on indicator |
| **`LD3`, `LD4`, `LD5`, `LD6`** | Orange, Green, Red, Blue | **Four user-programmable LEDs** (`PD13`, `PD12`, `PD14`, `PD15`) |
| **`LD7`** | Green | USB OTG `VBUS` power present |
| **`LD8`** | Red | USB OTG over-current fault indicator |

> [!warning] Slide typo
> Slide 9 writes *"Allows a dual-role role swap"* (the word `role` is repeated twice). It simply means dual-role swap between USB Host (master) and USB Device (slave).

> [!question]- Check (slide 9, MCU & USB OTG): (a) State the Flash size and total RAM size of the `STM32F407VGT6`. (b) Explain what **USB OTG FS** ("On-The-Go Full Speed") lets the STM32F407 board do that a standard USB-device-only microcontroller cannot.
> (a) **1 MB (1024 KB) Flash** and **192 KB RAM** (128 KB main SRAM + 64 KB CCM RAM).
> (b) USB OTG FS enables **dual-role** operation: the board can switch between acting as a **USB Host (master)** (controlling an external USB device like a flash drive) and acting as a **USB Device (slave)** (plugged into a PC), depending on what cable or peripheral is connected.

> [!question]- Check (slide 9, LEDs & sensors): The STM32F407G-DISC1 has **8 LEDs** in total (`LD1` to `LD8`). (a) Which four are user-programmable, and what do `LD1`, `LD2`, `LD7`, and `LD8` indicate? (b) Name the three MEMS / audio hardware blocks built onto the board.
> (a) User LEDs: **`LD3` (orange), `LD4` (green), `LD5` (red), `LD6` (blue)**. Status LEDs: `LD1` (red/green) = USB communication, `LD2` (red) = 3.3 V power on, `LD7` (green) = USB OTG VBUS, `LD8` (red) = USB OTG over-current.
> (b) **MEMS 3-axis accelerometer**, **MEMS omni-directional digital microphone**, and **Audio DAC with integrated Class-D speaker driver**.

## 7. Connectors, ST-LINK/V2-A debugger, IDEs, and Cube software (slides 10-11)
![[cmpe453_lecture_11_lecture11_arm_p010.jpg]]
![[cmpe453_lecture_11_lecture11_arm_p011.jpg]]

**Notes.** **Connectors, power, debugger, and IDEs (slide 10):**
- **Board connectors:**
  - **USB Micro-AB** connector (supports USB OTG FS host and device cables).
  - **3.5 mm stereo headphone output jack** (driven by the onboard audio DAC).
  - **Flexible power supply:** power the board from **ST-LINK USB `VBUS`**, the user **USB OTG** connector, or **external power sources** (3 V / 5 V on the header pins).
- **On-board `ST-LINK/V2-A` debugger/programmer:** built right onto the lower part of the board (no external programmer box needed, unlike bare AVR chips). Through **USB re-enumeration**, a single USB cable to your PC exposes **three** interfaces:
  1. **Mass storage** (drag-and-drop `.bin` firmware flashing like a USB stick)
  2. **Virtual COM port** (USB-to-UART serial monitor)
  3. **Debug port** (SWD hardware breakpoints, single-stepping, register/memory inspection)
- **Firmware packages:** **STM32CubeF4 MCU Package** (modern HAL/LL libraries + examples) or **`STSW-STM32068`** (legacy Standard Peripheral Library).
- **Supported IDEs:** **IAR Embedded Workbench**, **Keil MDK-ARM**, and **STM32CubeIDE** (ST's free all-in-one IDE combining CubeMX + GCC + GDB).

**Free ST software: `STM32CubeMX` vs `STM32CubeF4` (slide 11).** Students often confuse these two names; slide 11 puts them side by side:

| Aspect | **STM32CubeMX** | **STM32CubeF4** |
|---|---|---|
| What is it? | Configuration and code-generation **tool** | Software **package / library** |
| Main purpose | Configure MCU pins, clocks, peripherals and generate C initialization code | Provide **HAL** (Hardware Abstraction Layer), **LL** (Low-Layer) drivers, middleware, and examples |
| Scope | **Many STM32 families** (F0, F1, F4, G4, H7, L4, ...) | **Specifically STM32F4** family |
| Has a GUI? | **Yes** | **No** |
| Generates C code? | **Yes** | **No** (it supplies the library code that CubeMX pulls into your project) |
| Example | Visually configure GPIO, UART, ADC, clock tree | Call `HAL_GPIO_WritePin()`, `HAL_UART_Transmit()` |
| How you interact with it | **Directly** (point-and-click GUI) | **Indirectly** (linked into your project and called from your C code) |

> [!info] HAL vs LL inside STM32CubeF4 (beyond the slides)
> - **HAL (Hardware Abstraction Layer):** high-level, portable C functions like `HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12, GPIO_PIN_SET);`. Easier to read and port across STM32 families, with slightly more code/CPU overhead.
> - **LL (Low-Layer):** thin inline wrappers right over the hardware registers (closer to bare-metal AVR register programming like `PORTD |= (1 << PD6);`). Faster and smaller, less portable.
> - **STM32CubeIDE** embeds the **STM32CubeMX** GUI directly inside the IDE, so editing the `.ioc` file inside CubeIDE automatically uses CubeF4 libraries to generate your project code.

> [!question]- Check (slide 10): (a) What are the three USB re-enumeration interfaces provided by the on-board **ST-LINK/V2-A** debugger/programmer? (b) Name three IDEs supported by the board, highlighting ST's free IDE.
> (a) **Mass storage** (drag-and-drop flashing), **Virtual COM port** (serial terminal), and **Debug port** (SWD step/breakpoint debugging).
> (b) **IAR Embedded Workbench**, **MDK-ARM** (Keil), and **STM32CubeIDE** (ST's free integrated IDE).

> [!question]- Check (slide 11): Contrast **STM32CubeMX** and **STM32CubeF4** on four points: (a) tool vs library, (b) STM32 family scope, (c) GUI and C code generation, and (d) whether you call `HAL_GPIO_WritePin()` from CubeMX or CubeF4.
> (a) **STM32CubeMX** is a configuration/code-generation **tool**; **STM32CubeF4** is a firmware **package/library** (HAL, LL, middleware, examples).
> (b) CubeMX covers **many STM32 families**; CubeF4 targets **STM32F4 specifically**.
> (c) CubeMX **has a GUI and generates C initialization code**; CubeF4 has **no GUI and does not generate code** (it supplies the library files that CubeMX-generated projects use).
> (d) `HAL_GPIO_WritePin()` is part of the **STM32CubeF4** HAL library (used indirectly in your C code after CubeMX generates the project skeleton).

## Key terms
| Term | Meaning |
|---|---|
| ARM | 32-bit embedded RISC architecture licensed as IP to silicon vendors (ST, NXP, TI, Nordic, Infineon); >80% market share |
| ESP32 | Non-ARM MCU (Xtensa or RISC-V) popular for integrated Wi-Fi and Bluetooth |
| Cortex-M / A / R | **M**: Microcontroller (our board); **A**: Application (Linux/smartphones/RPi); **R**: Hard Real-time (automotive safety, avionics, HDD) |
| Cortex-M0 / M3 / M4 | M0: small/low-cost; M3: general-purpose; M4: adds DSP instructions + optional FPU (`STM32F407` includes FPU) |
| `STM32F407G-DISC1` | Our lab board (also called `STM32F4DISCOVERY`), centered on `STM32F407VGT6` |
| `STM32F407VGT6` | 32-bit Cortex-M4F MCU, **1 MB Flash**, **192 KB RAM** (128 KB SRAM + 64 KB CCM RAM), **`LQFP100`** package |
| `LQFP100` | Low-Profile Quad Flat Package: flat surface-mount, 4 sides, 100 pins (25 pins per side) |
| `.ioc` file | STM32CubeMX I/O Configuration file storing pinout, clock tree, and peripheral setup |
| `.ld` file | Linker Description script defining `FLASH` (`0x08000000`, 1024K), `RAM` (`0x20000000`, 128K), `CCMRAM` (`0x10000000`, 64K), heap, and stack |
| CCM RAM | Core Coupled Memory RAM (64 KB inside STM32F407); fast CPU-only RAM, **not accessible by DMA** because it is not on all system buses |
| User button & LEDs | Blue User button `B1` = `PA0`; User LEDs: `PD12` = `LD4` (green), `PD13` = `LD3` (orange), `PD14` = `LD5` (red), `PD15` = `LD6` (blue) |
| Other board LEDs | `LD1` (red/green, ST-LINK USB comm), `LD2` (red, 3.3 V power), `LD7` (green, USB OTG VBUS), `LD8` (red, USB OTG over-current) |
| USB OTG FS | On-The-Go Full Speed: dual-role USB capable of acting as either Host (master) or Device (slave) |
| ST-LINK/V2-A | On-board programmer/debugger with USB re-enumeration: mass storage, Virtual COM port, and debug port |
| `STM32CubeMX` | Graphical configuration & C initialization code-generation tool spanning many STM32 families |
| `STM32CubeF4` | STM32F4-specific firmware package providing HAL/LL drivers (`HAL_GPIO_WritePin()`, `HAL_UART_Transmit()`), middleware, and examples |

## Check yourself
> [!question]- 1. Explain the difference between `FLASH`, `RAM`, and `CCMRAM` in `STM32F407VGTX_FLASH.ld` by giving each region's start address, size, permissions, and one concrete example of what should (or should not) be stored there.
> - **`FLASH`** (`0x08000000`, `1024 KB`, `rx`): stores compiled program instructions and `const` tables (persists across power loss; not writable by normal assignments).
> - **`RAM`** (`0x20000000`, `128 KB`, `xrw`): stores global/static variables, heap, stack, and **all DMA buffers** (e.g. UART/ADC/SPI DMA arrays).
> - **`CCMRAM`** (`0x10000000`, `64 KB`, `xrw`): stores CPU-only data needing fast zero-contention access (e.g. RTOS/DSP scratchpad), and **must never** hold DMA buffers because DMA cannot reach CCM RAM.

> [!question]- 2. A teammate wants to blink the **green** user LED on the STM32F407G-DISC1 whenever the **blue** user button is pressed. They configure `PD13` as output (assuming `LD3` is green) and `PC0` as input for the button. Identify both pin mistakes and give the correct pins.
> - Mistake 1: `PD13` is **`LD3` (Orange)**, not green. The **green** user LED is **`LD4` on `PD12`**.
> - Mistake 2: `PC0` is the USB OTG power-switch control pin, not the blue button. The blue User push button `B1` is on **`PA0`**.

> [!question]- 3. You are choosing an ARM processor for three products: (a) a low-cost smart light bulb dimmer, (b) a real-time audio equalizer needing fast floating-point filtering, and (c) an in-car infotainment unit running Linux with a touchscreen. Pick the best ARM Cortex core for each and justify your choice.
> (a) **Cortex-M0**: smallest, lowest-cost, ultra-low-power MCU core, plenty for simple PWM dimming.
> (b) **Cortex-M4 with FPU** (like `STM32F407`): adds DSP instructions and hardware floating-point math for fast audio filtering without needing a full OS.
> (c) **Cortex-A**: application processor with MMU designed to run full operating systems like Linux and graphical user interfaces.

> [!question]- 4. A classmate says: *"I downloaded `STM32CubeF4` so I can open its GUI, click on `PD12` to make it an output, and click Generate Code."* What is their misconception, and which tool should they actually open?
> **`STM32CubeF4` has no GUI and does not generate code**; it is the firmware package containing the STM32F4 HAL/LL drivers, middleware, and examples. To configure pins graphically and generate C initialization code, they must open **`STM32CubeMX`** (or **`STM32CubeIDE`**, which embeds CubeMX), which then pulls the driver files from `STM32CubeF4`.

> [!question]- 5. List four major hardware upgrades you gain moving from the Arduino Uno (`ATmega328P`) used in Lectures 0 to 10 to the `STM32F407G-DISC1` (`STM32F407VGT6`) introduced in Lecture 11.
> Any four of:
> 1. **32-bit ARM Cortex-M4F CPU** (with DSP instructions and **hardware FPU**) vs 8-bit AVR with no FPU.
> 2. **1 MB Flash and 192 KB RAM** (128 KB SRAM + 64 KB CCM) vs 32 KB Flash and 2 KB SRAM.
> 3. **On-board hardware debugger (`ST-LINK/V2-A`)** supporting live breakpoints/stepping over SWD, plus mass storage and Virtual COM port (Arduino Uno has only a UART bootloader without on-board hardware debug).
> 4. **Rich integrated peripherals on the board:** USB OTG FS (host + device), MEMS 3-axis accelerometer, MEMS digital microphone, and audio DAC with Class-D speaker driver.
> 5. **100-pin `LQFP100` package** with many more GPIO and multiplexed peripheral channels than the 28-pin ATmega328P.

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L10 - Pulse width modulation]]
- AVR toolchain comparison: [[CMPE453 L02.1 - AVR toolchain]]
- Interrupts context (`EXTI0` on `PA0` vs AVR `INT0`): [[CMPE453 L08 - Interrupt handling]]
- Original slides (PDF): [Lecture11_ARM.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_11/Lecture11_ARM.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_11/Lecture11_ARM.pdf`
- Quiz: [[CMPE453 L11 - ARM Cortex and STM32F4 - quiz]]

Slides not embedded: 1 (title).
