---
course: CMPE 453 Embedded Systems
lecture: 12
title: "ARM GPIO: STM32F4 clocks, MODER, ODR/BSRR/IDR, HAL and BSP"
tags: [cmpe453, lecture]
slides: lectures/lecture_12/Lecture12_ARM_GPI0.pdf
---
# CMPE 453 · Lecture 12 · ARM GPIO

> [!summary] In short
> - Unlike AVR (ports always clocked), **STM32F4 GPIO always takes 3 ordered steps**: **(1) enable port clock** in `RCC->AHB1ENR` (clock gating for power savings), **(2) set pin mode** in `GPIOx->MODER`, and **(3) read/write** via `IDR`, `ODR`, or `BSRR`.
> - **`RCC->AHB1ENR`** clocks **AHB1** peripherals (`GPIO`, `DMA`, `RCC`, `CRC`): bit `0` = `GPIOA`, `1` = `GPIOB`, `2` = `GPIOC`, `3` = `GPIOD`, `4` = `GPIOE`. Always use **`|=`** so other clocks stay enabled.
> - **`GPIOx->MODER`** gives **2 bits per pin** at `[2n+1 : 2n]`: `00` Input, `01` Output, `10` Alternate Function, `11` Analog. Always **clear both bits first** (`&= ~(3U << (2*n))`) before `|=` to prevent stray bits creating Analog (`11`).
> - **`GPIOx->ODR`** (`|=` / `&= ~`) is a 3-instruction **non-atomic** RMW (`LDR` $\to$ modify $\to$ `STR`) vulnerable to ISR races; **`GPIOx->BSRR`** is a single-store **atomic** write-only register (`bits 0..15` set, `bits 16..31` reset; `0` = no action; use `=`, never `|=`; `BSx` beats `BRx`).
> - **`GPIOx->IDR`** reads live input levels (blue button `PA0` on `STM32F407G-DISC1` is **active-high** via external pull-down).
> - Above bare-metal registers sit **HAL** (`HAL_GPIO_WritePin`/`TogglePin`, portable across STM32, needs port & pin) and **BSP** (`BSP_LED_Toggle(LED6)`, board-specific wrapper on HAL hiding port & pin). `HAL_Delay()` is **blocking** and stalls button polling.

> [!tip] Paired Lab Connection
> - **Lab 5** (**STM32F407 ARM GPIO LED Blinking**, `CMPE453_Lab05_GPIO_Section02.pdf`): directly implements this lecture's bare-metal (`RCC->AHB1ENR`, `MODER`, `BSRR`, `IDR`) and HAL (`HAL_GPIO_WritePin`, `HAL_Delay`) control of user button `PA0` and the four Port D compass LEDs (`PD12`–`PD15`).
> - **Lab 6** (**PWM in STM32**, `CMPE453_Lab06_PWM_Section02.pdf`): reconfigures those same `PD12`–`PD15` pins in `GPIOD->MODER` from General-Purpose Output (`01`) to **Alternate Function (`10`)** so `TIM4_CH1..CH4` can drive hardware PWM dimming.

## 1. AVR vs STM32F4 GPIO: the three-step workflow and clock gating (slide 2)

### Slide 2 · Mandatory 3-step STM32 GPIO workflow
![[cmpe453_lecture_12_lecture12_arm_gpio_p002.jpg]]

- On ATmega328P ([[CMPE453 L03.1 - IO port programming]]), I/O ports are always clocked (`DDRB` + `PORTB` suffice). On STM32F4, every peripheral clock resets **OFF** (clock gating saves dynamic power $P \propto C V^2 f$).
- Mandatory sequence: **(1) Enable clock (`RCC->AHB1ENR`) $\to$ (2) Configure mode (`GPIOx->MODER`) $\to$ (3) Access pin (`IDR` / `ODR` / `BSRR`)**.

> [!warning] Watch out: #1 STM32 beginner bug (and filename typo)
> - **Forgetting Step 1 (`RCC->AHB1ENR`)** throws no error or fault — writes to `MODER`/`BSRR` are silently **ignored** by unclocked latches and the LED stays dead.
> - Source PDF filename typo: `Lecture12_ARM_GPI0.pdf` uses digit **`0`** instead of letter **`O`** (and slide 1 writes `Led` instead of `LED`). Hardware and C code always use **`GPIO`**.

