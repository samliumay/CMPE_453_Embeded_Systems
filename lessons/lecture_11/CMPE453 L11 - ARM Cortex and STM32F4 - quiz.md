---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L11 - ARM Cortex and STM32F4
type: quiz
questions: 13
---

# CMPE453 L11 - ARM Cortex and STM32F4 - quiz

Lesson note: [[CMPE453 L11 - ARM Cortex and STM32F4]]. One question per check question of the lesson. Pick an option, then open the answer.

## 1. Introduction to ARM and silicon licensing (slides 2-3)

### Q1 (slide 2)

Which statement accurately describes ARM's core architecture and strengths from slide 2?

- A) 8-bit CISC architecture focused on desktop PCs, offering high power draw and complex instructions.
- B) 32-bit embedded RISC architecture offering high performance, low power consumption, and low system cost, with >80% market share.
- C) 16-bit VLIW architecture used exclusively in smartcards and SIM cards.
- D) 32-bit CISC architecture fabricated exclusively in ARM's own semiconductor factories.

> [!success]- Answer
> **B.** ARM is the leading provider of 32-bit embedded RISC microprocessors (>80% overall market, >99% mobile phones/tablets, >75% automotive), valued for high performance, low power consumption, and low system cost.
> - A: ARM is 32-bit RISC (not 8-bit CISC) and targets low-power embedded/mobile systems, not high-power desktop CISC.
> - C: Smartcards/SIMs are just one of ARM's application areas; it is 32-bit RISC, not 16-bit VLIW.
> - D: ARM is RISC (not CISC) and licenses its cores to silicon partners rather than fabricating chips itself.

### Q2 (slide 3)

![[cmpe453_lecture_11_lecture11_arm_p003.jpg]]

Why do STMicroelectronics (`STM32`), NXP (`LPC`), TI (`TM4C`), Nordic (`nRF52`), and Infineon (`XMC`) all offer ARM Cortex-M microcontrollers, and how does the **ESP32** differ?

- A) ARM manufactures all those chips and rebrands them; ESP32 uses ARM Cortex-M0 with Wi-Fi.
- B) Those vendors license ARM CPU cores and add their own memory and peripherals; ESP32 does **not** use an ARM core and is known for built-in Wi-Fi and Bluetooth.
- C) Only STMicroelectronics licenses ARM cores while the others use AVR; ESP32 uses ARM Cortex-A.
- D) ARM cores are open-source like RISC-V with no licensing; ESP32 uses ARM Cortex-R.

> [!success]- Answer
> **B.** ARM licenses processor core IP to semiconductor vendors (ST, NXP, TI, Nordic, Infineon), each adding its own peripherals and memory. The ESP32 does not use an ARM core (it uses Xtensa or RISC-V) and stands out for its integrated Wi-Fi and Bluetooth.
> - A: ARM licenses IP rather than fabricating chips, and ESP32 does not contain an ARM core.
> - C: All five listed vendors license ARM Cortex-M cores, and ESP32 is not Cortex-A.
> - D: ARM cores are proprietary licensed IP (not open-source like RISC-V), and ESP32 is not Cortex-R.

## 2. STM32F407G-DISC1 board and STM32F407VGT6 package (slides 4-5)

### Q3 (slide 4)

![[cmpe453_lecture_11_lecture11_arm_p004.jpg]]

What are the board name and the exact microcontroller part number used in our ARM lab?

- A) Board: `STM32F407G-DISC1` (`STM32F4DISCOVERY`); MCU: `STM32F407VGT6`.
- B) Board: `Arduino Uno R3`; MCU: `ATmega328P`.
- C) Board: `NUCLEO-F401RE`; MCU: `STM32F401RET6`.
- D) Board: `STM32F407G-DISC1`; MCU: `ESP32-WROOM-32`.

> [!success]- Answer
> **A.** Slide 4 introduces our lab playground: the `STM32F407G-DISC1` board (better known as `STM32F4DISCOVERY`), with the `STM32F407VGT6` microcontroller at its center.
> - B: That was our 8-bit AVR board from Lectures 0 to 10.
> - C: Different ST board and different MCU part number.
> - D: `ESP32-WROOM-32` is an Espressif non-ARM module, not the chip on `STM32F407G-DISC1`.

### Q4 (slide 5)

![[cmpe453_lecture_11_lecture11_arm_p005.jpg]]

The `STM32F407VGT6` comes in an **`LQFP100`** package. What does `LQFP100` mean, and how many pins lie on each side of the chip?

- A) Large Quad Flat Pinout; 2 sides with 50 pins per side.
- B) Low-Profile Quad Flat Package; 4 sides with 25 pins per side.
- C) Low-Power Quad Flip-chip Package; 4 sides with 100 pins per side (400 total).
- D) Linear Quad Flat Package; 4 sides with 20 pins per side (plus 20 underneath).

