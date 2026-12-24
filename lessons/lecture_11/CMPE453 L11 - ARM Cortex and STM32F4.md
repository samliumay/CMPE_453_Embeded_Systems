---
course: CMPE 453 Embedded Systems
lecture: 11
title: "ARM Cortex and STM32F4: Cortex-M4 architecture, STM32F407G-DISC1 and Cube tools"
tags: [cmpe453, lecture]
slides: lectures/lecture_11/Lecture11_ARM.pdf
---
# CMPE 453 · Lecture 11 · ARM Cortex and STM32F4

> [!summary] In short
> - **ARM** licenses 32-bit embedded **RISC** CPU cores (>80% embedded market) to silicon vendors (**ST/STM32**, NXP, TI, Nordic, Infineon) who add memory and peripherals. **ESP32** is non-ARM (Xtensa / RISC-V), chosen for built-in Wi-Fi/BLE.
> - Three Cortex profiles: **Cortex-M** (Microcontrollers, our board), **Cortex-A** (Application OSes like Linux/Android, has MMU), **Cortex-R** (hard real-time safety-critical). Within Cortex-M, our lab MCU is a **Cortex-M4 with hardware FPU** (DSP + single-precision float).
> - Our board is the **STM32F407G-DISC1** (`STM32F4DISCOVERY`) with an **`STM32F407VGT6`** (`LQFP100`, 4 sides $\times$ 25 pins), **1 MB Flash**, and **192 KB RAM** (`128 KB` main SRAM + `64 KB` **CCM RAM**).
> - **CCM RAM** (`0x10000000`) connects directly to the Cortex-M4 core, **not** to the AHB DMA bus matrix — so **DMA cannot access CCM RAM**.
> - Key board pins: Blue User button **`B1` = `PA0`**; four user LEDs on Port D: **`PD12` = `LD4` (green)**, **`PD13` = `LD3` (orange)**, **`PD14` = `LD5` (red)**, **`PD15` = `LD6` (blue)**.
> - **STM32CubeMX** is the multi-family GUI configurator & C code generator (`.ioc`); **STM32CubeF4** is the STM32F4-specific firmware library (HAL/LL drivers, no GUI) linked into generated projects.

> [!tip] Paired Lab Connection
> This board and toolchain architecture underpins both ARM labs: **Lab 5** (**STM32F407 ARM GPIO LED Blinking**, `CMPE453_Lab05_GPIO_Section02.pdf`) configures `PA0` and Port D user LEDs `PD12`–`PD15` in `STM32CubeIDE` using `STM32CubeMX` + `STM32CubeF4`, and **Lab 6** (**PWM in STM32**, `CMPE453_Lab06_PWM_Section02.pdf`) extends those same `PD12`–`PD15` pins to hardware timer PWM (`TIM4`).

## 1. Introduction to ARM and silicon licensing (slides 2-3)

### Slide 2 · ARM 32-bit RISC dominance and domains
![[cmpe453_lecture_11_lecture11_arm_p002.jpg]]

- From Lecture 11 onward, the course transitions from 8-bit AVR (`ATmega328P`) to 32-bit **ARM Cortex-M** (`STM32F407`).
- ARM's edge rests on **high performance**, **low power**, and **low system cost** across real-time control, automotive (`CAN`), security (smartcards), and rich OS platforms.

> [!warning] Watch out
> Slide 2 bullet 1 implies Cortex-M/R run digital mobile phones. In modern smartphones, **Cortex-A** runs the main OS (Android/iOS, matching slide 8), while **Cortex-R** handles the hard real-time cellular baseband modem and **Cortex-M** runs low-power sensor hubs.

> [!question]- Check (slide 2): State ARM's ISA width/style, its three core engineering advantages, and which Cortex profile runs a smartphone's main OS vs its cellular modem and sensor hub.
> - **ISA & advantages:** **32-bit RISC** architecture prized for **high performance**, **low power consumption**, and **low system cost**.
> - **Smartphone Cortex roles:** **Cortex-A** runs the main OS (Android/iOS), **Cortex-R** runs the hard real-time cellular modem, and **Cortex-M** runs low-power sensor hubs and power management.

### Slide 3 · IP licensing model and the ESP32 contrast
![[cmpe453_lecture_11_lecture11_arm_p003.jpg]]

