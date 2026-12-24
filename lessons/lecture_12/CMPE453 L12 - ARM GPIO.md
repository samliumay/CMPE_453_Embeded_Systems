---
course: CMPE 453 Embedded Systems
lecture: 12
title: "ARM GPIO: STM32F4 clocks, MODER, ODR/BSRR/IDR, HAL and BSP"
tags: [cmpe453, lecture]
slides: lectures/lecture_12/Lecture12_ARM_GPI0.pdf
---
# CMPE 453 · Lecture 12 · ARM GPIO

> [!summary] In short
> - Unlike 8-bit AVR (where you write `DDRx` and `PORTx` right after reset), **STM32F4 GPIO always requires three steps**: **(1) enable the port clock** in `RCC->AHB1ENR` (for power management), **(2) configure the pin mode** in `GPIOx->MODER`, and **(3) read or write data** via `IDR`, `ODR`, or `BSRR`.
> - **`RCC->AHB1ENR`** enables clocks on **AHB1** (Advanced High-Performance Bus 1: `GPIO`, `DMA`, `RCC`, `CRC`), with bit `0` = `GPIOA`, `1` = `GPIOB`, `2` = `GPIOC`, `3` = `GPIOD`, `4` = `GPIOE`. Use `|=` so you do not switch off other peripherals.
> - Each GPIO pin has a **2-bit field in `GPIOx->MODER`** at bits **`2n`** and **`2n + 1`**: `00` = Input, `01` = General-purpose output, `10` = Alternate function (peripheral), `11` = Analog (ADC/DAC). Always **clear both bits first** (`&= ~(3U << 2*n)`) before setting the desired pattern.
> - For outputs, **`GPIOx->ODR`** uses a slow, **non-atomic** read-modify-write (`|=` / `&= ~`), whereas **`GPIOx->BSRR`** (Bit Set/Reset Register) performs a fast, **atomic** single-write update: bits `0..15` (`BS0..BS15`) **set** pins (`1 << n`) and bits `16..31` (`BR0..BR15`) **reset** pins (`1 << (n + 16)`). Use `=` (never `|=`) on `BSRR`; if both `BSx` and `BRx` are `1`, **`BSx` wins**.
> - For inputs, read **`GPIOx->IDR`** (e.g., `GPIOA->IDR & (1 << 0)` for the blue User button `B1` on `PA0`, which is **active-high** on the STM32F407G-DISC1).
> - Above raw registers, ST provides **HAL** (`HAL_GPIO_WritePin`, `HAL_GPIO_TogglePin` — hides registers, still takes port and pin) and **BSP** (`BSP_LED_Toggle(LED6)` — board-specific wrapper on top of HAL that hides even the port and pin number). Use **`Ctrl + H`** (search) and **`Ctrl + Space`** (autocomplete) in STM32CubeIDE to inspect what sits under the hood.
> - `HAL_GPIO_WritePin()` accepts a **bitwise OR of pin masks** (e.g., `GPIO_PIN_12 | GPIO_PIN_13 | GPIO_PIN_14 | GPIO_PIN_15`) to change multiple pins on one port simultaneously, whereas **`HAL_Delay()` is a blocking delay** that stalls button polling while waiting.

## 1. AVR vs STM32F4 GPIO: the three-step workflow and clock gating (slide 2)
![[cmpe453_lecture_12_lecture12_arm_gpio_p002.jpg]]

**Notes.** On the ATmega328P ([[CMPE453 L03.1 - IO port programming]]), every I/O port is permanently clocked out of reset, so lighting an LED takes just two register writes:

```c
DDRB  |= (1 << PB5);   // Make PB5 an output
PORTB |= (1 << PB5);   // Drive PB5 HIGH
```

On the **STM32F407**, writing directly to a GPIO port right after reset does **nothing**. Every peripheral's clock is **gated OFF by default** to minimize dynamic power consumption ($P \propto C V^2 f$): flip-flops that receive no clock edge consume almost no switching power. Enabling the peripheral clock is not a GPIO feature itself — it is an **STM32 architectural requirement** for power management that must happen **before** you touch any register of that GPIO port.

That gives the mandatory **3-step STM32 GPIO workflow**:
1. **Enable GPIO clock** (`RCC->AHB1ENR`)
2. **Configure GPIO pin** (`GPIOx->MODER`, plus optional `OTYPER`, `OSPEEDR`, `PUPDR`)
3. **Read / write GPIO** (`GPIOx->IDR`, `GPIOx->ODR`, or `GPIOx->BSRR`)

**Mental map: AVR vs STM32F4 GPIO registers**

| Task | ATmega328P (8-bit AVR) | STM32F407 (32-bit ARM Cortex-M4) |
|---|---|---|
| Enable port clock | Not needed (always clocked) | `RCC->AHB1ENR \|= (1U << port_bit);` |
| Set direction / mode | `DDRx` (1 bit/pin: `0`=in, `1`=out) | `GPIOx->MODER` (2 bits/pin: `00`=in, `01`=out, `10`=AF, `11`=analog) |
| Write output (RMW) | `PORTx \|= ...` / `&= ~...` | `GPIOx->ODR \|= ...` / `&= ~...` |
| Write output (atomic) | Single-bit `SBI`/`CBI` on low I/O | `GPIOx->BSRR = (1U << n)` or `(1U << (n + 16))` |
| Read pin voltage | `PINx` (8-bit) | `GPIOx->IDR` (16 pins in bits `15:0`) |

> [!warning] Watch out: the #1 STM32 beginner bug (and a filename typo)
> - **Forgetting Step 1 (`RCC->AHB1ENR`)**: If you configure `GPIOD->MODER` and write `GPIOD->BSRR` without enabling Port D's clock first, the STM32 does **not** throw an error or crash — your writes are simply **ignored** because the peripheral's register latches are not receiving clock ticks, and the LED stays dead. Always verify the clock enable line first when debugging silent GPIO!
> - **Source filename typo**: The course PDF is named `Lecture12_ARM_GPI0.pdf` with the **digit zero `0`** instead of the letter **`O`** in `GPIO` (and slide 1 writes `Led` instead of `LED`). The peripheral name in hardware and C code is always **`GPIO`** (letter `O`).

