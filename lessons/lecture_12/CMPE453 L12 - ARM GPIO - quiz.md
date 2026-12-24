---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L12 - ARM GPIO
type: quiz
questions: 12
---

# CMPE453 L12 - ARM GPIO - quiz

Lesson note: [[CMPE453 L12 - ARM GPIO]]. One question per check question of the lesson. Pick an option, then open the answer.

## 1. AVR vs STM32F4 GPIO: the three-step workflow and clock gating (slide 2)

### Q1 (slide 2)

![[cmpe453_lecture_12_lecture12_arm_gpio_p002.jpg]]

Unlike the ATmega328P where you immediately write `DDRB` and `PORTB`, what extra architectural step must come **first** on STM32F4, and **why** does STM32 require it?

- A) Unlocking Flash write protection, because GPIO pins are physically stored in Flash memory.
- B) Enabling the GPIO port's clock (clock gating) for **power management**, followed by configuring the pin and then reading/writing it.
- C) Calibrating the internal ADC, because digital outputs cannot drive 3.3 V without ADC calibration.
- D) Enabling the hardware FPU, because GPIO registers use 32-bit floating-point values.

> [!success]- Answer
> **B.** On STM32F4, peripheral clocks are disabled out of reset for **power management** (unclocked peripherals consume almost no dynamic power and ignore register writes). The mandatory three-step sequence is: **(1) Enable GPIO clock $\rightarrow$ (2) Configure GPIO pin $\rightarrow$ (3) Read / write GPIO**.
> - A: GPIO registers are memory-mapped peripheral registers, not Flash memory, so Flash unlocking is unrelated.
> - C: Digital GPIO outputs do not depend on the ADC peripheral.
> - D: GPIO registers use integer bitfields, not floating-point numbers, so the FPU is not required.

## 2. Step 1: Enabling GPIO clocks via `RCC->AHB1ENR` and the AHB bus (slides 3-4)

### Q2 (slide 3)

![[cmpe453_lecture_12_lecture12_arm_gpio_p003.jpg]]

Which C statement correctly enables the clocks for **both** `GPIOA` (User button) and `GPIOD` (User LEDs) without turning off any other AHB1 peripheral clocks?

- A) `RCC->AHB1ENR = (1U << 0) | (1U << 3);`
- B) `RCC->AHB1ENR |= (1U << 1) | (1U << 4);`
- C) `RCC->AHB1ENR |= (1U << 0) | (1U << 3);`
- D) `RCC->AHB1ENR &= ~((1U << 0) | (1U << 3));`

> [!success]- Answer
> **C.** In `RCC->AHB1ENR`, bit `0` is `GPIOAEN` and bit `3` is `GPIODEN`. Using bitwise OR-assignment (`|=`) sets bits `0` and `3` to `1` while preserving all other enabled clocks on AHB1.
> - A: Uses plain `=`, which clears every other bit in `AHB1ENR` to `0`, accidentally shutting off other AHB1 peripherals (such as `GPIOB`, `GPIOC`, `GPIOE`, or `DMA`).
> - B: Sets bits `1` (`GPIOB`) and `4` (`GPIOE`) instead of `0` (`GPIOA`) and `3` (`GPIOD`).
> - D: Uses `&= ~(...)`, which **disables** (clears) the `GPIOA` and `GPIOD` clocks instead of enabling them.

### Q3 (slide 4)

![[cmpe453_lecture_12_lecture12_arm_gpio_p004.jpg]]

What does **AHB** stand for, what does `->` mean in `RCC->AHB1ENR`, and which peripherals belong to **AHB1** vs **AHB2**?

- A) Analog Hardware Bus; `->` is a bit-shift operator; AHB1 holds USB OTG FS and camera interface while AHB2 holds GPIO and DMA.
- B) Advanced High-Performance Bus; `->` accesses the `AHB1ENR` register through a pointer to a structure (`RCC`); AHB1 holds `GPIO, DMA, RCC, CRC` and AHB2 holds `USB OTG FS, camera interface`.
- C) Auxiliary Host Bus; `->` sends data over UART; both AHB1 and AHB2 hold only timers and ADCs.
- D) Advanced High-Performance Bus; `->` performs an atomic bit reset; AHB1 holds only `GPIOA` and AHB2 holds `GPIOD`.