> [!success]- Answer
> **B.** `LQFP` stands for **Low-Profile Quad Flat Package**: a flat surface-mount package with pins on all **4 sides** ("Quad"). With 100 pins total, each side has $100 / 4 = 25$ pins.
> - A: "Quad" means 4 sides (25 pins each), not 2 sides of 50.
> - C: `100` is the **total** pin count across all 4 sides, not per side.
> - D: All 100 pins sit on the 4 perimeter sides (25 per side); there are no hidden pins underneath an LQFP.

## 3. Project files (`.ioc`, `.ld`), memory map, and CCM RAM (slide 6)

### Q5 (slide 6)

![[cmpe453_lecture_11_lecture11_arm_p006.jpg]]

Look at the STM32CubeIDE project files and `STM32F407VGTX_FLASH.ld` on slide 6. Which statement correctly matches `.ioc`, `.ld`, and the memory sizes?

- A) `.ioc` is the linker script; `.ld` stores the CubeMX GUI pinout; total RAM is 128 KB.
- B) `.ioc` stores the I/O configuration; `.ld` is the linker script defining where code/data sit in memory (`FLASH = 1024K`, `RAM = 128K`, `CCMRAM = 64K` -> `192K` total RAM).
- C) `.ioc` is compiled machine code; `.ld` is the HAL GPIO header; `FLASH` is 64 KB.
- D) `.ioc` stores the I/O configuration; `.ld` is the linker script; `FLASH` is marked `(xrw)` so C variables are stored directly in Flash.

> [!success]- Answer
> **B.** `.ioc` is the CubeMX I/O Configuration file, and `.ld` is the Linker Description script telling the linker where to place code and data (`CCMRAM` 64K at `0x10000000`, `RAM` 128K at `0x20000000`, `FLASH` 1024K at `0x08000000`; $128\text{K} + 64\text{K} = 192\text{K}$ total RAM).
> - A: Swaps `.ioc` and `.ld`, and forgets the 64 KB of `CCMRAM` in the 192 KB RAM total.
> - C: Neither file is compiled machine code or a C header, and Flash is 1024 KB (1 MB), not 64 KB.
> - D: `FLASH` is marked `(rx)` (read + execute), not `(xrw)`, because normal runtime variables live in RAM, not Flash.

### Q6 (slide 6)

![[cmpe453_lecture_11_lecture11_arm_p006.jpg]]

A program puts an ADC DMA capture buffer inside **CCM RAM (`0x10000000`)** on the STM32F407, and DMA transfers fail. Why?

- A) CCM RAM is read-only Flash memory, so neither the CPU nor DMA can write to it.
- B) CCM RAM is an external SD-card chip outside the STM32F407 package.
- C) CCM RAM is physically inside the MCU but is **not connected to all of the MCU's buses**, so **DMA cannot access it**.
- D) CCM RAM is reserved exclusively for the ST-LINK debugger and cannot be accessed by the Cortex-M4 CPU.

> [!success]- Answer
> **C.** Core Coupled Memory (CCM) RAM (64 KB) is physically inside the STM32F407 and wired directly to the Cortex-M4 core, not to the AHB bus matrix that DMA uses. Therefore DMA cannot access it; DMA buffers must be placed in main `RAM` (`0x20000000`).
> - A: CCM RAM is writable SRAM (`xrw`), not read-only Flash; the CPU reads and writes it freely.
> - B: CCM RAM is physically **inside** the STM32F407 MCU, not external.
> - D: The Cortex-M4 CPU accesses CCM RAM directly at full speed; it is DMA (not the CPU) that cannot reach it.

## 4. Board pinout: User button, LEDs, and onboard peripherals (slide 7)

### Q7 (slide 7)

![[cmpe453_lecture_11_lecture11_arm_p007.jpg]]

Using the STM32F407G-DISC1 CubeMX pinout on slide 7, which mapping of the blue User button (`B1`) and the four user LEDs (`PD12` to `PD15`) is completely correct?

- A) `B1 = PA0`; `PD12 = LD3 (Orange)`, `PD13 = LD4 (Green)`, `PD14 = LD5 (Red)`, `PD15 = LD6 (Blue)`.
- B) `B1 = PA0`; `PD12 = LD4 (Green)`, `PD13 = LD3 (Orange)`, `PD14 = LD5 (Red)`, `PD15 = LD6 (Blue)`.
- C) `B1 = PC13`; `PD12 = LD4 (Green)`, `PD13 = LD3 (Orange)`, `PD14 = LD5 (Red)`, `PD15 = LD6 (Blue)`.
- D) `B1 = PA0`; `PD12 = LD6 (Blue)`, `PD13 = LD5 (Red)`, `PD14 = LD4 (Green)`, `PD15 = LD3 (Orange)`.