- ARM **designs and licenses CPU IP** without fabricating silicon; vendors (ST, NXP, TI, Nordic, Infineon) wrap the same Cortex-M core with proprietary Flash, SRAM, timers, and peripherals.
- **ESP32** is **not** ARM (uses Xtensa or RISC-V cores); its signature advantage is integrated **Wi-Fi and Bluetooth**.

> [!question]- Check (slide 3): Why do STM32, NXP LPC, and Nordic nRF52 share the same ARM instruction set yet have different peripheral registers, and why is ESP32 listed separately?
> - **IP licensing model:** ARM licenses the **CPU core** IP without fabricating chips; each silicon vendor builds its own memory map, clock tree, and peripheral registers around that Cortex-M core.
> - **Why ESP32 is separate:** **ESP32** does not use an ARM core (it uses Xtensa or RISC-V) and is chosen primarily for integrated **Wi-Fi and Bluetooth**.

## 2. STM32F407G-DISC1 board and STM32F407VGT6 package (slides 4-5)

### Slide 4 · STM32F407G-DISC1 (STM32F4DISCOVERY) overview
![[cmpe453_lecture_11_lecture11_arm_p004.jpg]]

- Board order code: **`STM32F407G-DISC1`** (common name: **`STM32F4DISCOVERY`**), built around the **`STM32F407VGT6`** MCU.
- Part-number decode: `F4` = Cortex-M4 up to 168 MHz, `V` = **100 pins**, `G` = **1024 KB (1 MB) Flash**, `T` = **LQFP**, `6` = industrial temp ($-40\,^\circ\text{C}$ to $+85\,^\circ\text{C}$).

> [!question]- Check (slide 4): Give our lab board's order code, common name, and exact MCU part number, plus what the `V` and `G` suffixes encode.
> - **Board:** Order code **`STM32F407G-DISC1`**, common name **`STM32F4DISCOVERY`**.
> - **MCU & suffix decode:** **`STM32F407VGT6`**, where **`V`** = **100 pins** (`LQFP100`) and **`G`** = **1024 KB (1 MB) Flash**.

### Slide 5 · `LQFP100` package and pin multiplexing
![[cmpe453_lecture_11_lecture11_arm_p005.jpg]]

- **`LQFP100`** = **Low-Profile Quad Flat Package, 100 pins**: flat surface-mount package with pins on all **4 sides** ($100 / 4 = 25$ pins/side).
- As the `PD12` CubeMX popup shows, each GPIO pin is heavily **multiplexed** across digital I/O, external interrupts (`EXTI12`), timers (`TIM4_CH1`), UART/FSMC, and analog roles.

> [!question]- Check (slide 5): Expand `LQFP100`, give the pin count per side, and explain how a 100-pin MCU exposes dozens of timers, UARTs, SPI, I2C, and ADC channels.
> - **Package decode:** **`LQFP100`** = **Low-Profile Quad Flat Package, 100 pins** — 4 perimeter sides with $100 / 4 = \mathbf{25\text{ pins/side}}$.
> - **Pin multiplexing:** Software maps each physical GPIO pin among multiple alternate peripheral functions (e.g., `PD12` can be `GPIO_Output`, `GPIO_EXTI12`, `TIM4_CH1`, or `USART3_RTS`).

## 3. Project files (`.ioc`, `.ld`), memory map, and CCM RAM (slide 6)

### Slide 6 · `.ioc`, `.ld` memory regions, and CCM RAM vs DMA
![[cmpe453_lecture_11_lecture11_arm_p006.jpg]]