> [!question]- Check (slide 2): Why does an STM32F4 program require an extra step before configuring or writing to a GPIO port that ATmega328P programs did not need, and what are the three ordered steps?
> STM32F4 disables peripheral clocks at reset for **power management** (clock gating saves dynamic power on unused ports and peripherals). Because unclocked GPIO registers ignore reads and writes, you must follow three ordered steps: **(1) Enable GPIO clock**, **(2) Configure GPIO pin**, and **(3) Read / write GPIO**.

## 2. Step 1: Enabling GPIO clocks via `RCC->AHB1ENR` and the AHB bus (slides 3-4)
![[cmpe453_lecture_12_lecture12_arm_gpio_p003.jpg]]
![[cmpe453_lecture_12_lecture12_arm_gpio_p004.jpg]]

**Notes.** **RCC (Reset and Clock Control)** is the STM32 peripheral that distributes clocks and resets to every subsystem on the chip. To turn on the clock for a GPIO port on the STM32F407, you set its enable bit in **`RCC->AHB1ENR`** (AHB1 Peripheral Clock Enable Register):

```c
RCC->AHB1ENR |= (1 << 3);   // Enable GPIOD clock (bit 3 = GPIODEN)
RCC->AHB1ENR |= (1 << 0);   // Enable GPIOA clock (bit 0 = GPIOAEN)
```

**Why `RCC->AHB1ENR` uses the C arrow operator (`->`).** Unlike AVR headers (where `DDRB` expands to a dereferenced 8-bit address `*(volatile uint8_t *)0x24`), STM32 CMSIS headers group all registers of a peripheral into a C `struct` (`RCC_TypeDef`, `GPIO_TypeDef`) and define `RCC` as a **pointer to that structure** at the peripheral's base address (`0x40023800`). Writing `RCC->AHB1ENR` accesses the `AHB1ENR` member through that pointer (at offset `0x30`).

**`RCC->AHB1ENR` GPIO enable bits (slides 3-4):**

| Bit | Datasheet bit name | Peripheral clock enabled | Key Discovery board usage |
|---|---|---|---|
| `0` | `GPIOAEN` | `GPIOA` | Blue User button `B1` (`PA0`) |
| `1` | `GPIOBEN` | `GPIOB` | `I2C1` (audio DAC), MEMS mic clock |
| `2` | `GPIOCEN` | `GPIOC` | `I2S3` audio, USB power switch |
| `3` | `GPIODEN` | `GPIOD` | Four User LEDs (`PD12`–`PD15`) |
| `4` | `GPIOEEN` | `GPIOE` | MEMS accelerometer CS/INT |
| `5` | `GPIOFEN` | `GPIOF` | Available on larger 144+ pin F4 packages |

*(Larger STM32F4 packages extend up to ports A through K; our 100-pin `STM32F407VGT6` brings out ports A–E and H.)*

**What is AHB? (slide 4).** **AHB** stands for **Advanced High-Performance Bus** — ARM's high-speed on-chip bus architecture connecting the Cortex-M4 core and DMA controllers to fast peripherals:
- **`AHB1`**: **GPIO**, **DMA**, **RCC**, **CRC** (all GPIO ports sit on AHB1 so the CPU can toggle pins at full bus speed).
- **`AHB2`**: **USB OTG FS**, **camera interface (DCMI)** (high-throughput streaming peripherals).

> [!info] AHB vs APB buses and CMSIS bit macros (beyond the slides)
> - Slower peripherals on the STM32F407 (such as `USART`, `SPI`, `I2C`, `ADC`, and timers) sit behind bridges on the **APB1** and **APB2** (Advanced Peripheral Bus) domains and have their own clock enable registers (`RCC->APB1ENR`, `RCC->APB2ENR`).
> - Instead of writing magic numbers like `(1 << 3)`, STM32 CMSIS headers also define self-documenting bitmask macros: `RCC->AHB1ENR |= RCC_AHB1ENR_GPIODEN;` is identical to `RCC->AHB1ENR |= (1U << 3);`.

> [!warning] Watch out
> - **Always use `|=`, never `=`** on `RCC->AHB1ENR`. Writing `RCC->AHB1ENR = (1 << 3);` would turn on `GPIOD` while simultaneously clearing bit 0 (`GPIOA`), shutting off the button port (and any other active AHB1 peripheral like DMA)!
> - Slide 3 loosely states that `AHB1ENR` *"is used to power up certain parts of the MCU."* Strictly speaking, `AHB1ENR` **enables the clock signal** (clock gating) rather than switching a separate silicon voltage rail, though the practical effect on power draw is similar.

> [!question]- Check (slide 3): Write the single C statement to enable the clocks for **both** `GPIOA` (User button) and `GPIOD` (User LEDs) in `RCC->AHB1ENR` without disturbing any other bits, and explain what happens if you accidentally write `=` instead of `|=`.
> `RCC->AHB1ENR |= (1U << 0) | (1U << 3);` (or two separate `|=` statements for bit `0` and bit `3`). Using `=` instead of `|=` overwrites every other bit in `AHB1ENR` with `0`, disabling the clocks of any previously enabled AHB1 peripherals (such as `GPIOB`, `GPIOC`, `GPIOE`, or `DMA`).

> [!question]- Check (slide 4): (a) What does **AHB** stand for, and what does the `->` operator signify in `RCC->AHB1ENR`? (b) Which peripherals sit on **AHB1** versus **AHB2**?
> (a) **Advanced High-Performance Bus**. The `->` operator accesses the `AHB1ENR` register member through `RCC`, which is a **pointer to a structure** (`RCC_TypeDef *`) mapped to RCC's memory address.
> (b) **AHB1**: `GPIO`, `DMA`, `RCC`, `CRC`. **AHB2**: `USB OTG FS`, `camera interface`.

## 3. Step 2: Configuring pin modes with `GPIOx->MODER` (slide 5)
![[cmpe453_lecture_12_lecture12_arm_gpio_p005.jpg]]

