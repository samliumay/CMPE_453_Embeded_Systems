---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L12 - ARM GPIO
type: quiz
questions: 12
---

# CMPE453 L12 - ARM GPIO - quiz

Lesson note: [[CMPE453 L12 - ARM GPIO]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. AVR vs STM32F4 GPIO: the three-step workflow and clock gating (slide 2)

### Q1 (slide 2)

![[cmpe453_lecture_12_lecture12_arm_gpio_p002.jpg]]

Unlike the `ATmega328P` where writing `DDRB` and `PORTB` immediately drives pins, list the **three mandatory ordered steps** for `STM32F4` GPIO, explain **why** Step 1 exists, and state what happens at runtime if you skip Step 1.

> [!success]- Answer
> - **Mandatory 3 steps:** **(1) Enable GPIO port clock** (`RCC->AHB1ENR`) $\to$ **(2) Configure pin mode** (`GPIOx->MODER`) $\to$ **(3) Read / write GPIO** (`IDR` / `ODR` / `BSRR`).
> - **Why Step 1 exists:** Peripheral clocks reset **OFF** (clock gating saves dynamic power $P \propto C V^2 f$).
> - **Skipping Step 1:** No fault or error is raised; unclocked GPIO registers silently **ignore all writes** to `MODER`/`ODR`/`BSRR`, leaving the LED permanently off.

## 2. Step 1: Enabling GPIO clocks via `RCC->AHB1ENR` and the AHB bus (slides 3-4)

### Q2 (slide 3)

![[cmpe453_lecture_12_lecture12_arm_gpio_p003.jpg]]

Write **one** bare-metal C statement that safely enables the clocks for both `GPIOA` (User button) and `GPIOD` (User LEDs) in `RCC->AHB1ENR`, give the combined hex bitmask, and explain what breaks if you use `=` instead of `|=`.

> [!success]- Answer
> - **Bit mapping:** In `RCC->AHB1ENR`, `GPIOAEN` = bit **`0`** (`0x01`) and `GPIODEN` = bit **`3`** (`0x08`), combined mask = **`0x09`**.
> - **Safe C statement:** `RCC->AHB1ENR |= (1U << 0) | (1U << 3);`
> - **Why `=` breaks the system:** Direct assignment writes `0` to every other bit in `AHB1ENR`, disabling clocks to all previously enabled AHB1 peripherals (other GPIO ports, `DMA`, `CRC`).

### Q3 (slide 4)

![[cmpe453_lecture_12_lecture12_arm_gpio_p004.jpg]]

Fill in the blanks: **AHB** stands for `_____`; in `RCC->AHB1ENR`, the C operator `->` means `_____`; on `STM32F407`, the **AHB1** bus connects `_____`, whereas the **AHB2** bus connects `_____`.

> [!success]- Answer
> - **Acronym & operator:** **AHB** = **Advanced High-Performance Bus**; `->` dereferences the CMSIS struct pointer `RCC` (`RCC_TypeDef *` at `0x40023800`) to access its `AHB1ENR` register member.
> - **Bus peripherals:** **AHB1** = **`GPIO`, `DMA`, `RCC`, `CRC`**; **AHB2** = **`USB OTG FS`, camera interface (`DCMI`)**.

## 3. Step 2: Configuring pin modes with `GPIOx->MODER` (slide 5)

### Q4 (slide 5)

![[cmpe453_lecture_12_lecture12_arm_gpio_p005.jpg]]

Each STM32F4 GPIO pin uses a 2-bit field `[2n+1 : 2n]` in `GPIOx->MODER` (`00` Input, `01` Output, `10` Alternate Function, `11` Analog). Write the exact **two** bare-metal C lines (with unsigned shifts) to configure **`PD15`** (Blue LED) safely as a General-Purpose Output without disturbing `PD0`–`PD14`.

> [!success]- Answer
> - **Bit positions for `PD15` ($n = 15$):** $2n = 30 \implies$ bits **`[31:30]`** (use `U` suffix so shifting into bit 31 avoids signed-shift undefined behavior).
> - **Step 1 (clear both bits):** `GPIOD->MODER &= ~(3U << 30);` (`3U = 0b11`).
> - **Step 2 (set Output `01`):** `GPIOD->MODER |= (1U << 30);` (preserves `PD0`–`PD14`, unlike plain `=`).

### Q5 (slide 5)

![[cmpe453_lecture_12_lecture12_arm_gpio_p005.jpg]]

Pin `PD12` is currently configured in **Alternate Function mode (`10`)**. A programmer attempts to switch `PD12` to General-Purpose Output (`01`) by executing only `GPIOD->MODER |= (1U << 24);` (omitting the clear step). Show the bitwise result on bits `[25:24]` and name the mode `PD12` actually enters.

> [!success]- Answer
> - **Bitwise operation on `MODER[25:24]`:** Existing `10` OR-ed with `01` gives `10 | 01 =` **`11`**.
> - **Resulting mode:** `11` puts `PD12` into **Analog mode** instead of Output — always clear both bits (`GPIOD->MODER &= ~(3U << 24);`) before OR-ing the new mode.

## 4. Step 3: Output writes (`ODR` vs `BSRR`) and atomic bit control (slides 6-7)

### Q6 (slide 6)

![[cmpe453_lecture_12_lecture12_arm_gpio_p006.jpg]]

Explain why `GPIOD->BSRR = (1U << 12);` is superior to `GPIOD->ODR |= (1U << 12);` in interrupt-driven firmware by tracing the exact CPU instruction sequence of both statements when an ISR modifies `PD14` concurrently.

> [!success]- Answer
> - **`ODR |=` (3-instruction non-atomic RMW):** Compiles to `LDR` (reads `ODR` with old `PD14`) $\to$ `ORR` (sets bit 12) $\to$ `STR`. If an ISR modifies `PD14` between `LDR` and `STR`, main's `STR` writes back the stale `PD14`, **clobbering the ISR's change**.
> - **`BSRR =` (1-instruction atomic store):** Compiles to a single **`STR`** where `0` bits take no action, eliminating the ISR race window completely while running faster.

### Q7 (slide 7)

![[cmpe453_lecture_12_lecture12_arm_gpio_p007.jpg]]

Using RM0090's `GPIOx_BSRR` layout (`bits 0..15` = `BSy` set, `bits 16..31` = `BRy` reset at `y + 16`), determine the exact effect on `GPIOD` of executing: (a) `GPIOD->BSRR = 0;` and (b) `GPIOD->BSRR = (1U << 5) | (1U << 21);`.

> [!success]- Answer
> - **(a) `GPIOD->BSRR = 0;`:** **No action on any pin** — writing `0` to `BSy`/`BRy` leaves `ODR` completely unchanged (resetting pins requires writing `1` to upper bits `16..31`).
> - **(b) Bit decode:** Bit `5` = **`BS5`** (SET `PD5`); bit `21` ($5 + 16$) = **`BR5`** (RESET `PD5`).
> - **Priority rule:** When both `BSx` and `BRx` are set in the same write, **`BSx` (SET) has priority**, so `PD5` is driven **HIGH (`1`)**.

## 5. Reading digital inputs with `IDR`: User button `PA0` and Green LED `PD12` (slide 8)

### Q8 (slide 8)

![[cmpe453_lecture_12_lecture12_arm_gpio_p008.jpg]]

Examine this `STM32F407G-DISC1` snippet:

```c
if (GPIOA->IDR & (1U << 0))
    GPIOD->BSRR = (1U << 12);
else
    GPIOD->BSRR = (1U << 28);
```

Explain: (a) why pressing the blue button makes `GPIOA->IDR & (1U << 0)` true, (b) why the `else` branch writes `1U << 28`, and (c) which two `RCC->AHB1ENR` bits must be enabled beforehand.

> [!success]- Answer
> - **(a) Active-high button:** On `STM32F407G-DISC1`, blue button `B1` (`PA0`) has an external pull-down to GND and connects to `3.3 V` when pressed, so `IDR` bit `0` reads **`1`** while pressed (`BS12` turns Green LED `PD12` ON).
> - **(b) Why bit `28`:** Reset bit `BRn` sits at `n + 16`, so for `PD12`, `BR12 = 12 + 16 =` **bit `28`**, atomically resetting `PD12` LOW (OFF).
> - **(c) Required clocks:** Both **`GPIOAEN` (bit `0`)** for input `PA0` and **`GPIODEN` (bit `3`)** for output `PD12` (`RCC->AHB1ENR |= (1U << 0) | (1U << 3);`).

## 6. Hardware Abstraction Layer (HAL), Board Support Package (BSP), and CubeIDE navigation (slides 9-11)

### Q9 (slide 9)

![[cmpe453_lecture_12_lecture12_arm_gpio_p009.jpg]]

Compare **`HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_15)`** and **`BSP_LED_Toggle(LED6)`** in terms of (a) what hardware details each hides, and (b) which one survives porting the firmware to a custom `STM32F407` PCB with LEDs on `PB0`/`PB1`.

> [!success]- Answer
> - **(a) Abstraction layers:** **HAL** hides raw registers (`MODER`, `BSRR`, `ODR`) but still requires `(port, pin)` arguments; **BSP** wraps HAL in board-specific code (`stm32f4_discovery.c`) to hide even the port and pin behind `LED6`.
> - **(b) Custom PCB portability:** **`HAL_GPIO_TogglePin`** survives cleanly by changing arguments to `(GPIOB, GPIO_PIN_0)`; **`BSP_LED_Toggle(LED6)`** breaks because it hardcodes the Discovery board's `PD15` wiring.

### Q10 (slides 10-11)

![[cmpe453_lecture_12_lecture12_arm_gpio_p010.jpg]]
![[cmpe453_lecture_12_lecture12_arm_gpio_p011.jpg]]

In `STM32CubeIDE`, fill in the blanks: shortcut `_____` opens Workspace C/C++ Search to locate `BSP_LED_Toggle` inside `stm32f4_discovery.c`, shortcut `_____` triggers Content Assist autocomplete after typing `BSP_LED_`, and `BSP_LED_Toggle(Led)` delegates underneath to the HAL call `_____`.

> [!success]- Answer
> - **IDE shortcuts:** **`Ctrl + H`** opens **Workspace C/C++ Search**; **`Ctrl + Space`** opens **Content Assist** (autocomplete and parameter signatures).
> - **Underlying HAL call:** Inside `stm32f4_discovery.c`, `BSP_LED_Toggle(Led)` calls **`HAL_GPIO_TogglePin(GPIO_PORT[Led], GPIO_PIN[Led])`** (for `LED6`: `GPIOD`, `GPIO_PIN_15`).

## 7. Lab walkthrough: 4-LED clockwise sequence with `HAL_GPIO_WritePin` and `HAL_Delay` (slides 12-13)

### Q11 (slide 12)

![[cmpe453_lecture_12_lecture12_arm_gpio_p012.jpg]]

Starting from the Green LED (`PD12`, West) on `STM32F407G-DISC1`, write the exact pin, `LD` label, and color order for (a) a **clockwise** sweep and (b) a **counter-clockwise** sweep around the four Port D user LEDs.

> [!success]- Answer
> - **Compass map:** `PD12` (`LD4`, Green, W), `PD13` (`LD3`, Orange, N), `PD14` (`LD5`, Red, E), `PD15` (`LD6`, Blue, S).
> - **(a) Clockwise (W $\to$ N $\to$ E $\to$ S):** **`PD12` (`LD4`, Green) $\to$ `PD13` (`LD3`, Orange) $\to$ `PD14` (`LD5`, Red) $\to$ `PD15` (`LD6`, Blue)**.
> - **(b) Counter-clockwise (W $\to$ S $\to$ E $\to$ N):** **`PD12` (`LD4`, Green) $\to$ `PD15` (`LD6`, Blue) $\to$ `PD14` (`LD5`, Red) $\to$ `PD13` (`LD3`, Orange)**.

### Q12 (slide 13)

![[cmpe453_lecture_12_lecture12_arm_gpio_p013.jpg]]

In slide 13's `while (1)` loop, the `if (GPIOA->IDR & (1 << 0))` branch turns on `PD12` (`1000 ms`), `PD13` (`1500 ms`), `PD14` (`2000 ms`), and `PD15` (`2500 ms`) with `HAL_Delay()`, while `else` calls `HAL_GPIO_WritePin(GPIOD, GPIO_PIN_12 | GPIO_PIN_13 | GPIO_PIN_14 | GPIO_PIN_15, GPIO_PIN_RESET);`. Explain: (a) why OR-ing all four pin masks clears the LEDs on the exact same clock edge, (b) how long the LEDs stay locked ON if the button is tapped for only $0.1\text{ s}$ at $t = 0$, and (c) one structural bug with `GPIOA->MODER &= ~(3 << 0);` inside `while (1)`.

> [!success]- Answer
> - **(a) Simultaneous clear:** One-hot masks `GPIO_PIN_12..15` OR to `0xF000`, which `HAL_GPIO_WritePin(..., GPIO_PIN_RESET)` writes as `0xF0000000` in **one single-cycle atomic `GPIOD->BSRR` store**.
> - **(b) Blocking delay lockup:** Because **`HAL_Delay()` is blocking**, the CPU stalls for $1000 + 1500 + 2000 + 2500 = \mathbf{7000\ \text{ms}}$ (**7 s**) before `while (1)` can re-read `PA0` and enter `else` (use `HAL_GetTick()` or `EXTI0` for responsiveness).
> - **(c) Redundant `MODER` write:** `GPIOx->MODER` retains its setting across loop passes, so `GPIOA->MODER &= ~(3U << 0);` belongs in **one-time initialization before `while (1)`**, not inside the loop.