> [!success]- Answer
> **B.** On the STM32F407G-DISC1 board, the blue User button `B1` is on **`PA0`** (`PA0-WKUP`), and the four user LEDs on Port D are **`PD12 = LD4` (Green)**, **`PD13 = LD3` (Orange)**, **`PD14 = LD5` (Red)**, and **`PD15 = LD6` (Blue)**.
> - A: Swaps `PD12` (`LD4` Green) and `PD13` (`LD3` Orange), a very common trap because the LED numbers are not monotonic with pin numbers.
> - C: `PC13` is the blue button on STM32 Nucleo boards, not on `STM32F407G-DISC1` (which uses `PA0`).
> - D: Reverses the entire Port D LED order.

## 5. ARM Cortex profiles (M, A, R) and Cortex-M sub-families (slide 8)

### Q8 (slide 8)

![[cmpe453_lecture_11_lecture11_arm_p008.jpg]]

Match these three systems to the right ARM Cortex profile: (1) a Raspberry Pi running Linux, (2) an automotive airbag / avionics hard real-time controller, and (3) an IoT microcontroller node like our STM32F407 board.

- A) (1) Cortex-R, (2) Cortex-A, (3) Cortex-M.
- B) (1) Cortex-M, (2) Cortex-R, (3) Cortex-A.
- C) (1) Cortex-A, (2) Cortex-M, (3) Cortex-R.
- D) (1) Cortex-A, (2) Cortex-R, (3) Cortex-M.

> [!success]- Answer
> **D.** **Cortex-A** (Application) targets smartphones, tablets, Linux, and Raspberry Pi-class systems. **Cortex-R** (Real-time) targets hard real-time safety-critical systems like automotive safety, HDD controllers, and avionics. **Cortex-M** (Microcontroller) targets embedded systems, IoT, and our STM32F407 board.
> - A: Swaps Cortex-A and Cortex-R.
> - B: Swaps Cortex-M and Cortex-A.
> - C: Swaps Cortex-M and Cortex-R.

### Q9 (slide 8)

What key hardware capabilities does **Cortex-M4** add over **Cortex-M3**, and what does our **STM32F407** include?

- A) Cortex-M4 adds a full MMU for Linux; STM32F407 omits the FPU.
- B) Cortex-M4 adds DSP instructions and an optional FPU; our STM32F407 **includes the FPU**.
- C) Cortex-M4 strips out instructions to be smaller and cheaper than Cortex-M0; STM32F407 has no FPU.
- D) Cortex-M4 adds built-in Wi-Fi and Bluetooth; STM32F407 uses software-only floating point.

> [!success]- Answer
> **B.** Cortex-M4 extends Cortex-M3 with **DSP instructions** and an **optional Floating Point Unit (FPU)**, and our STM32F407 (`STM32F4` family) **includes the hardware FPU** (Cortex-M4F).
> - A: An MMU for Linux belongs to **Cortex-A**, not Cortex-M4, and STM32F407 does include the FPU.
> - C: Smallest/lowest-cost describes **Cortex-M0**, not Cortex-M4.
> - D: Built-in Wi-Fi/Bluetooth is a feature of ESP32 (not Cortex-M4 itself), and STM32F407 has a hardware FPU.

## 6. Hardware peripherals on the STM32F407G-DISC1 board (slide 9)

### Q10 (slide 9)

![[cmpe453_lecture_11_lecture11_arm_p009.jpg]]

What are the Flash and RAM sizes of the `STM32F407VGT6`, and what does **USB OTG FS** allow the board to do?

- A) 32 KB Flash, 2 KB RAM; USB OTG FS allows power charging only (no data).
- B) 1 MB Flash, 192 KB RAM; USB OTG FS allows dual-role operation as either a USB **Host (master)** or a USB **Device (slave)**.
- C) 192 KB Flash, 1 MB RAM; USB OTG FS allows acting only as a USB Device (slave) connected to a PC.
- D) 1 MB Flash, 64 KB RAM; USB OTG FS provides wireless Bluetooth communication.

> [!success]- Answer
> **B.** The `STM32F407VGT6` features **1 Mbyte Flash** and **192 Kbyte RAM** (128 KB main SRAM + 64 KB CCM RAM). **USB OTG FS** (On-The-Go Full Speed) supports dual-role swapping so the hardware can act as either a USB Host (master) or a USB Device (slave) depending on the cable/peripheral attached.
> - A: 32 KB Flash / 2 KB RAM is the ATmega328P (Arduino Uno), and USB OTG FS carries full-speed USB data.
> - C: Swaps Flash (1 MB) and RAM (192 KB), and OTG specifically adds Host capability rather than being Device-only.
> - D: Total RAM is 192 KB (64 KB is only the CCM portion), and USB OTG is wired USB, not Bluetooth.