> [!question]- Check (slide 2): Why do STM32F4 GPIO programs fail silently if you skip Step 1, and what are the three ordered steps?
> - **Why silent failure occurs:** Every peripheral clock resets **OFF** (clock gating saves dynamic power), so unclocked GPIO registers silently ignore writes to `MODER`/`ODR`/`BSRR` without raising a fault.
> - **Mandatory 3-step sequence:** **(1) Enable GPIO port clock** (`RCC->AHB1ENR`) $\to$ **(2) Configure pin mode** (`GPIOx->MODER`) $\to$ **(3) Read / write GPIO** (`IDR` / `ODR` / `BSRR`).

## 2. Step 1: Enabling GPIO clocks via `RCC->AHB1ENR` and the AHB bus (slides 3-4)

### Slide 3 · Enabling port clocks in `RCC->AHB1ENR`
![[cmpe453_lecture_12_lecture12_arm_gpio_p003.jpg]]

- **`RCC`** (**Reset and Clock Control**) is a CMSIS struct in the STM32F4 headers; **`AHB1ENR`** gates clocks for GPIO ports (`GPIOA`–`GPIOK`, MCU-dependent).
- Bits map alphabetically from `0`: `0` = `GPIOA`, `1` = `GPIOB`, `2` = `GPIOC`, `3` = `GPIOD` (LEDs), `4` = `GPIOE` (`RCC_AHB1ENR_GPIOAEN`, `RCC_AHB1ENR_GPIODEN`).
- Enable `GPIOD` and `GPIOA` with `RCC->AHB1ENR |= (1U << 3);` and `|= (1U << 0);` before accessing port registers.

> [!warning] Watch out
> - **Always use `|=`, never `=`** on `RCC->AHB1ENR`; writing `=` clears every other port/DMA clock bit!
> - Slide 3 loosely says `AHB1ENR` *"powers up"* parts of the MCU — strictly, it enables the **clock signal** (clock gating) rather than switching a voltage rail.

> [!question]- Check (slide 3): Write one C statement to enable clocks for both `GPIOA` (button) and `GPIOD` (LEDs) safely, and state what breaks if you write `=` instead of `|=`.
> - **Bit mapping in `RCC->AHB1ENR`:** `GPIOAEN` = bit **`0`** (`1U << 0` = `0x01`) and `GPIODEN` = bit **`3`** (`1U << 3` = `0x08`), combined mask = `0x09`.
> - **Safe C statement:** `RCC->AHB1ENR |= (1U << 0) | (1U << 3);` (sets bits `0` and `3` while keeping all other bits intact).
> - **Why `=` breaks the system:** Direct assignment writes `0` to every other bit in `AHB1ENR`, immediately disabling clocks to all previously enabled AHB1 peripherals (other GPIO ports, `DMA`, `CRC`).

### Slide 4 · AHB1 / AHB2 bus domains and `RCC->` struct pointer
![[cmpe453_lecture_12_lecture12_arm_gpio_p004.jpg]]

- **AHB** = **Advanced High-Performance Bus**: **`AHB1`** carries `GPIO`, `DMA`, `RCC`, `CRC` (fast single-cycle pin toggling); **`AHB2`** carries `USB OTG FS` and camera (`DCMI`). Slower peripherals (`USART`, `SPI`, `I2C`, timers) sit on `APB1`/`APB2`.
- CMSIS maps peripheral register blocks as C structs (`RCC_TypeDef *` at `0x40023800`), so **`RCC->AHB1ENR`** dereferences a struct pointer to the register at offset `0x30`.

> [!question]- Check (slide 4): Expand **AHB**, explain what the `->` operator means in `RCC->AHB1ENR`, and list the peripherals on **AHB1** vs **AHB2**.
> - **Acronym & C operator:** **AHB** = **Advanced High-Performance Bus**; `->` dereferences the CMSIS struct pointer `RCC` (`RCC_TypeDef *` at `0x40023800`) to access its `AHB1ENR` register field.
> - **Bus domains:** **AHB1** carries `GPIO`, `DMA`, `RCC`, and `CRC`; **AHB2** carries `USB OTG FS` and the camera interface (`DCMI`).

## 3. Step 2: Configuring pin modes with `GPIOx->MODER` (slide 5)

### Slide 5 · Two-bit `MODER` fields and clear-before-set rule
![[cmpe453_lecture_12_lecture12_arm_gpio_p005.jpg]]