**Notes.** Each STM32F4 GPIO port has **16 pins** (`Pin 0` to `Pin 15`). Unlike AVR's `DDRx` (1 bit per pin, only input or output), STM32 pins have **4 electrical modes**, so **`GPIOx->MODER`** (GPIO port mode register) allocates **2 bits per pin** ($16 \times 2 = 32$ bits total):

| 2-bit `MODER` value | Mode name | Who controls the pin? |
|---|---|---|
| **`00`** | **Input** *(reset default for most pins)* | CPU reads pin voltage via `IDR` |
| **`01`** | **General-purpose output** | CPU drives pin `HIGH`/`LOW` via `ODR` or `BSRR` |
| **`10`** | **Alternate function (AF)** | An internal peripheral (Timer PWM, UART, SPI, I2C, ...) drives/reads the pin |
| **`11`** | **Analog** | Analog hardware (ADC, DAC) connects directly to the pin (digital input buffer disabled) |

**Bit-position formula for pin $n \in \{0, \dots, 15\}$:**
$$\text{LSB} = 2n, \qquad \text{MSB} = 2n + 1$$

**Worked walkthrough: configuring `PD12` (Green LED `LD4`) as General-Purpose Output (`01`):**
1. Locate the 2-bit field: for $n = 12$, $2 \times 12 = \mathbf{24}$, so `PD12` lives at **bits 25 and 24** (`MODER12[1:0]`).
2. **Clear both bits to `00`** using `3` (`0b11`) shifted left by 24, inverted, and ANDed:
   ```c
   GPIOD->MODER &= ~(3U << 24);
   // Result: XXXXXX00 XXXXXXXX XXXXXXXX XXXXXXXX   (bits 25:24 = 00; other 30 bits unchanged)
   ```
3. **Set bit 24 to `1`** (leaving bit 25 as `0`) to produce `01`:
   ```c
   GPIOD->MODER |=  (1U << 24);
   // Result: XXXXXX01 XXXXXXXX XXXXXXXX XXXXXXXX   (bit 25 = 0, bit 24 = 1 -> PD12 = Output)
   ```

**Why you must clear before setting.** Suppose `PD12` was previously configured as Alternate Function (`10`, e.g., `TIM4_CH1`). If you skipped the clear step and ran only `GPIOD->MODER |= (1U << 24);`, then `10 | 01 = 11` (**Analog mode!**) — completely breaking your output! Clearing with `&= ~(3U << 24)` guarantees a clean `00` baseline before inserting `01`, `10`, or `11`, while keeping the remaining 30 bits untouched (see [[CMPE453 L03.2 - Bitwise operations]]).