> [!success]- Answer
> **B.** **AHB** stands for **Advanced High-Performance Bus**. In STM32 CMSIS headers, `RCC` is a pointer to the `RCC_TypeDef` structure mapped to RCC's base address, so `->` dereferences that struct pointer to reach `AHB1ENR`. On STM32F407, **AHB1** connects `GPIO, DMA, RCC, CRC`, and **AHB2** connects `USB OTG FS` and the `camera interface`.
> - A: Wrong acronym, `->` is struct-pointer member access (not bit-shifting), and AHB1/AHB2 peripherals are swapped.
> - C: Wrong acronym, `->` has nothing to do with UART, and timers/ADCs live on APB buses rather than exclusively AHB1/AHB2.
> - D: `->` is standard C struct-pointer dereference (not an atomic reset), and **all** GPIO ports (`A`–`K`) sit on AHB1, not split across AHB1 and AHB2.

## 3. Step 2: Configuring pin modes with `GPIOx->MODER` (slide 5)

### Q4 (slide 5)

![[cmpe453_lecture_12_lecture12_arm_gpio_p005.jpg]]

Each pin on an STM32F4 GPIO port owns a 2-bit field in `GPIOx->MODER` (`00` Input, `01` Output, `10` Alternate Function, `11` Analog). Which pair of statements correctly configures **`PD15`** (Blue LED) as a **General-Purpose Output**?

- A) `GPIOD->MODER &= ~(3U << 15);` then `GPIOD->MODER |= (1U << 15);`
- B) `GPIOD->MODER &= ~(3U << 30);` then `GPIOD->MODER |= (1U << 30);`
- C) `GPIOD->MODER &= ~(3U << 30);` then `GPIOD->MODER |= (2U << 30);`
- D) `GPIOD->MODER = (1U << 30);`

> [!success]- Answer
> **B.** Pin $n$ occupies bits `2n` and `2n + 1` in `MODER`. For `PD15` ($n = 15$), $2 \times 15 = 30$, so its 2-bit field is bits `31:30`. Clearing with `~(3U << 30)` zeroes bits `31:30`, and OR-ing `(1U << 30)` writes `01` (General-purpose output) while leaving pins `PD0..PD14` unchanged.
> - A: Forgets to multiply the pin number by 2; bit 15 belongs to `PD7`, not `PD15`.
> - C: Writes `2U` (`10` = **Alternate function**) instead of `1U` (`01` = General-purpose output).
> - D: Plain `=` zeroes out bits `29:0`, resetting pins `PD0..PD14` back to input mode (`00`) instead of leaving them unchanged.

### Q5 (slide 5)

![[cmpe453_lecture_12_lecture12_arm_gpio_p005.jpg]]

Pin `PD12` was previously configured as **Alternate Function (`10`)**. A programmer tries to reconfigure `PD12` as **General-Purpose Output (`01`)** using only `GPIOD->MODER |= (1U << 24);` (skipping the clear step). What mode does `PD12` actually end up in?

- A) `00` — Input mode.
- B) `01` — General-purpose output mode (as intended).
- C) `10` — Alternate function mode (unchanged).
- D) `11` — Analog mode.

> [!success]- Answer
> **D.** Bitwise OR leaves bit 25 equal to `1` while setting bit 24 to `1`: `10 | 01 = 11`, which puts `PD12` into **Analog mode** instead of General-Purpose Output! That is why multi-bit register fields must always be cleared first (`GPIOD->MODER &= ~(3U << 24);`) before OR-ing in the new mode.
> - A: Bitwise OR can only turn `0` bits into `1`s; it can never clear `10` to `00`.
> - B: Getting `01` requires bit 25 to be `0`, which cannot happen without first clearing the field.
> - C: Bit 24 changes from `0` to `1`, so the field changes from `10` to `11`.

## 4. Step 3: Output writes (`ODR` vs `BSRR`) and atomic bit control (slides 6-7)

### Q6 (slide 6)

![[cmpe453_lecture_12_lecture12_arm_gpio_p006.jpg]]

Why is `GPIOD->BSRR = (1U << 12);` superior to `GPIOD->ODR |= (1U << 12);` for setting `PD12` in real-time embedded firmware?

- A) `BSRR` performs a single **atomic** store (faster and immune to ISR read-modify-write races), whereas `ODR |=` performs a slower, **non-atomic** read-modify-write sequence.
- B) `ODR` is read-only on STM32F4, so writing to `ODR` causes a HardFault.
- C) `BSRR` automatically enables the `RCC->AHB1ENR` clock and sets `MODER` to output at the same time.
- D) `ODR` only controls pins `0..7`, while `BSRR` controls pins `8..15`.