- Each port has 16 pins $\times$ **2 bits/pin** $= 32$ bits in `GPIOx->MODER`, with pin $n \in \{0..15\}$ occupying bits **`[2n+1 : 2n]`**: `00` = Input (default), `01` = Output, `10` = Alternate Function, `11` = Analog.
- **Clear before `|=`:** Always clear both bits with `&= ~(3U << (2*n))` before OR-ing the new pattern — skipping the clear turns an AF pin (`10`) into **Analog (`11`)** via `10 | 01 = 11`! (Other config registers—`OTYPER` push-pull, `OSPEEDR` low, `PUPDR` no pull—default cleanly for LEDs.)

> [!warning] Watch out: signed shift trap on pin 15
> Slide 5 writes `~(3 << 24)`. For **pin 15** (`2 * 15 = 30`), shifting signed `3 << 30` writes into the sign bit (bit 31), causing **C undefined behavior**. Always use unsigned literals: `~(3U << (2 * n))` and `(1U << (2 * n))`.

> [!question]- Check (slide 5): Pin `PD15` is currently in Alternate Function mode (`10`). (a) What mode does it enter if you run only `GPIOD->MODER |= (1U << 30);`? (b) Write the exact two C lines to configure `PD15` as Output (`01`) safely.
> - **(a) Bit-slice corruption:** Pin `15` occupies `MODER` bits `[2n+1 : 2n] = [31:30]`. OR-ing `01` onto existing `10` yields `10 | 01 = 11` (**Analog mode**).
> - **(b) Safe clear-before-set:** Clear both bits first (`3U = 0b11` shifted to bit `2 * 15 = 30`), then set Output (`01`):
>   `GPIOD->MODER &= ~(3U << 30);` followed by `GPIOD->MODER |= (1U << 30);`.

## 4. Step 3: Output writes (`ODR` vs `BSRR`) and atomic bit control (slides 6-7)

### Slide 6 · `ODR` read-modify-write vs atomic `BSRR`
![[cmpe453_lecture_12_lecture12_arm_gpio_p006.jpg]]

- **`GPIOx->ODR |= (1U << 12)`** compiles to **3 instructions** (`LDR` $\to$ `ORR` $\to$ `STR`): if an ISR updates another `GPIOD` pin between `LDR` and `STR`, main's stale write-back **erases the ISR's change** (RMW race).
- **`GPIOx->BSRR = (1U << 12)`** compiles to **1 atomic `STR`** — faster, zero ISR race window, and capable of setting and resetting different pins on the same port in one cycle.

> [!question]- Check (slide 6): Trace the exact 3-instruction sequence of `GPIOD->ODR |= (1U << 12);` and explain how an ISR modifying `PD14` loses its update unless both use `BSRR`.
> - **3-instruction RMW (`ODR |=`):** `LDR` (reads current `ODR` with `PD14 = 0`) $\to$ `ORR` (sets bit 12 in a CPU register) $\to$ `STR` (writes the whole register back).
> - **ISR race hazard:** If an ISR preempts between `LDR` and `STR` and sets `PD14 = 1`, main's subsequent `STR` writes back its stale copy with `PD14 = 0`, erasing the ISR's update.
> - **Why `BSRR` eliminates the race:** `GPIOD->BSRR = (1U << 12);` executes as a **single atomic `STR`** where `0` bits take no action, leaving `PD14` untouched.

### Slide 7 · `GPIOx->BSRR` bit layout (`BS`/`BR`) and priority
![[cmpe453_lecture_12_lecture12_arm_gpio_p007.jpg]]

- Write-only 32-bit register: **lower 16 bits `0..15` (`BSy`)** set `ODRy = 1`; **upper 16 bits `16..31` (`BRy` at bit `y + 16`)** reset `ODRy = 0`; writing **`0`** to any bit means **no action**.
- **Priority rule:** Writing `1` to both `BSx` and `BRx` for the same pin simultaneously $\implies$ **`BSx` (SET) wins**.

> [!warning] Watch out: `BSRR` traps
> - **Never use `|=` on `BSRR`!** It is write-only (reads back `0x0000`), so `|=` adds a wasted read and breaks single-instruction atomicity. Always write `=`.
> - **Never forget `+ 16` to reset:** `GPIOD->BSRR = (0 << 12);` does **nothing** (`0` = no action); clearing `PD12` requires `GPIOD->BSRR = (1U << 28);`.