> [!info] Other STM32F4 GPIO configuration registers (beyond the slides)
> `MODER` is only the first of several configuration registers per port. Why does blinking an LED work without touching the others? Because their **reset defaults** already match standard LED output:
> - **`OTYPER`** (Output Type, 1 bit/pin): `0` = **Push-pull** *(default — actively drives both 3.3 V and GND)*, `1` = **Open-drain** (needed for I2C).
> - **`OSPEEDR`** (Output Speed, 2 bits/pin): controls slew rate (`00` Low default — plenty fast for LEDs, reduces EMI).
> - **`PUPDR`** (Pull-up / Pull-down, 2 bits/pin): `00` = **No pull** *(default)*, `01` = Pull-up, `10` = Pull-down (replaces AVR's quirky trick of writing `1` to `PORTx` while `DDRx = 0` from [[CMPE453 L04 - Digital input and pull-ups]]).
> - **`AFRL` / `AFRH`** (Alternate Function Low/High, 4 bits/pin): selects which peripheral (`AF0`–`AF15`) owns the pin when `MODER = 10`.

> [!warning] Watch out: signed shift trap on high pins
> Slide 5 writes `~(3 << 24)`, which works for pin 12 (`24`). However, in C, `3` is a signed 32-bit `int`. If you extend that pattern to **pin 15** (`2 * 15 = 30`), writing `3 << 30` shifts a `1` bit into bit 31 (the sign bit), which is **undefined behavior** in standard C! Always append **`U`** (unsigned): `~(3U << (2 * n))` and `(1U << (2 * n))`.

> [!question]- Check (slide 5, bit positions & modes): You want to configure **`PD15`** (Blue LED) as a general-purpose output and **`PA0`** (User button) as a digital input. State the `MODER` bit numbers (MSB:LSB), the required 2-bit pattern, and the exact C lines for both pins.
> - **`PD15`** ($n = 15$): bits **`31:30`** ($2 \times 15 = 30$), pattern **`01`** (General-purpose output):
>   ```c
>   GPIOD->MODER &= ~(3U << 30);
>   GPIOD->MODER |=  (1U << 30);
>   ```
> - **`PA0`** ($n = 0$): bits **`1:0`** ($2 \times 0 = 0$), pattern **`00`** (Input):
>   ```c
>   GPIOA->MODER &= ~(3U << 0);
>   ```

> [!question]- Check (slide 5, clear-before-set): Pin `PD12` is currently configured as Alternate Function (`MODER12 = 10`). A student tries to switch it to General-Purpose Output by running only `GPIOD->MODER |= (1U << 24);` without clearing first. What mode does `PD12` actually enter, and why?
> `PD12` enters **Analog mode (`11`)**, not Output (`01`), because bitwise OR combines the old `10` with `01` to produce `10 | 01 = 11`. You must clear both bits first with `GPIOD->MODER &= ~(3U << 24);` before OR-ing in `(1U << 24)`.

## 4. Step 3: Output writes (`ODR` vs `BSRR`) and atomic bit control (slides 6-7)
![[cmpe453_lecture_12_lecture12_arm_gpio_p006.jpg]]
![[cmpe453_lecture_12_lecture12_arm_gpio_p007.jpg]]

**Notes.** Once a pin is configured as an output, STM32F4 gives you **two** register mechanisms to drive it `HIGH` (`1`) or `LOW` (`0`):

### Option A: `GPIOx->ODR` (Output Data Register) — Non-atomic Read-Modify-Write
`ODR` holds the current 16-bit output state of pins `0..15` (bits `31:16` are reserved). Modifying one pin looks just like AVR's `PORTx`:

```c
GPIOD->ODR |=  (1U << 12);   // PD12 = 1 (ON)
GPIOD->ODR &= ~(1U << 12);   // PD12 = 0 (OFF)
```

**Why is `ODR` slower and unsafe with interrupts?**
Because ARM is a load/store RISC architecture, `GPIOD->ODR |= (1U << 12)` compiles into **three separate instructions**:
1. **`LDR`** — read the entire 32-bit `ODR` from the peripheral into a CPU register.
2. **`ORR`** — set bit 12 in the CPU register.
3. **`STR`** — write the full 32-bit word back to `ODR`.

Suppose an **interrupt service routine (ISR)** fires right between step 1 and step 3 and turns ON `PD14` (Red LED). When the ISR returns, step 3 writes back the **stale** copy of `ODR` (which still had `PD14 = 0`), **silently erasing** the ISR's update! That is a classic **read-modify-write race condition**.

### Option B: `GPIOx->BSRR` (Bit Set/Reset Register) — Fast Atomic Single Write
To eliminate that race condition completely, every STM32 GPIO port includes a 32-bit **write-only** `BSRR` register (address offset `0x18`, reset value `0x0000 0000`):

- **Lower 16 bits (`bits 15:0`, `BS15..BS0`) — SET bits:**
  - Writing **`1`** to `BSy` (bit $y$) sets `ODRy = 1`.
  - Writing **`0`** does **nothing** (leaves `ODRy` untouched!).
- **Upper 16 bits (`bits 31:16`, `BR15..BR0`) — RESET bits:**
  - Writing **`1`** to `BRy` (bit $y + 16$) resets `ODRy = 0`.
  - Writing **`0`** does **nothing** (leaves `ODRy` untouched!).

Look at the red circles on slide 7 for **pin 5**: `BS5` sits at **bit `5`**, while `BR5` sits at **bit `21`** ($5 + 16 = 21$). For **`PD12`** (Green LED):

```c
GPIOD->BSRR = (1U << 12);        // SET PD12 = 1 (ON)  -> bit 12
GPIOD->BSRR = (1U << (12 + 16)); // RESET PD12 = 0 (OFF) -> bit 28
```

Because `0` bits have **no effect**, each statement compiles to a **single `STR` (store) instruction** — no read, no modify, no window for an ISR to interleave, and faster execution! Better yet, you can **set and reset different pins on the same port in one indivisible clock cycle**:

```c
// Turn PD12 ON and PD13 OFF simultaneously in a single atomic write:
GPIOD->BSRR = (1U << 12) | (1U << (13 + 16));
```

**Priority rule (slide 7 datasheet note):** If software writes `1` to **both** `BSx` and `BRx` for the **same** pin $x$ in one write, **`BSx` (SET) has priority** — the pin is set to `1`.

> [!warning] Watch out: `BSRR` traps
> - **Never use `|=` on `BSRR`!** Write `GPIOD->BSRR = (1U << 12);`, **not** `GPIOD->BSRR |= (1U << 12);`. `BSRR` is **write-only** (reading it always returns `0x0000`), so `|=` adds a pointless bus read and defeats the single-instruction atomic advantage.
> - **Do not forget `+ 16` for reset!** Writing `GPIOD->BSRR = (0 << 12);` does **NOT** turn `PD12` off — writing `0` to `BS12` means *"no action."* To turn `PD12` off, you **must** write `1` to bit `12 + 16 = 28` (`BR12`).

> [!question]- Check (slide 6, ODR vs BSRR): Why is `GPIOD->BSRR = (1U << 12);` preferred over `GPIOD->ODR |= (1U << 12);` in interrupt-driven firmware?
> `GPIOD->ODR |= (1U << 12)` performs a **3-step non-atomic read-modify-write** (`LDR` $\rightarrow$ `ORR` $\rightarrow$ `STR`); if an ISR modifies another pin on `GPIOD` between the read and write, the main code's write-back silently overwrites and loses the ISR's change. `GPIOD->BSRR = (1U << 12)` performs a **single atomic store** (`STR`) where `0` bits have no effect, so it is both faster and completely interrupt-safe.

> [!question]- Check (slide 7, BSRR layout & priority): (a) What happens if you execute `GPIOD->BSRR = 0;` trying to turn off all Port D LEDs? (b) What happens if you execute `GPIOD->BSRR = (1U << 5) | (1U << 21);` (the two bits circled in red on slide 7)?
> (a) **Nothing happens** — writing `0` to any `BSRR` bit means *"no action"* on the corresponding `ODR` bit. To turn off pins `PD12..PD15`, you must write `1`s to their upper reset bits `28..31`: `GPIOD->BSRR = (0xFU << 28);`.
> (b) Bit `5` is `BS5` (set pin 5) and bit `21` ($5 + 16$) is `BR5` (reset pin 5). By the RM0090 priority rule on slide 7, **when both `BSx` and `BRx` are set simultaneously, `BSx` has priority**, so `PD5` is **SET (`1`)**.

## 5. Reading digital inputs with `IDR`: User button `PA0` and Green LED `PD12` (slide 8)
![[cmpe453_lecture_12_lecture12_arm_gpio_p008.jpg]]

**Notes.** To read the real-time logic level (`0` or `1`) present on a GPIO port's pins, read its **Input Data Register (`GPIOx->IDR`)** — the STM32 equivalent of AVR's `PINx`. Bits `15:0` mirror pins `0..15` (bits `31:16` are reserved, read as `0`).

On the **STM32F407G-DISC1** board (recall [[CMPE453 L11 - ARM Cortex and STM32F4]]):
- **Blue User Push Button (`B1`)** $\rightarrow$ **`PA0`**
- **Green User LED (`LD4`)** $\rightarrow$ **`PD12`**
- **Blue User LED (`LD6`)** $\rightarrow$ **`PD15`**

Slide 8 polls `PA0` and mirrors its state onto the Green LED (`PD12`):

```c
// Prerequisite setup (before while(1)):
//   RCC->AHB1ENR |= (1U << 0) | (1U << 3);   // Enable GPIOA and GPIOD clocks
//   GPIOA->MODER &= ~(3U << 0);              // PA0 = Input (00)
//   GPIOD->MODER &= ~(3U << 24);             // Clear PD12 mode
//   GPIOD->MODER |=  (1U << 24);             // PD12 = Output (01)

if (GPIOA->IDR & (1U << 0))      // Is bit 0 of GPIOA->IDR HIGH (button pressed)?
    GPIOD->BSRR = (1U << 12);    // Turn GREEN LED (PD12) ON  (BS12 = bit 12)
else
    GPIOD->BSRR = (1U << 28);    // Turn GREEN LED (PD12) OFF (BR12 = bit 12+16 = 28)
```

**Why is pressed = `1` (active-high) here?**
In AVR labs ([[CMPE453 L04 - Digital input and pull-ups]]), we often enabled an internal **pull-up** resistor and wired the button to GND, making the button **active-low** (pressed = `0`). On the `STM32F407G-DISC1` PCB, however, the blue User button `B1` is physically wired with an external **pull-down resistor** to GND, and pressing it connects `PA0` to `3.3 V` (`VDD`). Therefore:
- Button **released** $\rightarrow$ `PA0` reads **`0`** (`LOW`) $\rightarrow$ `else` runs $\rightarrow$ `PD12` OFF.
- Button **pressed** $\rightarrow$ `PA0` reads **`1`** (`HIGH`) $\rightarrow$ `if` runs $\rightarrow$ `PD12` ON.

> [!question]- Check (slide 8): In the slide 8 snippet (`if (GPIOA->IDR & (1 << 0)) GPIOD->BSRR = (1 << 12); else GPIOD->BSRR = (1 << 28);`), explain (a) why the `else` branch uses `28`, (b) why pressing the button makes the `if` condition true instead of false, and (c) which two `RCC->AHB1ENR` bits must be set beforehand.
> (a) `28 = 12 + 16`, which is the **`BR12` reset bit** in the upper half of `GPIOD->BSRR` that clears `PD12` to `0` (LED OFF).
> (b) On the `STM32F407G-DISC1`, User button `B1` on `PA0` is wired **active-high** (external pull-down to GND, switches to `3.3 V` when pressed), so `GPIOA->IDR` bit `0` is `1` while pressed.
> (c) Bit **`0` (`GPIOAEN`)** for the button on Port A **and** bit **`3` (`GPIODEN`)** for the Green LED on Port D.

## 6. Hardware Abstraction Layer (HAL), Board Support Package (BSP), and CubeIDE navigation (slides 9-11)
![[cmpe453_lecture_12_lecture12_arm_gpio_p009.jpg]]
![[cmpe453_lecture_12_lecture12_arm_gpio_p010.jpg]]
![[cmpe453_lecture_12_lecture12_arm_gpio_p011.jpg]]

**Notes.** Writing bitmasks into `RCC->AHB1ENR`, `MODER`, `BSRR`, and `IDR` teaches you exactly how the silicon works, but large projects use ST's official **STM32CubeF4** driver stack (introduced in [[CMPE453 L11 - ARM Cortex and STM32F4]]) to move faster and stay portable.

Slides 9 and 10 reveal the **three software abstraction layers** you can call in STM32CubeIDE:

| Layer | Example call (Blue LED `PD15`) | What it hides | Portability / tradeoff |
|---|---|---|---|
| **1. Bare-metal (CMSIS registers)** | `GPIOD->BSRR = (1U << 15);` | Nothing (direct silicon control) | Fastest & smallest; tied to STM32F4 register map |
| **2. HAL (Hardware Abstraction Layer)** | `HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_15);` | Internal registers (`MODER`, `BSRR`, `ODR`, `IDR`) | Portable across STM32 families; **still requires port & pin** |
| **3. BSP (Board Support Package)** | `BSP_LED_Toggle(LED6);` | Even the **port (`GPIOD`) and pin (`15`)**! | Cleanest for Discovery/Nucleo demos; **tied to one specific board** |

**Peeking under the hood with STM32CubeIDE (slides 10–11):**
Never treat HAL or BSP calls as magic black boxes! Slide 10 shows how to trace `BSP_LED_Toggle(LED6)` straight to its source using **`Ctrl + H`** (Workspace C/C++ Search) in STM32CubeIDE. Inside `stm32f4_discovery.c` (line 208), you immediately see:

```c
void BSP_LED_Toggle(Led_TypeDef Led)
{
    HAL_GPIO_TogglePin(GPIO_PORT[Led], GPIO_PIN[Led]);
}
```

So `BSP_LED_Toggle(LED6)` is simply a thin lookup-table wrapper that looks up `GPIO_PORT[LED6]` (`GPIOD`) and `GPIO_PIN[LED6]` (`GPIO_PIN_15`), then calls `HAL_GPIO_TogglePin()`, which in turn reads `GPIOD->ODR` and writes `GPIOD->BSRR`!

**Two essential CubeIDE shortcuts (slides 10–11):**
- **`Ctrl + H`** — opens the **Search** dialog (C/C++ Search across the entire Workspace) to find where any driver function, struct, or macro is defined and used. *(Tip: `Ctrl + Click` or pressing `F3` with the cursor on a function name jumps directly to its definition even faster.)*
- **`Ctrl + Space`** — triggers **Content Assist (autocomplete suggestions)**, e.g., typing `BSP_LED_` + `Ctrl + Space` lists all available `BSP_LED_*` functions and their signatures so you don't have to memorize exact names.

> [!warning] Slide typos & subtle traps (slides 9–11)
> - **Slide 9 typo (`BSSR`)**: Bullet 3 writes *"Get away frm MODER and **BSSR**, IDR etc."* The register is **`BSRR`** (Bit Set/Reset Register), **not** `BSSR` (also `frm` is missing `o`, and bullet 4 omits the closing `)` after `(Board Support Package`).
> - **Slide 9 conflates HAL and BSP**: Slide 9 lists `BSP_LED_Toggle(LED6);` under the heading **"HAL library:"**. Remember the distinction: **`BSP_LED_Toggle()`** belongs to the **Board Support Package (`stm32f4_discovery.c`)**, which sits **on top of** the HAL library (`HAL_GPIO_TogglePin()`). If you move your code to a custom STM32F407 PCB without `stm32f4_discovery.c`, `HAL_GPIO_TogglePin()` still works, whereas `BSP_LED_Toggle()` does not.
> - **Slide 10 search string typo**: In the left Search popup, the search box accidentally says `BSP_LED_ToggleLED6` (concatenated with the argument); the right results pane shows the correct search string `'BSP_LED_Toggle'` (3 matches).
> - **Slide 11 signature quirk**: The autocomplete popup on slide 11 displays `BSP_LED_Toggle(void) : void` (a no-argument wrapper in that project's header) whereas slide 10's official Discovery BSP takes `Led_TypeDef Led`. Always inspect the actual parameter list shown by `Ctrl + Space` or `F3` in your project!

> [!question]- Check (slide 9, HAL vs BSP): Explain the difference between **`HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_15)`** and **`BSP_LED_Toggle(LED6)`** in terms of what hardware details each hides and when each is appropriate.
> **HAL** (`HAL_GPIO_TogglePin`) hides the internal MCU registers (`MODER`, `BSRR`, `ODR`, `IDR`), making code portable across STM32 chips, but you still must specify the exact **port (`GPIOD`) and pin (`GPIO_PIN_15`)**. **BSP** (`BSP_LED_Toggle`) is a board-specific wrapper built on top of HAL that hides even the port and pin numbers behind board labels like `LED6` — convenient on the STM32F407G-DISC1 evaluation board, but tied to that specific PCB.

> [!question]- Check (slides 10-11, CubeIDE & under the hood): (a) When you trace `BSP_LED_Toggle(LED6)` into `stm32f4_discovery.c`, what HAL function does it call underneath? (b) What are the two STM32CubeIDE keyboard shortcuts emphasized on slides 10 and 11, and what does each do?
> (a) It calls **`HAL_GPIO_TogglePin(GPIO_PORT[Led], GPIO_PIN[Led])`** (looking up `GPIOD` and `GPIO_PIN_15` from lookup arrays).
> (b) **`Ctrl + H`** opens Workspace Search (C/C++ Search) to locate definitions and occurrences across the project; **`Ctrl + Space`** opens autocomplete suggestions (Content Assist) for function names and signatures.

## 7. Lab walkthrough: 4-LED clockwise sequence with `HAL_GPIO_WritePin` and `HAL_Delay` (slides 12-13)
![[cmpe453_lecture_12_lecture12_arm_gpio_p012.jpg]]
![[cmpe453_lecture_12_lecture12_arm_gpio_p013.jpg]]

**Notes.** Slide 12 revisits the STM32F407G-DISC1 board layout and asks us to drive the four user LEDs (`LD3`–`LD6`) in a clockwise (or counter-clockwise) sequence around the center diamond:

| Step (clockwise) | Pin | Board label | Color | Compass position |
|---|---|---|---|---|
| 1 | **`PD12`** | `LD4` | Green | West (left) |
| 2 | **`PD13`** | `LD3` | Orange | North (top) |
| 3 | **`PD14`** | `LD5` | Red | East (right) |
| 4 | **`PD15`** | `LD6` | Blue | South (bottom) |

*(Stepping `PD12 -> PD13 -> PD14 -> PD15` goes **clockwise**; reversing `PD15 -> PD14 -> PD13 -> PD12` goes **counter-clockwise**.)*

Slide 13 demonstrates a working `while (1)` loop that mixes **bare-metal register input** (`GPIOA->IDR`) with **HAL output and delay functions** (`HAL_GPIO_WritePin`, `HAL_Delay`):

```c
while (1)
{
    GPIOA->MODER &= ~(3 << 0);                     // Configure PA0 as input (00)

    if (GPIOA->IDR & (1 << 0))                     // If blue button PA0 is pressed (HIGH)
    {
        HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12, GPIO_PIN_SET);
        HAL_Delay(1000);                           // Wait 1.0 s (PD12 stays ON)
        HAL_GPIO_WritePin(GPIOD, GPIO_PIN_13, GPIO_PIN_SET);
        HAL_Delay(1500);                           // Wait 1.5 s (PD12..13 ON)
        HAL_GPIO_WritePin(GPIOD, GPIO_PIN_14, GPIO_PIN_SET);
        HAL_Delay(2000);                           // Wait 2.0 s (PD12..14 ON)
        HAL_GPIO_WritePin(GPIOD, GPIO_PIN_15, GPIO_PIN_SET);
        HAL_Delay(2500);                           // Wait 2.5 s (all 4 ON)
    }
    else
    {
        HAL_GPIO_WritePin(GPIOD,
            GPIO_PIN_12 | GPIO_PIN_13 | GPIO_PIN_14 | GPIO_PIN_15,
            GPIO_PIN_RESET);                       // Turn ALL 4 LEDs OFF simultaneously
        HAL_Delay(500);                            // Wait 0.5 s
    }
}
```

**Two important idioms highlighted on slide 13:**
1. **Bitwise OR of `GPIO_PIN_x` masks (`"Quick & Clever"`):**
   In STM32 HAL, each `GPIO_PIN_n` constant is a single-bit mask (`GPIO_PIN_12 = 0x1000`, `GPIO_PIN_13 = 0x2000`, `GPIO_PIN_14 = 0x4000`, `GPIO_PIN_15 = 0x8000`). Combining them with `|` gives `0xF000`, and `HAL_GPIO_WritePin(GPIOD, 0xF000, GPIO_PIN_RESET)` writes `0xF000 << 16` (`0xF0000000`) to `GPIOD->BSRR` in **one single atomic bus write**, turning all four LEDs off at the exact same instant (no staggered flicker!).
2. **`HAL_Delay()` is a blocking delay:**
   `HAL_Delay(ms)` spins in a busy-wait loop polling the 1 ms `SysTick` timer until `ms` milliseconds elapse. While the CPU is stuck inside `HAL_Delay()`, **no other code in `while (1)` executes**:
   - Once the button is detected pressed, the `if` branch locks the CPU for $1000 + 1500 + 2000 + 2500 = \mathbf{7000\ \text{ms}\ (7\ \text{seconds})}$ before re-reading `PA0`! Releasing the button mid-sequence does **not** stop the remaining LEDs from lighting up.
   - Conversely, in the `else` branch, `HAL_Delay(500)` blinds the CPU for **500 ms**, so a quick button tap shorter than 0.5 s can be missed completely.
   - To make button presses responsive during animations, real firmware replaces blocking `HAL_Delay()` calls with **external interrupts (`EXTI0`)** or **non-blocking `HAL_GetTick()` / hardware timer state machines** (the exact lesson from [[CMPE453 L08 - Interrupt handling]] and [[CMPE453 L09 - Timers and counters]]).

> [!warning] Watch out: code smells and typos on slide 13
> 1. **Init inside `while (1)`**: `GPIOA->MODER &= ~(3 << 0);` is placed **inside** the infinite `while (1)` loop. Pin direction/mode only needs to be configured **once during initialization** before `while (1)`. Running it every loop iteration wastes cycles and blurs setup vs runtime logic (note also that the snippet assumes `RCC->AHB1ENR` clocks and `GPIOD` output modes were already set up by CubeMX's `MX_GPIO_Init()`).
> 2. **Cumulative bar-graph, not a single-LED chase**: Inside `if`, each LED is set with `GPIO_PIN_SET` and **never reset** until `else`. So LEDs stay cumulatively lit (`PD12` stays ON for the entire 7 s while `PD13`, `PD14`, `PD15` pile on). For a true "one LED at a time" clockwise chase (slide 12's wording), you must `GPIO_PIN_RESET` the previous LED (or reset all before setting the next).
> 3. **Slide comment typos**: Slide 13 writes `Ied` instead of `LED` (`// PIN12 Ied is on for 1 sec`) and `simultaneusy` instead of `simultaneously` (`// TURN OFF them all simultaneusy`).

> [!question]- Check (slide 12, compass order): Starting from the **Green** LED (`PD12`), list the exact sequence of pins (`PDxx`), board labels (`LDx`), and colors to sweep **clockwise** around the STM32F407G-DISC1 compass diamond, and then **counter-clockwise** starting from `PD12`.
> - **Clockwise:** `PD12` (`LD4`, Green, West) $\rightarrow$ `PD13` (`LD3`, Orange, North) $\rightarrow$ `PD14` (`LD5`, Red, East) $\rightarrow$ `PD15` (`LD6`, Blue, South).
> - **Counter-clockwise:** `PD12` (`LD4`, Green) $\rightarrow$ `PD15` (`LD6`, Blue) $\rightarrow$ `PD14` (`LD5`, Red) $\rightarrow$ `PD13` (`LD3`, Orange).

> [!question]- Check (slide 13, pin masks & blocking delay): Look at the slide 13 `while (1)` loop: (a) Why does `HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12 | GPIO_PIN_13 | GPIO_PIN_14 | GPIO_PIN_15, GPIO_PIN_RESET);` turn all four LEDs off simultaneously? (b) If the user presses the button for 0.1 s at $t = 0$ and immediately releases it, how long until the LEDs actually turn off, and why?
> (a) Each `GPIO_PIN_n` constant is a one-hot bitmask (`0x1000`–`0x8000`); OR-ing them forms `0xF000`, which `HAL_GPIO_WritePin()` writes in a **single atomic `GPIOD->BSRR` store** (`0xF000 << 16`), clearing all four pins on the exact same clock edge.
> (b) **`7000 ms` (7 seconds)** ($1000 + 1500 + 2000 + 2500\ \text{ms}$). Because **`HAL_Delay()` is a blocking delay**, once the `if` branch starts, the CPU cannot re-evaluate `GPIOA->IDR` until all four `HAL_Delay()` calls finish and `while (1)` loops back to the `if` test.

## Key formulas and terms

| Formula / Pattern | Meaning |
|---|---|
| `RCC->AHB1ENR \|= (1U << port_idx);` | Enable GPIO port clock (`A=0, B=1, C=2, D=3, E=4`) on AHB1 |
| $\text{MODER bits for pin } n = [2n+1 : 2n]$ | 2-bit mode field location in 32-bit `GPIOx->MODER` ($n \in [0, 15]$) |
| `GPIOx->MODER &= ~(3U << (2 * n));` | Clear pin $n$'s 2-bit mode field to `00` (Input) without altering other pins |
| `GPIOx->MODER \|= (mode << (2 * n));` | Set pin $n$'s mode (`00` In, `01` Out, `10` AF, `11` Analog) after clearing |
| `GPIOx->BSRR = (1U << n);` | Atomically **SET** pin $n$ to `1` (lower 16 bits `BS0..BS15`) |
| `GPIOx->BSRR = (1U << (n + 16));` | Atomically **RESET** pin $n$ to `0` (upper 16 bits `BR0..BR15`) |
| `GPIOx->IDR & (1U << n)` | Test logic level (`0` or non-zero) on input pin $n$ |

| Term | Meaning |
|---|---|
| Clock gating | Disabling peripheral clocks at reset for power management; unclocked GPIO ports ignore writes |
| `RCC` | Reset and Clock Control peripheral, accessed as a C struct pointer (`RCC->AHB1ENR`) |
| `AHB1` / `AHB2` | Advanced High-Performance Bus 1 (`GPIO`, `DMA`, `RCC`, `CRC`) and 2 (`USB OTG FS`, camera) |
| `MODER` | 32-bit GPIO mode register (2 bits/pin: `00` Input, `01` Output, `10` Alternate Function, `11` Analog) |
| `ODR` | Output Data Register (16-bit output latch; `\|=` / `&= ~` is a slower, non-atomic read-modify-write) |
| `BSRR` | Bit Set/Reset Register (32-bit write-only atomic output control; `0` = no action; `BSx` wins over `BRx`) |
| `IDR` | Input Data Register (read-only live logic level of pins `0..15`) |
| `HAL` | Hardware Abstraction Layer (`HAL_GPIO_WritePin`, `HAL_GPIO_TogglePin`): hides registers, portable across STM32, still needs port & pin |
| `BSP` | Board Support Package (`BSP_LED_Toggle(LED6)` in `stm32f4_discovery.c`): board-specific wrapper on top of HAL hiding port & pin |
| `HAL_Delay(ms)` | Blocking millisecond delay using `SysTick`; stalls main-loop input polling until it returns |
| `Ctrl + H` / `Ctrl + Space` | STM32CubeIDE shortcuts for Workspace C/C++ Search and Content Assist autocomplete |

## Check yourself

> [!question]- 1. Write the complete **bare-metal** STM32F4 C initialization and loop (using only `RCC`, `MODER`, `IDR`, and `BSRR` — no HAL/BSP) that turns the **Red LED (`PD14`)** ON while the blue User button (`PA0`) is pressed and OFF when released.
> ```c
> // Step 1: Enable clocks for GPIOA (bit 0) and GPIOD (bit 3)
> RCC->AHB1ENR |= (1U << 0) | (1U << 3);
>
> // Step 2: Configure PA0 as Input (00) and PD14 as Output (01 -> bits 29:28)
> GPIOA->MODER &= ~(3U << 0);
> GPIOD->MODER &= ~(3U << 28);
> GPIOD->MODER |=  (1U << 28);
>
> // Step 3: Poll IDR and drive BSRR atomically
> while (1)
> {
>     if (GPIOA->IDR & (1U << 0))
>         GPIOD->BSRR = (1U << 14);        // SET PD14 (bit 14)
>     else
>         GPIOD->BSRR = (1U << (14 + 16)); // RESET PD14 (bit 30)
> }
> ```

> [!question]- 2. A main loop toggles `PD12` using `GPIOD->ODR |= (1U << 12);` while a timer interrupt simultaneously clears `PD15` using `GPIOD->ODR &= ~(1U << 15);`. Occasionally, `PD15` stays stuck HIGH even though the ISR ran. Explain the exact mechanism of this bug and fix both lines.
> `ODR |=` and `ODR &=` are **non-atomic read-modify-write** operations (`LDR` $\rightarrow$ modify $\rightarrow$ `STR`). If the timer ISR fires after main's `LDR` (which read `PD15 = 1`) and before main's `STR`, the ISR sets `PD15 = 0`, and then main writes back its stale register value with `PD15 = 1`, erasing the ISR's change.
> **Fix:** Use atomic `BSRR` writes in both places:
> - Main: `GPIOD->BSRR = (1U << 12);`
> - ISR: `GPIOD->BSRR = (1U << (15 + 16));` (i.e., `1U << 31`).

> [!question]- 3. Write a **single** C statement using `GPIOD->BSRR` that simultaneously turns **Green (`PD12`)** and **Red (`PD14`)** ON while turning **Orange (`PD13`)** and **Blue (`PD15`)** OFF on the exact same clock cycle.
> ```c
> GPIOD->BSRR = (1U << 12) | (1U << 14) | (1U << (13 + 16)) | (1U << (15 + 16));
> // Equivalently: GPIOD->BSRR = (1U << 12) | (1U << 14) | (1U << 29) | (1U << 31);
> ```
> Because `BS12` (bit 12), `BS14` (bit 14), `BR13` (bit 29), and `BR15` (bit 31) all sit in one 32-bit register and `0` bits have no effect, a single store updates all four LEDs atomically.

> [!question]- 4. You are porting a prototype from the `STM32F407G-DISC1` Discovery board to a custom company PCB that uses an `STM32F407` with LEDs moved to `PB0` and `PB1`. Which of these three calls breaks immediately because of the board change, which only needs updated port/pin arguments, and which gives maximum toggle speed: `BSP_LED_Toggle(LED6)`, `HAL_GPIO_TogglePin(...)`, or `GPIOB->BSRR = ...`?
> - **Breaks on a custom PCB:** `BSP_LED_Toggle(LED6)` — it relies on the Discovery-board-specific BSP file (`stm32f4_discovery.c`) hardwired to `PD12`–`PD15`.
> - **Needs only updated port/pin arguments (portable across STM32 boards/families):** `HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_0)`.
> - **Maximum toggle speed (minimal cycles & atomic):** direct register write `GPIOB->BSRR = (1U << 0);` / `(1U << 16);`.

> [!question]- 5. List **three** concrete improvements you would make to the slide 13 `while (1)` code to turn it into a clean, responsive, single-LED clockwise chase.
> 1. **Move `GPIOA->MODER &= ~(3U << 0);` out of `while (1)`** into one-time initialization before the loop (and ensure `RCC->AHB1ENR` clocks for `GPIOA` and `GPIOD` and `GPIOD->MODER` output setup run there too).
> 2. **Turn off the previous LED before lighting the next** (e.g., reset all four LEDs or reset `PD12` when turning on `PD13`), so only one LED moves clockwise instead of all four staying cumulatively ON.
> 3. **Replace blocking `HAL_Delay()` calls** with a non-blocking `HAL_GetTick()` timer check (or a hardware timer / `EXTI0` interrupt) so releasing or pressing `PA0` is detected immediately instead of waiting up to 7 seconds (or 500 ms in `else`).

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L11 - ARM Cortex and STM32F4]]
- AVR GPIO comparison: [[CMPE453 L03.1 - IO port programming]], [[CMPE453 L03.2 - Bitwise operations]], [[CMPE453 L04 - Digital input and pull-ups]]
- Interrupts & non-blocking timing context: [[CMPE453 L08 - Interrupt handling]], [[CMPE453 L09 - Timers and counters]]
- Original slides (PDF): [Lecture12_ARM_GPI0.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_12/Lecture12_ARM_GPI0.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_12/Lecture12_ARM_GPI0.pdf`
- Quiz: [[CMPE453 L12 - ARM GPIO - quiz]]

Slides not embedded: 1 (title).