> [!success]- Answer
> **A.** `GPIOD->ODR |= (1U << 12)` compiles to a 3-step read-modify-write (`LDR` $\rightarrow$ `ORR` $\rightarrow$ `STR`); an ISR modifying another pin on `GPIOD` between `LDR` and `STR` gets clobbered by the stale write-back. `GPIOD->BSRR = (1U << 12)` compiles to a single **atomic** `STR` instruction because `0` bits in `BSRR` have no effect.
> - B: `ODR` is read/write (`rw`) and valid to write, just non-atomic when doing bit-level `|=`/`&=`.
> - C: `BSRR` neither enables peripheral clocks nor changes `MODER`; Steps 1 and 2 are still required.
> - D: Both `ODR` (bits `15:0`) and `BSRR` (set bits `15:0`, reset bits `31:16`) control all 16 pins (`0..15`) of a port.

### Q7 (slide 7)

![[cmpe453_lecture_12_lecture12_arm_gpio_p007.jpg]]

Using the RM0090 `GPIOx_BSRR` diagram on slide 7, what is the effect of executing `GPIOD->BSRR = (1U << 5) | (1U << 21);` (setting both `BS5` and `BR5` in the same write), and what happens if you write `GPIOD->BSRR = 0;`?

- A) Both writes clear `PD5` to `0` because `BR5` has priority and `0` resets all pins.
- B) `PD5` is **SET (`1`)** because **`BSx` has priority over `BRx`**; writing `GPIOD->BSRR = 0;` performs **no action** on any pin.
- C) `PD5` toggles to the opposite of its previous value; writing `0` disables `GPIOD`.
- D) The hardware triggers a bus fault because `BS5` and `BR5` cannot both be `1`.

> [!success]- Answer
> **B.** In `GPIOx_BSRR`, bit `5` is `BS5` (set pin 5) and bit `21` ($5 + 16$) is `BR5` (reset pin 5). Slide 7's datasheet note explicitly states: *"If both `BSx` and `BRx` are set, **`BSx` has priority**,"* so `ODR5` becomes `1`. Furthermore, writing `0` to any `BSy` or `BRy` bit produces **no action** on `ODR`, so `GPIOD->BSRR = 0;` changes nothing.
> - A: Reverses the priority rule (`BSx` wins, not `BRx`) and wrongly claims `0` resets pins (only writing `1` to `BRy` resets a pin).
> - C: `BSRR` does not have a toggle-on-both-1s mode, and writing `0` leaves all pins and clocks untouched.
> - D: Writing `1` to both bits is defined behavior (no bus fault): `BSx` simply takes priority.

## 5. Reading digital inputs with `IDR`: User button `PA0` and Green LED `PD12` (slide 8)

### Q8 (slide 8)

![[cmpe453_lecture_12_lecture12_arm_gpio_p008.jpg]]

Consider the slide 8 code for the STM32F407G-DISC1:
```c
if (GPIOA->IDR & (1 << 0))
    GPIOD->BSRR = (1 << 12);
else
    GPIOD->BSRR = (1 << 28);
```
Which statement accurately explains how this code works?

- A) Pressing the blue User button pulls `PA0` LOW (`0`), so the `else` branch turns the Green LED (`PD12`) ON via bit `28`.
- B) Pressing the blue User button drives `PA0` HIGH (`1`, active-high); `GPIOA->IDR` bit `0` becomes `1`, turning the Green LED (`PD12`) ON via `BS12` (`bit 12`), and releasing it turns `PD12` OFF via `BR12` (`bit 28 = 12 + 16`).
- C) `GPIOA->IDR` is used to output 3.3 V to the button, and bit `28` controls the Blue LED on `PD15`.
- D) The code only needs `GPIOD`'s clock enabled because `GPIOA->IDR` is read-only and works without a clock.