> [!question]- Check (slide 7): Trace what happens to Port D after (a) `GPIOD->BSRR = 0;` and (b) `GPIOD->BSRR = (1U << 5) | (1U << 21);`.
> - **(a) `GPIOD->BSRR = 0;`:** **Nothing changes** on Port D — in `BSRR`, writing `0` to any `BSy`/`BRy` bit means **no action** (clearing `PD12..15` requires writing `1`s to bits `28..31`, i.e., `0xFU << 28`).
> - **(b) Bit decode:** Bit **`5`** = `BS5` (SET `PD5`), and bit **`21`** ($5 + 16$) = `BR5` (RESET `PD5`).
> - **Hardware priority rule:** When both `BSx` and `BRx` are written `1` simultaneously, **`BSx` (SET) wins**, so `PD5` is driven **HIGH (`1`)**.

## 5. Reading digital inputs with `IDR`: User button `PA0` and Green LED `PD12` (slide 8)

### Slide 8 · Polling `GPIOA->IDR` (`PA0`) to drive `PD12`
![[cmpe453_lecture_12_lecture12_arm_gpio_p008.jpg]]

- **`GPIOx->IDR`** (STM32 equivalent of AVR `PINx`) reflects live logic levels of pins `0..15`; mask pin 0 with `GPIOA->IDR & (1U << 0)`.
- Unlike typical active-low AVR pull-up buttons ([[CMPE453 L04 - Digital input and pull-ups]]), `STM32F407G-DISC1`'s blue button `B1` (`PA0`) has an external **pull-down** to GND and switches to `3.3 V`, making it **active-high** (pressed = `1`).

> [!question]- Check (slide 8): In slide 8's button-LED snippet, explain (a) why the `else` branch writes `1 << 28`, (b) why pressed evaluates true (`1`), and (c) which two `RCC->AHB1ENR` bits must be set first.
> - **(a) Why bit `28` (`1U << 28`):** In `GPIOD->BSRR`, reset bits sit in the upper half-word at **`BRn = n + 16`**; for Green LED `PD12` ($n = 12$), `BR12 = 12 + 16 =` **bit `28`**, atomically resetting `PD12` LOW (OFF).
> - **(b) Active-high button logic:** On `STM32F407G-DISC1`, blue button `B1` (`PA0`) has an external pull-down to GND and switches to `3.3 V` when pressed, so `GPIOA->IDR & (1U << 0)` is non-zero (`1`) while held.
> - **(c) Required clock bits:** Both **`bit 0` (`GPIOAEN`)** for input `PA0` and **`bit 3` (`GPIODEN`)** for output `PD12` must be set via `RCC->AHB1ENR |= (1U << 0) | (1U << 3);`.

## 6. Hardware Abstraction Layer (HAL), Board Support Package (BSP), and CubeIDE navigation (slides 9-11)

### Slide 9 · Bare-metal registers vs HAL vs BSP
![[cmpe453_lecture_12_lecture12_arm_gpio_p009.jpg]]

- **Three layers:**
  1. **Bare-metal CMSIS** (`GPIOD->BSRR = ...`): fastest, chip-specific registers.
  2. **HAL** (`HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_15)`): hides registers, portable across STM32 families, **still takes port and pin**.
  3. **BSP** (`BSP_LED_Toggle(LED6)`): board-specific wrapper **on top of HAL** (`stm32f4_discovery.c`) that hides even port and pin — breaks on custom PCBs without that board file.

> [!warning] Slide typo (`BSSR`) and HAL/BSP conflation
> - Slide 9 bullet 3 misspells **`BSRR`** as **`BSSR`** (*"Get away frm MODER and BSSR"*, plus `frm` and missing `)` in bullet 4). Always write **`BSRR`** (Bit Set/Reset Register).
> - Slide 9 lists `BSP_LED_Toggle(LED6);` under **"HAL library:"** — `BSP_*` belongs to the **Board Support Package**, a layer **above** HAL.

> [!question]- Check (slide 9): Compare `HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_15)` and `BSP_LED_Toggle(LED6)` in what hardware details each hides and which one survives moving to a custom STM32F407 PCB.
> - **HAL (`HAL_GPIO_TogglePin`):** Hides internal registers (`MODER`, `BSRR`, `ODR`) but still takes `(port, pin)` arguments — it **survives** moving to a custom PCB simply by updating those arguments.
> - **BSP (`BSP_LED_Toggle`):** Wraps HAL in Discovery-specific code (`stm32f4_discovery.c`) to hide even port and pin behind `LED6`, tying it directly to the Discovery board wiring.