- **`.ioc`** stores CubeMX's visual pinout/clock/peripheral setup to regenerate C init code; **`.ld`** (linker script) maps code and data into three physical regions:
  - **`FLASH`** (`0x08000000`, `1024 KB`, `rx`): non-volatile code & constants (32$\times$ ATmega328P's 32 KB).
  - **`RAM`** (`0x20000000`, `128 KB`, `xrw`): main SRAM on the AHB bus matrix — accessible by **both CPU and DMA**; `_estack` starts at `0x20020000` (stack grows downward).
  - **`CCMRAM`** (`0x10000000`, `64 KB`, `xrw`): **Core Coupled Memory** wired directly to the Cortex-M4 core (total RAM $= 128 + 64 = \mathbf{192\ \text{KB}}$, 96$\times$ Uno's 2 KB).
- **Bus-matrix rule:** Because `CCMRAM` is **not** connected to the DMA bus matrix, **DMA cannot access CCM RAM** — put ADC/UART/SPI DMA buffers in main `RAM` and save `CCMRAM` for CPU-only stacks or DSP scratchpads.

> [!question]- Check (slide 6): A student places an ADC DMA capture buffer in `CCMRAM` (`0x10000000`) and wonders why transfers fail. Explain the hardware reason and state the exact fix.
> - **Hardware bus-matrix reason:** **`CCMRAM`** (64 KB Core Coupled Memory) is wired directly to the Cortex-M4 CPU core and is **not** connected to the AHB DMA bus matrix, so DMA controllers cannot read or write it.
> - **Fix:** Relocate the ADC DMA buffer into main **`RAM`** (`0x20000000`, 128 KB), which is shared by both CPU and DMA.

## 4. Board pinout: User button, LEDs, and onboard peripherals (slide 7)

### Slide 7 · Discovery pinout (`PA0`, `PD12`–`PD15`, onboard buses)
![[cmpe453_lecture_11_lecture11_arm_p007.jpg]]

- Starter-lab pins to memorize: **Blue User button `B1` = `PA0`** (`GPIO_Input` or `GPIO_EXTI0`); **four User LEDs** form a compass on Port D: **`PD12` = `LD4` (Green, W)**, **`PD13` = `LD3` (Orange, N)**, **`PD14` = `LD5` (Red, E)**, **`PD15` = `LD6` (Blue, S)**.
- Avoid reassigning onboard peripheral pins if used: `SPI1` accelerometer (`PA5–7`, `PE3`), `I2C1`/`I2S3` audio DAC (`PB6/9`, `PA4`, `PC7/10/12`), `USB OTG` (`PA9–12`), and `SWD` debug (`PA13/14`).

> [!warning] Watch out
> Notice the numbering swap on `PD12`/`PD13`: **`PD12` is `LD4` (Green)** while **`PD13` is `LD3` (Orange)** — LED labels (`LD4, LD3, LD5, LD6`) are **not** sequential along `PD12..PD15`.

> [!question]- Check (slide 7): Fill in the exact MCU pin, LED label, and color for the blue User button and all four Port D user LEDs on `STM32F407G-DISC1`.
> - **User button:** Blue button `B1` = **`PA0`** (`PA0-WKUP`).
> - **Port D user LEDs:** `PD12` = **`LD4` (Green, W)**, `PD13` = **`LD3` (Orange, N)**, `PD14` = **`LD5` (Red, E)**, `PD15` = **`LD6` (Blue, S)** (note the non-monotonic swap on `LD4`/`LD3`).

## 5. ARM Cortex profiles (M, A, R) and Cortex-M sub-families (slide 8)

### Slide 8 · Cortex-M, Cortex-A, Cortex-R and Cortex-M4F
![[cmpe453_lecture_11_lecture11_arm_p008.jpg]]

- **Three profiles:** **Cortex-M** (Microcontrollers: low power, deterministic NVIC interrupts, no MMU), **Cortex-A** (Application: MMU for Linux/Android/RPi), **Cortex-R** (Hard Real-Time: safety-critical avionics, ABS/airbags, HDD controllers).
- **Cortex-M progression:** `M0` (smallest/lowest cost) $\to$ `M3` (general-purpose 32-bit) $\to$ **`M4`** (adds **DSP instructions** + optional **hardware FPU**). Our `STM32F407` is a **Cortex-M4F** (hardware single-precision `float`).

> [!question]- Check (slide 8): Match a Linux infotainment screen, an automotive airbag controller, and a real-time floating-point audio equalizer to the best Cortex core (`A`, `R`, `M0`, `M3`, or `M4F`), and state what `M4` adds over `M3`.
> - **Core matching:** Linux infotainment screen $\to$ **Cortex-A** (MMU); automotive airbag controller $\to$ **Cortex-R** (hard real-time safety); floating-point audio equalizer $\to$ **Cortex-M4F**.
> - **Cortex-M4 vs Cortex-M3:** Cortex-M4 adds **DSP instructions** and an **optional hardware FPU** (included on our `STM32F407`).

## 6. Hardware peripherals on the STM32F407G-DISC1 board (slide 9)

### Slide 9 · Onboard sensors, USB OTG FS, and all 8 LEDs
![[cmpe453_lecture_11_lecture11_arm_p009.jpg]]

- **USB OTG FS** enables **dual-role** operation: the board acts as either **USB Host** (e.g., reading a flash drive) or **USB Device** (e.g., USB mouse/serial to a PC).
- **Onboard audio & motion:** MEMS 3-axis accelerometer, MEMS digital microphone, and `CS43L22` audio DAC with Class-D speaker driver (3.5 mm jack).
- **8 LEDs total:** `LD3–LD6` (user LEDs), plus status LEDs `LD1` (ST-LINK USB comm), `LD2` (3.3 V power), `LD7` (OTG `VBUS`), `LD8` (OTG over-current). Two buttons: **User** (blue, `PA0`) and **Reset** (black, `NRST`).

> [!warning] Slide typo
> Slide 9 writes *"Allows a dual-role role swap"* (duplicate word `role`); it simply refers to swapping between USB Host (master) and USB Device (slave).

> [!question]- Check (slide 9): (a) What capability does **USB OTG FS** add over a device-only USB MCU? (b) Distinguish the 4 user LEDs from the 4 status LEDs (`LD1`, `LD2`, `LD7`, `LD8`).
> - **(a) USB OTG FS:** Adds **dual-role** operation, allowing the board to act as either a **USB Host (master)** or a **USB Device (slave)**.
> - **(b) 8 onboard LEDs:** User LEDs = **`LD3`–`LD6`** (`PD12`–`PD15`); status LEDs = **`LD1`** (ST-LINK USB comm), **`LD2`** (3.3 V power), **`LD7`** (OTG `VBUS`), and **`LD8`** (OTG over-current).

## 7. Connectors, ST-LINK/V2-A debugger, IDEs, and Cube software (slides 10-11)

### Slide 10 · Power, on-board `ST-LINK/V2-A`, and IDEs
![[cmpe453_lecture_11_lecture11_arm_p010.jpg]]

- Built-in **`ST-LINK/V2-A`** removes the need for an external programmer and re-enumerates over one USB cable as **three interfaces**: **Mass Storage** (drag-and-drop flashing), **Virtual COM port** (UART monitor), and **SWD Debug port** (live breakpoints, stepping, register watch).
- Supported IDEs: **IAR Embedded Workbench**, **Keil MDK-ARM**, and **STM32CubeIDE** (ST's free all-in-one IDE bundling CubeMX + GCC + GDB).

> [!question]- Check (slide 10): List the three USB re-enumeration interfaces exposed by the on-board `ST-LINK/V2-A`, and name ST's free all-in-one IDE.
> - **Three ST-LINK/V2-A interfaces:** **(1) Mass storage** (drag-and-drop flashing), **(2) Virtual COM port** (serial terminal), and **(3) Debug port** (SWD hardware debugger).
> - **ST's free IDE:** **`STM32CubeIDE`** (integrates CubeMX + GCC + GDB).

### Slide 11 · `STM32CubeMX` vs `STM32CubeF4`
![[cmpe453_lecture_11_lecture11_arm_p011.jpg]]

- **`STM32CubeMX`** = GUI configuration & C code-generation **tool** covering **many STM32 families** (direct click-and-generate workflow; embedded inside `STM32CubeIDE`).
- **`STM32CubeF4`** = **STM32F4-only** firmware **library/package** (no GUI, does not generate code) providing **HAL** (portable high-level C APIs like `HAL_GPIO_WritePin()`), **LL** (fast thin register wrappers), middleware, and examples.

> [!question]- Check (slide 11): Contrast `STM32CubeMX` and `STM32CubeF4` by (a) tool vs library, (b) family scope, (c) GUI/code-gen, and (d) which one provides `HAL_GPIO_WritePin()`.
> - **`STM32CubeMX`:** A **multi-family GUI tool** that configures pins/clocks/peripherals visually and **generates C initialization code**.
> - **`STM32CubeF4`:** An **STM32F4-specific firmware library** (no GUI, no code generation) that provides the **HAL/LL drivers** — including **`HAL_GPIO_WritePin()`** — linked into the project.

## Key formulas and terms
| Term / Spec | Meaning |
|---|---|
| ARM vs ESP32 | ARM licenses 32-bit RISC cores to ST/NXP/TI/Nordic/Infineon; ESP32 is non-ARM (Xtensa/RISC-V) with built-in Wi-Fi/BLE |
| Cortex-M / A / R | **M** = Microcontroller (our board); **A** = Application (MMU, Linux/Android); **R** = Hard real-time (safety/avionics) |
| Cortex-M0 / M3 / M4F | M0 small/low-cost; M3 general-purpose; **M4F** (`STM32F407`) adds DSP instructions + hardware single-precision FPU |
| `STM32F407VGT6` | MCU on `STM32F407G-DISC1`: `LQFP100` ($4 \times 25$ pins), **1 MB Flash**, **$128 + 64 = 192\ \text{KB}$ RAM** |
| `.ioc` vs `.ld` | `.ioc` = CubeMX visual config; `.ld` = linker script (`FLASH 0x08000000`, `RAM 0x20000000`, `CCMRAM 0x10000000`, `_estack = ORIGIN(RAM) + LENGTH(RAM)`) |
| `CCMRAM` bus rule | 64 KB Core Coupled Memory wired only to CPU core — **DMA cannot access `CCMRAM`** |
| Board user I/O | Blue button `B1` = `PA0`; LEDs: `PD12` = `LD4` (G), `PD13` = `LD3` (O), `PD14` = `LD5` (R), `PD15` = `LD6` (B) |
| USB OTG FS & `ST-LINK/V2-A` | OTG = dual-role Host/Device; `ST-LINK/V2-A` = Mass storage + Virtual COM + SWD Debug port |
| `STM32CubeMX` vs `STM32CubeF4` | CubeMX = multi-family GUI code generator; CubeF4 = F4-specific HAL/LL firmware library (no GUI) |

## Check yourself
> [!question]- 1. For `FLASH`, `RAM`, and `CCMRAM` in `STM32F407VGTX_FLASH.ld`, state each region's start address, size, permissions, and one item that belongs (or must not go) there.
> - **`FLASH`** (`0x08000000`, `1024 KB`, `rx`): compiled code and `const` tables.
> - **`RAM`** (`0x20000000`, `128 KB`, `xrw`): globals, stack/heap, and **all DMA buffers**.
> - **`CCMRAM`** (`0x10000000`, `64 KB`, `xrw`): fast CPU-only data (stacks/DSP); **never DMA buffers** (inaccessible to DMA).

> [!question]- 2. A teammate configures `PD13` expecting the **green** LED and `PC0` expecting the **blue** user button on `STM32F407G-DISC1`. Identify both errors and give the correct pins.
> - **LED pin error:** `PD13` drives **`LD3` (Orange)**; the **green** LED is **`LD4` on `PD12`** (note the `LD4`/`LD3` numbering swap).
> - **Button pin error:** `PC0` is the USB OTG power switch (`OTG_FS_PowerSwitchOn`); the blue user button `B1` is wired to **`PA0`**.

> [!question]- 3. A classmate says they downloaded `STM32CubeF4` to open its GUI, click `PD12` as output, and generate C code. Correct their misconception.
> - **Misconception:** **`STM32CubeF4` has no GUI and generates no code** — it is the STM32F4-only HAL/LL firmware library package.
> - **Correct workflow:** Open **`STM32CubeMX`** (or **`STM32CubeIDE`**) to configure `PD12` graphically and generate C init code backed by `STM32CubeF4`.

> [!question]- 4. List four concrete hardware upgrades moving from the Arduino Uno (`ATmega328P`) to `STM32F407G-DISC1` (`STM32F407VGT6`).
> - **(1) Core & math:** 32-bit **Cortex-M4F** with DSP instructions + hardware FPU (up to 168 MHz) vs 8-bit 16 MHz AVR.
> - **(2) Memory:** **1 MB Flash / 192 KB RAM** ($128 + 64$ KB) vs 32 KB Flash / 2 KB SRAM ($32\times$ Flash, $96\times$ RAM).
> - **(3) Debug & peripherals:** On-board **SWD debugger (`ST-LINK/V2-A`)** vs UART-only bootloader, plus built-in **USB OTG FS, MEMS accelerometer/mic, audio DAC**, and 100-pin `LQFP100` I/O.

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L10 - Pulse width modulation]]
- AVR toolchain comparison: [[CMPE453 L02.1 - AVR toolchain]]
- Interrupts context (`EXTI0` on `PA0` vs AVR `INT0`): [[CMPE453 L08 - Interrupt handling]]
- Original slides (PDF): [Lecture11_ARM.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_11/Lecture11_ARM.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_11/Lecture11_ARM.pdf`
- Quiz: [[CMPE453 L11 - ARM Cortex and STM32F4 - quiz]]

Slides not embedded: 1 (title).