> [!success]- Answer
> **B.** On the STM32F407G-DISC1, the blue User button (`B1`) on `PA0` is wired **active-high** (external pull-down to GND, switches to `3.3 V` when pressed). When pressed, `GPIOA->IDR & (1 << 0)` is true, so `BS12` (`1 << 12`) sets `PD12` (Green LED `LD4`) HIGH. When released, `BR12` (`1 << 28`, where $28 = 12 + 16$) resets `PD12` LOW.
> - A: The Discovery board's `PA0` button is active-high (not active-low), and bit `28` is a **reset** bit (LED OFF), not a set bit.
> - C: `IDR` is the **Input** Data Register (read-only), and bit `28` resets pin `12` (`PD12`, Green), not `PD15` (which would use bit `15 + 16 = 31`).
> - D: Every GPIO port — even when used strictly as an input — requires its clock enabled in `RCC->AHB1ENR` (`GPIOAEN` bit `0` AND `GPIODEN` bit `3`).

## 6. Hardware Abstraction Layer (HAL), Board Support Package (BSP), and CubeIDE navigation (slides 9-11)

### Q9 (slide 9)

![[cmpe453_lecture_12_lecture12_arm_gpio_p009.jpg]]

How does calling **`BSP_LED_Toggle(LED6)`** differ from calling **`HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_15)`**?

- A) `HAL_GPIO_TogglePin()` hides internal registers (`MODER`, `BSRR`, `ODR`) but still requires the **port and pin**; `BSP_LED_Toggle(LED6)` is a **Board Support Package** wrapper on top of HAL that hides even the port and pin number behind a board-specific LED name.
- B) `BSP_LED_Toggle(LED6)` writes directly to AVR `PORTD`, whereas `HAL_GPIO_TogglePin()` only runs on Linux.
- C) `HAL_GPIO_TogglePin()` does not require knowing the port or pin, while `BSP_LED_Toggle()` requires raw `MODER` and `BSRR` bitmasks.
- D) `BSP_LED_Toggle(LED6)` works unmodified on any custom STM32 PCB regardless of which pins the LEDs are wired to.

> [!success]- Answer
> **A.** **HAL** (Hardware Abstraction Layer) abstracts away chip registers (`MODER`, `BSRR`, `ODR`, `IDR`) while still taking `(port, pin)` arguments. **BSP** (Board Support Package) sits one layer above HAL for a specific evaluation board (`STM32F407G-DISC1`), mapping `LED6` internally to `(GPIOD, GPIO_PIN_15)` so you don't need to know the port or pin number.
> - B: Both are STM32CubeF4 C functions running bare-metal on Cortex-M4 (neither targets AVR or Linux).
> - C: Completely swaps the abstraction levels of HAL and BSP.
> - D: Because BSP hardcodes the Discovery board's wiring (`LED6 -> PD15`), moving to a custom PCB with different LED pins breaks BSP unless you rewrite the board support file.

### Q10 (slides 10-11)

![[cmpe453_lecture_12_lecture12_arm_gpio_p010.jpg]]
![[cmpe453_lecture_12_lecture12_arm_gpio_p011.jpg]]

In STM32CubeIDE, which keyboard shortcuts let you (1) search the workspace to inspect what `BSP_LED_Toggle` calls under the hood and (2) pop up autocomplete suggestions after typing `BSP_LED_`, and what does `BSP_LED_Toggle` actually call inside `stm32f4_discovery.c`?

- A) (1) `Ctrl + Z`, (2) `Ctrl + C`; calls `RCC->AHB1ENR` directly.
- B) (1) `Ctrl + H` (Workspace Search), (2) `Ctrl + Space` (Content Assist); calls `HAL_GPIO_TogglePin(GPIO_PORT[Led], GPIO_PIN[Led])`.
- C) (1) `Ctrl + Space`, (2) `Ctrl + H`; calls `PORTD ^= (1 << PD15)`.
- D) (1) `Alt + F4`, (2) `Ctrl + H`; calls `HAL_Delay(1000)`.

> [!success]- Answer
> **B.** Slide 10 shows **`Ctrl + H`** (C/C++ Workspace Search) locating `BSP_LED_Toggle()` at line 208 of `stm32f4_discovery.c`, whose body is `HAL_GPIO_TogglePin(GPIO_PORT[Led], GPIO_PIN[Led]);`. Slide 11 shows **`Ctrl + Space`** opening autocomplete suggestions after typing `BSP_LED_`.
> - A: `Ctrl + Z` / `Ctrl + C` are undo/copy, and `BSP_LED_Toggle` delegates to `HAL_GPIO_TogglePin`, not `RCC->AHB1ENR`.
> - C: Swaps the two shortcuts and attributes AVR's `PORTD` syntax to STM32's BSP file.
> - D: `Alt + F4` closes the IDE, and `BSP_LED_Toggle` toggles the LED pin rather than calling `HAL_Delay`.