### Slide 10 · Tracing `BSP_LED_Toggle` with `Ctrl + H`
![[cmpe453_lecture_12_lecture12_arm_gpio_p010.jpg]]

- **`Ctrl + H`** runs Workspace C/C++ Search in STM32CubeIDE (or `F3` / `Ctrl + Click` to jump directly to definitions).
- Inspecting `stm32f4_discovery.c` shows `BSP_LED_Toggle(Led)` is a one-line table lookup into `HAL_GPIO_TogglePin(GPIO_PORT[Led], GPIO_PIN[Led])`, which itself uses `ODR`/`BSRR`.

> [!warning] Slide typo
> The left Search box on slide 10 accidentally concatenates the argument (`BSP_LED_ToggleLED6`); the results pane on the right searches the correct symbol `'BSP_LED_Toggle'`.

> [!question]- Check (slide 10): What does `Ctrl + H` open in STM32CubeIDE, and which HAL function does `BSP_LED_Toggle(LED6)` actually invoke inside `stm32f4_discovery.c`?
> - **Shortcut:** **`Ctrl + H`** opens **Workspace C/C++ Search** (while `F3` / `Ctrl + Click` jumps straight to a symbol's definition).
> - **Underlying HAL call:** `BSP_LED_Toggle(LED6)` looks up `GPIO_PORT[Led]`/`GPIO_PIN[Led]` and invokes **`HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_15)`**.

### Slide 11 · Autocomplete in STM32CubeIDE (`Ctrl + Space`)
![[cmpe453_lecture_12_lecture12_arm_gpio_p011.jpg]]

- Pressing **`Ctrl + Space`** in STM32CubeIDE triggers **Content Assist**, listing every matching `BSP_*`, `HAL_*`, and CMSIS register symbol along with its exact parameter list and return type.
- Pressing `Ctrl + Space` a second time switches to **Template Proposals** (standard code snippets), avoiding guesswork over verbose STM32 names.
- Using Content Assist prevents hard-to-spot typos (like `BSSR` vs `BSRR` or mismatched `BSP_LED_Toggle` arguments) directly at edit time.

> [!warning] Watch out
> Slide 11's popup shows a zero-arg wrapper `BSP_LED_Toggle(void)` whereas slide 10's official Discovery BSP takes `Led_TypeDef Led`. Always trust your project's own header shown by `Ctrl + Space` / `F3`.

> [!question]- Check (slide 11): Which CubeIDE shortcut lists available `BSP_LED_*` functions and their exact parameter signatures as you type?
> - **Shortcut:** **`Ctrl + Space`** opens **Content Assist** (autocomplete), showing matching `BSP_*`, `HAL_*`, and CMSIS symbols with exact parameter lists.
> - **Extra tip:** Pressing `Ctrl + Space` a second time cycles to **Template Proposals**, helping prevent typos like `BSSR` vs `BSRR`.

## 7. Lab walkthrough: 4-LED clockwise sequence with `HAL_GPIO_WritePin` and `HAL_Delay` (slides 12-13)

### Slide 12 · Compass LED layout and chase direction
![[cmpe453_lecture_12_lecture12_arm_gpio_p012.jpg]]

- The lab pairs blue user button **`B1` (`PA0`)** with four user LEDs (**`LD3`–`LD6`**) arranged in a compass diamond on `STM32F407G-DISC1`.
- **Clockwise** from West: `PD12` (`LD4`, Green, W) $\to$ `PD13` (`LD3`, Orange, N) $\to$ `PD14` (`LD5`, Red, E) $\to$ `PD15` (`LD6`, Blue, S); reverse for **counter-clockwise**.
- Watch the swapped numbering (`LD4` on `PD12`, `LD3` on `PD13`) when mapping CubeMX pins to board directions.

> [!question]- Check (slide 12): Starting at `PD12` (Green), write the exact pin-and-color order for a **counter-clockwise** LED sweep.
> - **Compass positions:** `PD12` (`LD4`, Green) = West, `PD13` (`LD3`, Orange) = North, `PD14` (`LD5`, Red) = East, `PD15` (`LD6`, Blue) = South.
> - **Counter-clockwise order (W $\to$ S $\to$ E $\to$ N):** **`PD12` (`LD4`, Green) $\to$ `PD15` (`LD6`, Blue) $\to$ `PD14` (`LD5`, Red) $\to$ `PD13` (`LD3`, Orange)**.

### Slide 13 · 4-LED HAL loop: pin-mask OR and blocking `HAL_Delay()`
![[cmpe453_lecture_12_lecture12_arm_gpio_p013.jpg]]

- **Simultaneous multi-pin update:** OR-ing one-hot masks (`GPIO_PIN_12 | ... | GPIO_PIN_15` = `0xF000`) lets `HAL_GPIO_WritePin(..., GPIO_PIN_RESET)` write `0xF000 << 16` to `GPIOD->BSRR` in **one atomic cycle**.
- **Blocking `HAL_Delay()`:** Spins on the 1 ms `SysTick` timer, stalling `while (1)` for $1000 + 1500 + 2000 + 2500 = \mathbf{7000\ \text{ms}}$ inside `if` (and `500 ms` inside `else`), blinding button reads until it finishes. Responsive designs use `HAL_GetTick()` state machines or `EXTI0` interrupts.

> [!warning] Watch out: code smells and typos on slide 13
> 1. **`GPIOA->MODER &= ~(3 << 0);` is inside `while (1)`** — move one-time pin configuration before the loop.
> 2. **Cumulative bar-graph, not a single-LED chase** — `if` never resets the prior LED, so all 4 pile on for 7 s until `else` clears them.
> 3. Comment typos: `Ied` instead of `LED` and `simultaneusy` instead of `simultaneously`.

> [!question]- Check (slide 13): In slide 13's loop, (a) why does OR-ing `GPIO_PIN_12..15` clear all four LEDs on the same clock edge, and (b) if the button is tapped for 0.1 s at $t = 0$, how long before the LEDs turn off?
> - **(a) Atomic multi-pin clear:** `GPIO_PIN_12 | GPIO_PIN_13 | GPIO_PIN_14 | GPIO_PIN_15` produces the 16-bit mask `0xF000`, which `HAL_GPIO_WritePin(..., GPIO_PIN_RESET)` shifts left by 16 (`0xF0000000`) into **one single-cycle `GPIOD->BSRR` store**.
> - **(b) Total blocking delay:** Once `if` enters, blocking `HAL_Delay()` calls stall the CPU for $1000 + 1500 + 2000 + 2500 = \mathbf{7000\ \text{ms}}$ (**7 s**) before `while (1)` can re-read `GPIOA->IDR` and enter `else`.

## Key formulas and terms
| Pattern / Term | Meaning |
|---|---|
| `RCC->AHB1ENR \|= (1U << port);` | Clock-gate enable on AHB1 (`A=0, B=1, C=2, D=3, E=4`); always `\|=`, never `=` |
| `MODER` bit slice `[2n+1 : 2n]` | 2 bits/pin (`00` In, `01` Out, `10` AF, `11` Analog); clear `&= ~(3U << 2*n)` before `\|=` |
| `ODR` vs `BSRR` | `ODR` (`\|=` / `&= ~`) = 3-step non-atomic RMW; `BSRR` (`=`) = 1-step atomic write-only (`0..15` SET, `16..31` RESET; `BSx` wins) |
| `GPIOx->IDR & (1U << n)` | Read live logic level of pin $n$ (Discovery `PA0` button is active-high via external pull-down) |
| `AHB1` / `AHB2` | High-speed buses: `AHB1` (`GPIO`, `DMA`, `RCC`, `CRC`), `AHB2` (`USB OTG FS`, `DCMI`) |
| `HAL` vs `BSP` | `HAL` hides registers (portable, takes port & pin); `BSP` wraps HAL to hide port & pin (board-specific) |
| `HAL_Delay(ms)` | Blocking `SysTick` wait; stalls main-loop polling (use `HAL_GetTick()` or `EXTI` for responsiveness) |
| `Ctrl + H` / `Ctrl + Space` | STM32CubeIDE Workspace C/C++ Search and Content Assist autocomplete |

## Check yourself
> [!question]- 1. Write the complete **bare-metal** STM32F4 C code (`RCC`, `MODER`, `IDR`, `BSRR` only) that lights **Red LED (`PD14`)** while `PA0` is pressed and turns it OFF when released.
> ```c
> RCC->AHB1ENR |= (1U << 0) | (1U << 3);    // Clock GPIOA & GPIOD
> GPIOA->MODER &= ~(3U << 0);               // PA0 = Input (00)
> GPIOD->MODER &= ~(3U << 28);              // Clear PD14 (bits 29:28)
> GPIOD->MODER |=  (1U << 28);              // PD14 = Output (01)
> while (1) {
>     if (GPIOA->IDR & (1U << 0)) GPIOD->BSRR = (1U << 14);
>     else                        GPIOD->BSRR = (1U << 30); // 14 + 16
> }
> ```

> [!question]- 2. Main runs `GPIOD->ODR |= (1U << 12);` while a timer ISR runs `GPIOD->ODR &= ~(1U << 15);`, and `PD15` occasionally stays stuck HIGH. Explain the race and fix both lines.
> - **RMW race trace:** Main executes `LDR` (reads `ODR` with `PD15 = 1`) $\to$ timer ISR preempts and clears `PD15 = 0` $\to$ main resumes `ORR`/`STR`, writing back its stale `PD15 = 1` and erasing the ISR's clear.
> - **Atomic `BSRR` fix:** Replace main's write with `GPIOD->BSRR = (1U << 12);` (`BS12`) and the ISR's write with `GPIOD->BSRR = (1U << 31);` (`BR15 = 15 + 16 = 31`).

> [!question]- 3. Write **one** C statement using `GPIOD->BSRR` to turn **Green (`PD12`)** and **Red (`PD14`)** ON while turning **Orange (`PD13`)** and **Blue (`PD15`)** OFF on the exact same clock cycle.
> - **BSRR half-word rule:** lower 16 bits (`0..15`) hold SET bits **`BSn = n`**; upper 16 bits (`16..31`) hold RESET bits **`BRn = n + 16`** (`0` bits take no action).
> - **SET (ON):** Green `PD12` $\to$ `BS12` = bit **`12`** (`1U << 12`); Red `PD14` $\to$ `BS14` = bit **`14`** (`1U << 14`).
> - **RESET (OFF):** Orange `PD13` $\to$ `BR13 = 13 + 16 =` bit **`29`** (`1U << 29`); Blue `PD15` $\to$ `BR15 = 15 + 16 =` bit **`31`** (`1U << 31`).
> - Single atomic store (`=`, never `|=`):
> ```c
> GPIOD->BSRR = (1U << 12) | (1U << 14) | (1U << 29) | (1U << 31); // 0xA0005000U
> ```

> [!question]- 4. Porting from `STM32F407G-DISC1` to a custom `STM32F407` PCB with LEDs on `PB0`/`PB1`: which call breaks (`BSP_LED_Toggle`, `HAL_GPIO_TogglePin`, or `GPIOB->BSRR`), which only needs new arguments, and which toggles fastest?
> - **Breaks:** **`BSP_LED_Toggle(LED6)`** (hardwired to Discovery's `PD15` inside `stm32f4_discovery.c`).
> - **Only needs new arguments:** **`HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_0)`** (portable across STM32 ports/pins).
> - **Fastest & atomic:** **`GPIOB->BSRR = (1U << 0);`** (single-instruction atomic `STR`).

> [!question]- 5. List **three** fixes to convert slide 13's `while (1)` loop into a clean, responsive, single-LED clockwise chase.
> - **(1) Hoist one-time init:** Move `GPIOA->MODER &= ~(3U << 0);` out of `while (1)` into setup before the loop.
> - **(2) Single-LED chase:** Reset the previous LED before setting the next (instead of letting all 4 pile ON).
> - **(3) Non-blocking timing:** Replace blocking `HAL_Delay()` calls with a non-blocking `HAL_GetTick()` state machine or `EXTI0` interrupt so button changes respond immediately.

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L11 - ARM Cortex and STM32F4]]
- AVR GPIO comparison: [[CMPE453 L03.1 - IO port programming]], [[CMPE453 L03.2 - Bitwise operations]], [[CMPE453 L04 - Digital input and pull-ups]]
- Interrupts & non-blocking timing context: [[CMPE453 L08 - Interrupt handling]], [[CMPE453 L09 - Timers and counters]]
- Original slides (PDF): [Lecture12_ARM_GPI0.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_12/Lecture12_ARM_GPI0.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_12/Lecture12_ARM_GPI0.pdf`
- Quiz: [[CMPE453 L12 - ARM GPIO - quiz]]

Slides not embedded: 1 (title).