### Q11 (slide 9)

![[cmpe453_lecture_11_lecture11_arm_p009.jpg]]

The STM32F407G-DISC1 board carries **8 LEDs** (`LD1` to `LD8`) and several onboard sensors/audio blocks. Which statement is completely accurate?

- A) `LD3`-`LD6` are the four user LEDs, `LD1` is USB communication, `LD2` is 3.3 V power, `LD7`/`LD8` are USB OTG VBUS/over-current; onboard hardware includes a MEMS 3-axis accelerometer, MEMS digital mic, and audio DAC with Class-D speaker driver.
- B) All 8 LEDs (`LD1`-`LD8`) are free user-programmable LEDs on Port D; there is no onboard audio hardware.
- C) `LD1`-`LD4` are the four user LEDs, and `LD5`-`LD8` are power/USB LEDs; onboard hardware includes Wi-Fi and GPS.
- D) `LD3`-`LD6` are USB OTG status LEDs; the board has an accelerometer but no microphone or DAC.

> [!success]- Answer
> **A.** Slide 9 lists all 8 LEDs (`LD1` red/green USB comm, `LD2` red 3.3 V power, `LD3`-`LD6` orange/green/red/blue user LEDs, `LD7` green USB OTG VBUS, `LD8` red USB OTG over-current) and the three onboard MEMS/audio blocks (3-axis accelerometer, omni-directional digital microphone, and audio DAC with Class-D speaker driver).
> - B: Only four LEDs (`LD3`-`LD6`) are user LEDs, and the board includes both a digital microphone and an audio DAC.
> - C: `LD1` and `LD2` are system/ST-LINK status LEDs (not user LEDs), and the board has no built-in Wi-Fi or GPS.
> - D: Swaps the roles of `LD3`-`LD6` and `LD7`-`LD8`, and omits the onboard microphone and audio DAC.

## 7. Connectors, ST-LINK/V2-A debugger, IDEs, and Cube software (slides 10-11)

### Q12 (slide 10)

![[cmpe453_lecture_11_lecture11_arm_p010.jpg]]

Which three interfaces are exposed through **USB re-enumeration** by the on-board **ST-LINK/V2-A** debugger/programmer on the STM32F407G-DISC1?

- A) SPI bus, I2C bus, and CAN bus.
- B) Mass storage, Virtual COM port, and debug port.
- C) HDMI video output, Ethernet port, and stereo headphone jack.
- D) Wi-Fi access point, Bluetooth audio, and USB OTG Host.

> [!success]- Answer
> **B.** Slide 10 states that the on-board ST-LINK/V2-A debugger/programmer provides USB re-enumeration for three interfaces: **mass storage** (drag-and-drop flashing), **Virtual COM port** (serial terminal), and **debug port** (SWD debugging).
> - A: SPI, I2C, and CAN are MCU peripherals on GPIO headers, not ST-LINK USB re-enumeration classes.
> - C: The board has a 3.5 mm stereo jack (not part of ST-LINK USB) and no HDMI or onboard Ethernet PHY connector.
> - D: The board has no Wi-Fi/Bluetooth, and USB OTG uses the separate Micro-AB connector, not ST-LINK.

### Q13 (slide 11)

![[cmpe453_lecture_11_lecture11_arm_p011.jpg]]

Compare **`STM32CubeMX`** and **`STM32CubeF4`** using slide 11. Which statement is completely accurate?

- A) `STM32CubeMX` is an STM32F4-only library with no GUI; `STM32CubeF4` is a multi-family GUI code generator.
- B) Both `STM32CubeMX` and `STM32CubeF4` are GUI tools that directly generate C code for all STM32 families.
- C) `STM32CubeMX` is a multi-family GUI tool that configures the MCU and generates C init code; `STM32CubeF4` is an STM32F4-specific software package (no GUI) providing HAL/LL drivers (like `HAL_GPIO_WritePin()`), middleware, and examples.
- D) `STM32CubeMX` replaces the C compiler; `STM32CubeF4` is the hardware ST-LINK debugger on the PCB.

> [!success]- Answer
> **C.** `STM32CubeMX` is the graphical configuration and C initialization code-generation tool (spanning many STM32 families, interacted with directly). `STM32CubeF4` is the STM32F4-specific firmware package/library (no GUI, does not generate code itself) supplying HAL, LL drivers (`HAL_GPIO_WritePin()`, `HAL_UART_Transmit()`), middleware, and examples used by your project.
> - A: Completely swaps the definitions of `STM32CubeMX` and `STM32CubeF4`.
> - B: `STM32CubeF4` has no GUI, does not generate code, and covers only the STM32F4 family.
> - D: Neither replaces the C compiler (`arm-none-eabi-gcc`), and `STM32CubeF4` is a software library, not hardware.