## 7. Lab walkthrough: 4-LED clockwise sequence with `HAL_GPIO_WritePin` and `HAL_Delay` (slides 12-13)

### Q11 (slide 12)

![[cmpe453_lecture_12_lecture12_arm_gpio_p012.jpg]]

Using the STM32F407G-DISC1 board layout on slide 12, which pin/color order sweeps **clockwise** around the four user LEDs starting from the Green LED (`PD12`, West)?

- A) `PD12` (Green) $\rightarrow$ `PD15` (Blue) $\rightarrow$ `PD14` (Red) $\rightarrow$ `PD13` (Orange).
- B) `PD12` (Green) $\rightarrow$ `PD13` (Orange) $\rightarrow$ `PD14` (Red) $\rightarrow$ `PD15` (Blue).
- C) `PD12` (Orange) $\rightarrow$ `PD13` (Green) $\rightarrow$ `PD14` (Blue) $\rightarrow$ `PD15` (Red).
- D) `PA0` (Green) $\rightarrow$ `PA1` (Orange) $\rightarrow$ `PA2` (Red) $\rightarrow$ `PA3` (Blue).

> [!success]- Answer
> **B.** Around the compass diamond on the Discovery board, `PD12` (`LD4` Green) sits West, `PD13` (`LD3` Orange) sits North, `PD14` (`LD5` Red) sits East, and `PD15` (`LD6` Blue) sits South. Stepping `PD12 -> PD13 -> PD14 -> PD15` moves West $\rightarrow$ North $\rightarrow$ East $\rightarrow$ South, which is **clockwise**.
> - A: Sweeps West $\rightarrow$ South $\rightarrow$ East $\rightarrow$ North, which is **counter-clockwise**.
> - C: Swaps the LED colors on `PD12`/`PD13` and `PD14`/`PD15`.
> - D: The user LEDs are on Port **D** (`PD12`–`PD15`), not Port A (`PA0` is the blue User button).

### Q12 (slide 13)

![[cmpe453_lecture_12_lecture12_arm_gpio_p013.jpg]]

Look closely at the slide 13 `while (1)` loop:
- Inside `if (GPIOA->IDR & (1 << 0))`, it sets `PD12`, delays `1000 ms`, sets `PD13`, delays `1500 ms`, sets `PD14`, delays `2000 ms`, sets `PD15`, delays `2500 ms`.
- Inside `else`, it calls `HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12 | GPIO_PIN_13 | GPIO_PIN_14 | GPIO_PIN_15, GPIO_PIN_RESET);` and `HAL_Delay(500);`.

Which statement about this code is **completely accurate**?

- A) Bitwise OR of `GPIO_PIN_12..15` turns all four LEDs off simultaneously in one write, and because **`HAL_Delay()` is blocking**, pressing the button briefly locks the CPU in the `if` branch for **7 seconds** (`7000 ms`) before checking `PA0` again.
- B) `HAL_GPIO_WritePin()` only accepts a single pin at a time, so OR-ing four `GPIO_PIN_x` constants causes a compile error.
- C) `HAL_Delay()` runs in the background without blocking, so releasing `PA0` after `200 ms` immediately jumps into the `else` branch and turns all LEDs off.
- D) Putting `GPIOA->MODER &= ~(3 << 0);` inside `while (1)` is required on STM32F4 because `MODER` automatically resets to `11` after every `IDR` read.

> [!success]- Answer
> **A.** Because `GPIO_PIN_12` through `GPIO_PIN_15` are one-hot bitmasks (`0x1000`–`0x8000`), OR-ing them lets `HAL_GPIO_WritePin()` clear all four pins simultaneously via one `GPIOD->BSRR` write. Because **`HAL_Delay()` is a blocking delay**, once `if` is entered, the CPU busy-waits through $1000 + 1500 + 2000 + 2500 = 7000\ \text{ms}$ (7 s) before looping back to re-read `GPIOA->IDR`.
> - B: `HAL_GPIO_WritePin()` explicitly supports bitwise-OR combinations of `GPIO_PIN_x` masks on the same port.
> - C: `HAL_Delay()` is **blocking**, not background/non-blocking — releasing the button mid-sequence is ignored until all 7 seconds elapse.
> - D: `GPIOx->MODER` retains its configured value until software changes it or the MCU resets; configuring `MODER` inside `while (1)` is redundant and belongs in one-time initialization before the loop.
