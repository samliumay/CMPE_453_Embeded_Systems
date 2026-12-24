---
course: CMPE 453 Embedded Systems
lecture: 9
title: "Timers and counters: Timer0 in Normal, CTC and Counter modes"
tags: [cmpe453, lecture]
slides: lectures/lecture_09/Lecture9.pdf
---
# CMPE 453 · Lecture 9 · Timers and counters

> [!summary] In short
> - A hardware **Timer/Counter** counts autonomously in `TCNTn` so the CPU is not trapped in a `for` delay loop.
> - Driven by system clock + **prescaler** = **timer** (delays/ticks); driven by external pin (`T0`, `T1`) = **counter** (pulse counting).
> - Three ATmega timers: **Timer0** & **Timer2** (8-bit, $0\text{–}255$) and **Timer1** (16-bit, $0\text{–}65\,535$).
> - Slides 7–24 use **ATmega32** names (`TCCR0`, `OCR0`, `TIFR`, `T0=PB0`, `OC0=PB3`). On **ATmega328P (Uno)**: `TCCR0A`/`TCCR0B`, `OCR0A`/`OCR0B`, `TIFR0`, `T0=PD4` (D4), `OC0A=PD6` (D6).
> - **Normal mode** (`WGM00=0, WGM01=0`): wraps `0xFF` $\to$ `0x00`, sets `TOV0 = 1`. Initial load: $\text{TCNT0} = 256 - N$.
> - **CTC mode** (`WGM00=0, WGM01=1`): counts `0..OCR0`, auto-clears to `0` on next clock, sets `OCF0 = 1`. Ticks $= \text{OCR0} + 1 \implies \text{OCR0} = N - 1$.
> - Clear timer flags (`TOV0`, `OCF0`) by **writing `1`** with `=` (e.g., `TIFR = 0x01;`), never `0` and avoid `|=`.
> - **Counter mode** (`CS02:00 = 110` falling, `111` rising on `T0`): counting `TOV0` overflows in a second byte extends 8-bit Timer0 to 16 bits.

## 1. Why use a Timer/Counter (slides 2–3)

### Slide 2 · Limits of software `for` delay loops
![[cmpe453_lecture_09_lecture9_p002.jpg]]

- `0xAA` (`10101010`) $\leftrightarrow$ `0x55` (`01010101`) flips all 8 pins of `PORTB`, but the empty `for` loop pins the CPU at 100% busy and ties timing to crystal frequency and compiler output.
- **Optimization trap (beyond slides):** under `avr-gcc -O1/-Os`, an empty `for` loop on a non-`volatile` counter is **deleted completely** (0 ms delay). Use `_delay_ms()` for quick busy-waits or hardware timers (+ interrupts from [[CMPE453 L08 - Interrupt handling]]) for real systems.

> [!question]- Check (slide 2): How many `PORTB` pins toggle between `0xAA` and `0x55`, and what are two failure modes of `for (i = 0; i < 42150; i++);` compared with a hardware timer?
> - **Pins toggled:** `0xAA` (`1010_1010`) and `0x55` (`0101_0101`) are exact bitwise complements, so all **8 pins** of `PORTB` invert every step.
> - **Failure modes:** The busy-wait loop pins the CPU at 100% (blocking other tasks), breaks whenever crystal frequency or compiler flags change, and is silently deleted to 0 ms under `-O1`/`-Os` unless `i` is `volatile`.

### Slide 3 · Timer vs. Counter architecture (`TCNTn`)
![[cmpe453_lecture_09_lecture9_p003.jpg]]

- **Timer path:** The internal system clock (`XTAL`) passes through the configurable **Clock Prescaler** (`/1`, `/8`, `/64`, `/256`, `/1024`) before clocking `TCNTn`, allowing the hardware to measure precise time delays independently of the CPU.
- **Counter path:** External voltage transitions arriving on dedicated pin `T0` (or `T1`) bypass the internal system prescaler completely and directly increment `TCNTn` to count external pulses or events.

> [!question]- Check (slide 3): Trace the input path into `TCNTn` in Figure 9-1 when the peripheral is used as (a) a timer vs (b) a counter.
> - **(a) Timer mode:** System Clock (`XTAL`) $\to$ **Clock Prescaler** $\to$ Counter register (`TCNTn`), measuring elapsed time.
> - **(b) Counter mode:** External Clock Events on pin **`T0`** (or `T1`) $\to$ Counter register (`TCNTn`), bypassing the system prescaler to count external pulses.

## 2. Two approaches to a time delay (slides 4–5)

### Slide 4 · Approach 1: clear to `0` and count up
![[cmpe453_lecture_09_lecture9_p004.jpg]]

- Reset counter to `0` and poll until it reaches $N$: $\text{Time} = T_{\text{tick}}\cdot N$ with $T_{\text{tick}} = 1/f_{\text{osc}}$.
- At $1\text{ MHz}$ ($T_{\text{tick}}=1\ \mu\text{s}$), a $1\text{ s}$ delay needs $10^6$ ticks—far larger than 8-bit (255) or 16-bit (65,535), requiring a prescaler and/or overflow loop.

> [!question]- Check (slide 4): With $f_{\text{osc}} = 4\text{ MHz}$ (no prescaler), find (a) $T_{\text{tick}}$, (b) elapsed time when counter reads `250` from `0`, and (c) ticks for $1\text{ ms}$ (can an 8-bit counter do it in one pass?).
> - **(a) Tick period:** $T_{\text{tick}} = 1 / f_{\text{osc}} = 1 / (4 \times 10^6\text{ Hz}) = \mathbf{0.25\ \mu\text{s}}$.
> - **(b) Elapsed time for 250 ticks:** $t = 250 \times 0.25\ \mu\text{s} = \mathbf{62.5\ \mu\text{s}}$.
> - **(c) Ticks for $1\text{ ms}$ ($1000\ \mu\text{s}$):** $N = 1000\ \mu\text{s} / 0.25\ \mu\text{s} = \mathbf{4000}$ ticks — **no**, an 8-bit timer overflows after at most 256 ticks, so a prescaler and/or multi-pass loop is required.

### Slide 5 · Approach 2: preload and wait for overflow
![[cmpe453_lecture_09_lecture9_p005.jpg]]

- Rather than polling `TCNT0` against a target count, preload an 8-bit counter with **$\text{TCNT0} = 256 - N = 1 + \texttt{0xFF} - N$** before starting the clock so it reaches `0xFF` after $N - 1$ ticks and wraps `0xFF` $\to$ `0x00` on tick $N$.
- For example, $N = 4$ ticks loads $256 - 4 = 252 = \texttt{0xFC}$ (`0xFC -> 0xFD -> 0xFE -> 0xFF -> 0x00`), raising the hardware overflow flag `TOV0 = 1` automatically at rollover.

> [!warning] Slide error (slide 5)
> The slide says *"Counter flag is cleared when it is overflow... wait upto it is cleared."* That is **backwards**: on AVR, `TOV0` is **set to `1`** on overflow (`0xFF` $\to$ `0x00`). Software waits for `1` and then clears it.

> [!question]- Check (slide 5): An 8-bit timer runs at $2\text{ MHz}$ (no prescaler) and needs a $20\ \mu\text{s}$ delay via overflow. Find $N$, initial `TCNT0` in decimal and hex, and what happens to `TOV0` at rollover.
> - **Step 1 (tick period & count):** $T_{\text{tick}} = 1 / 2\text{ MHz} = 0.5\ \mu\text{s} \implies N = 20\ \mu\text{s} / 0.5\ \mu\text{s} = \mathbf{40}$ ticks.
> - **Step 2 (Normal-mode preload):** $\text{TCNT0} = 256 - N = 256 - 40 = \mathbf{216} = 13 \times 16 + 8 = \mathbf{\texttt{0xD8}}$.
> - **Step 3 (rollover flag):** When `TCNT0` wraps `0xFF` $\to$ `0x00` on the 40th tick, hardware **sets `TOV0 = 1`** (correcting slide 5's "cleared" typo).

## 3. Core timer blocks: `TCNTn`, `OCRn`, and Waveform Generator (slide 6)

### Slide 6 · Stopwatch (`TCNTn`), alarm (`OCRn`), and Compare Unit
![[cmpe453_lecture_09_lecture9_p006.jpg]]

- Think of **`TCNTn`** as a live stopwatch (readable and writable by software, incrementing automatically on every prescaled clock tick) and **`OCRn`** as a fixed alarm register that stays constant until software writes a new target value.
- On every tick, the hardware **Compare Unit** checks equality (`TCNTn == OCRn`); when a match occurs, it signals the **Waveform Generator** to raise `OCFn`, auto-clear `TCNTn` in CTC mode, toggle an `OCn` pin, or shape a PWM pulse.

> [!question]- Check (slide 6): With `TCNT0 = 0` and `OCR0 = 50`, which register changes every clock, which stays fixed, and what exact condition triggers the Waveform Generator?
> - **Live counter:** **`TCNT0`** increments by 1 on every timer clock tick (`0, 1, 2, ...`).
> - **Fixed target & trigger:** **`OCR0`** stays fixed at `50`; the Compare Unit triggers the **Waveform Generator** on the exact equality condition **`TCNT0 == OCR0`** (`50`).

## 4. Timer0 registers and clock prescaler (slides 7–9)

### Slide 7 · `TCNT0` and `TCCR0` (ATmega32 vs. ATmega328P)
![[cmpe453_lecture_09_lecture9_p007.jpg]]

- **ATmega32 `TCCR0`:** `[FOC0 WGM00 COM01 COM00 WGM01 CS02 CS01 CS00]`.
  - `WGM00` (b6), `WGM01` (b3): `0,0` **Normal**, `0,1` **CTC**, `1,0` Phase-Correct PWM, `1,1` Fast PWM.
  - `CS02:00` (b2..0): `000` stop, `001` `/1`, `010` `/8`, `011` `/64`, `100` `/256`, `101` `/1024`, `110` `T0` falling, `111` `T0` rising.
- **ATmega328P (Uno) mapping (beyond slides):**

| Feature | ATmega32 (slides) | ATmega328P (Uno, 16 MHz) |
|---|---|---|
| Control | `TCCR0` (1 reg) | `TCCR0A` (`WGM01:00` b1:0) + `TCCR0B` (`CS02:00` b2:0) |
| Compare | `OCR0` | `OCR0A`, `OCR0B` |
| Flags | `TIFR` (`TOV0` b0, `OCF0` b1) | `TIFR0` (`TOV0` b0, `OCF0A` b1, `OCF0B` b2) |
| Pins `T0` / `OC0` | `PB0` / `PB3` | `PD4` (D4) / `OC0A = PD6` (D6), `OC0B = PD5` (D5) |

> [!warning] Watch out (slide 7)
> In ATmega32 `TCCR0`, `WGM01` (bit 3, `0x08`) and `WGM00` (bit 6, `0x40`) are **non-adjacent**. Setting bit 3 gives CTC (`0x08`); setting bit 6 gives Phase-Correct PWM (`0x40`).

> [!question]- Check (slide 7): On ATmega32 (`FOC0 = 0`, `COM01:00 = 00`): (a) find binary and hex `TCCR0` for **CTC** with **`clk/64`**; (b) decode `TCCR0 = 0x05`.
> - **(a) Encode CTC + `clk/64`** (`[FOC0(b7) WGM00(b6) COM01:00(b5:4) WGM01(b3) CS02:00(b2:0)]`):
>   - `WGM00 (b6) = 0`, `WGM01 (b3) = 1` (CTC); `CS02:00 (b2:0) = 011` (`clk/64`).
>   - Binary $\to$ hex: `0b0000_1011` = **`0x0B`**.
> - **(b) Decode `0x05` = `0b0000_0101`:**
>   - `WGM00 (b6) = 0`, `WGM01 (b3) = 0` $\implies$ **Normal mode**.
>   - `CS02:00 (b2:0) = 101` $\implies$ **`clk/1024`**.

### Slide 8 · Prescaled timer clock frequency and period
![[cmpe453_lecture_09_lecture9_p008.jpg]]

- For prescaler $N \in \{1, 8, 64, 256, 1024\}$: $f_{\text{timer}} = f_{\text{XTAL}} / N$ and $T_{\text{timer}} = N / f_{\text{XTAL}}$.
- **Example 9-1:** Normal mode (`WGM00=0, WGM01=0`), `COM01:00=00`, no prescaler (`CS02:00=001`) gives `TCCR0 = 0b0000_0001 = 0x01`.
- **Example 9-2 ($N = 1$):** $10\text{ MHz} \to 0.1\ \mu\text{s}$; $8\text{ MHz} \to 0.125\ \mu\text{s}$; $1\text{ MHz} \to 1\ \mu\text{s}$ ($16\text{ MHz}$ Uno $\to 62.5\text{ ns}$).

> [!question]- Check (slide 8): At $f_{\text{XTAL}} = 16\text{ MHz}$ (Uno) with prescaler `clk/64`, find (a) $f_{\text{timer}}$, (b) $T_{\text{timer}}$, and (c) the longest single-overflow delay of 8-bit Timer0 from `TCNT0 = 0`.
> - **(a) Timer frequency:** $f_{\text{timer}} = 16\text{ MHz} / 64 = \mathbf{250\text{ kHz}}$.
> - **(b) Tick period:** $T_{\text{timer}} = 1 / 250\text{ kHz} = \mathbf{4\ \mu\text{s}}$.
> - **(c) Max single-overflow delay:** $256 \times 4\ \mu\text{s} = 1024\ \mu\text{s} = \mathbf{1.024\text{ ms}}$.

### Slide 9 · `TIFR` flag register and write-1-to-clear
![[cmpe453_lecture_09_lecture9_p009.jpg]]

- On ATmega32, `TIFR` is shared by all 3 timers: bit 0 = **`TOV0`** (`0x01`, Timer0 overflow), bit 1 = **`OCF0`** (`0x02`, Timer0 compare match).
- **Write-1-to-clear:** clear `TOV0` with **`TIFR = 0x01;`** (never `0x00`; avoid `|=` because it reads and writes `1` back to other timers' active flags).

> [!question]- Check (slide 9): In ATmega32 `TIFR`, give the bit positions and hex masks of Timer0's two flags, state what `(TIFR & 0x01) == 0` tests, and write the line that clears `TOV0`.
> - **Bit positions & hex masks:** **`TOV0`** is bit `0` (`1 << 0` = **`0x01`**); **`OCF0`** is bit `1` (`1 << 1` = **`0x02`**).
> - **Polling test:** `(TIFR & 0x01) == 0` stays true while `TOV0 == 0` and exits the wait loop the instant Timer0 overflows (`TOV0` becomes `1`).
> - **W1C clear line:** **`TIFR = 0x01;`** (or `TIFR = (1 << TOV0);`) — writing `1` with `=` clears `TOV0` without accidentally clearing other timers' flags.

## 5. Normal mode and the three ATmega timers (slides 10–12)

### Slide 10 · Normal mode sawtooth behavior
![[cmpe453_lecture_09_lecture9_p010.jpg]]

- Selecting `WGM00 = 0` and `WGM01 = 0` puts Timer0 into **Normal mode**, where `TCNT0` counts strictly upward in a sawtooth ramp from its loaded start value up to `TOP = 0xFF` (`255`).
- On the clock edge immediately following `0xFF`, `TCNT0` wraps automatically to `0x00` (`BOTTOM`), latches `TOV0 = 1` in `TIFR`, and keeps running continuously unless software stops `TCCR0` or reloads `TCNT0`; `OCR0` never resets the counter in Normal mode.

> [!question]- Check (slide 10): Timer0 runs in Normal mode from `0` at $8\text{ MHz}$ with `clk/8`. Give the wrap-around period, and state whether setting `OCR0 = 100` resets `TCNT0` early.
> - **Timer tick period:** $T_{\text{timer}} = \text{prescaler} / f_{\text{XTAL}} = 8 / 8\text{ MHz} = \mathbf{1\ \mu\text{s}}$.
> - **Full wrap period:** An 8-bit Normal-mode counter steps through all 256 states (`0x00..0xFF` + wrap) $\implies 256 \times 1\ \mu\text{s} = \mathbf{256\ \mu\text{s}}$.
> - **Effect of `OCR0 = 100`:** **No** — Normal mode ignores `OCR0` for counter clearing (only CTC mode resets on `TCNT0 == OCR0`), so `TCNT0` still counts all the way to `0xFF`.

### Slide 11 · Comparing Timer0, Timer1, and Timer2
![[cmpe453_lecture_09_lecture9_p011.jpg]]

- **Timer0** and **Timer2** are **8-bit** ($256$ steps, single `TCCR0`/`OCR0` and `TCCR2`/`OCR2` on ATmega32); **Timer1** is **16-bit** ($65\,536$ steps, split `TCCR1A`/`TCCR1B`, dual `OCR1A`/`OCR1B`).
- `TCNTn` resets to `0`, counts up on each clock, is readable/loadable, and sets **`TOVn`** on rollover.
- ATmega32 packs all flags into one shared `TIFR`: `[7:0] = OCF2, TOV2, ICF1, OCF1A, OCF1B, TOV1, OCF0, TOV0`.

> [!question]- Check (slide 11): At $8\text{ MHz}$ (no prescaler, $T=0.125\ \mu\text{s}$), compare one full overflow period of Timer0 vs Timer1.
> - **Timer0 (8-bit):** $256 \times 0.125\ \mu\text{s} = \mathbf{32\ \mu\text{s}}$.
> - **Timer1 (16-bit):** $65\,536 \times 0.125\ \mu\text{s} = 8192\ \mu\text{s} = \mathbf{8.192\text{ ms}}$ ($256\times$ longer).

### Slide 12 · `TCCRn`, `OCRn`, and compare-flag (`OCFn`) blocks
![[cmpe453_lecture_09_lecture9_p012.jpg]]

- **Comparator signal path:** `TCCRn` picks mode and clock; `TCNTn` increments each tick, feeding the rollover detector (`TOVn`) and an **equality comparator (`=`)** against `OCRn`.
- When **`TCNTn == OCRn`**, hardware raises **`OCFn = 1`** in `TIFR` (`OCF0`, `OCF2`; Timer1 has dual comparators `OCR1A` $\to$ `OCF1A`, `OCR1B` $\to$ `OCF1B`).
- **ATmega32 vs. ATmega328P:** ATmega32 shares one `TIFR` with single `TCCR0`/`OCR0`; ATmega328P splits timers into `TCCR0A`/`TCCR0B`, `OCR0A`/`OCR0B`, and per-timer `TIFR0`/`TIFR1`/`TIFR2`.

> [!warning] Slide error (slide 12)
> The first bullet says *"`TCCRn` : 0 when reset, counts up for each pulse"*—copy-paste from `TCNTn` on slide 11. `TCCRn` is the **control register** and never counts; **`TCNTn`** counts up.

> [!question]- Check (slide 12): (a) Correct the register-behavior error in bullet 1 on slide 12. (b) What hardware condition sets `OCF0 = 1`, and where does `OCF0` live?
> - **(a) Register correction:** **`TCNTn`** is the counter register that resets to `0` and counts up on each pulse; **`TCCRn`** is a static control register holding mode and clock-select bits.
> - **(b) Compare flag:** Hardware asserts **`OCF0 = 1`** on the equality condition **`TCNT0 == OCR0`**; `OCF0` sits at **bit 1 (`0x02`) of `TIFR`** (on ATmega328P: `OCF0A` at bit 1 of `TIFR0`).

## 6. Programming Timer0 in Normal mode (slides 13–15)

### Slide 13 · Six-step Normal-mode polling recipe
![[cmpe453_lecture_09_lecture9_p013.jpg]]

- Follow this strict 6-step sequence for every polled Normal-mode delay: (1) preload `TCNT0 = 256 - N` **before** starting the clock, (2) write `TCCR0` to choose Normal mode and prescaler (starting the counter immediately), and (3) poll `TOV0` until it becomes `1`.
- Once overflow occurs: (4) stop the timer (`TCCR0 = 0;`), (5) clear the overflow flag via write-1-to-clear (`TIFR = 0x01;`), and (6) reload `TCNT0` for the next delay cycle.

> [!warning] Slide typo (slide 13)
> Step 2 says *"which mode (8-bit or 16-bit)"* (8051 leftover; AVR Timer0 is **always 8-bit**—`TCCR0` picks waveform mode + clock). Step 4 omits the stop line itself: **`TCCR0 = 0;`**.

> [!question]- Check (slide 13): (a) Why must Step 1 (load `TCNT0`) precede Step 2 (write `TCCR0`)? (b) What happens on the second call to a delay function if you omit Step 5 (`TIFR = 0x01;`)?
> - **(a) Ordering rule:** Writing a non-zero `CS02:00` field to `TCCR0` starts the timer immediately; loading `TCNT0` afterward lets the timer count from whatever stale value sat in `TCNT0`.
> - **(b) Omitting flag clear:** `TOV0` stays latched at `1` after the first overflow, so on every subsequent call `while ((TIFR & 0x01) == 0);` exits immediately with **nearly zero delay**.

### Slide 14 · Example 1: `T0Delay()` with `TCNT0 = 0x20`, `TCCR0 = 0x01`
![[cmpe453_lecture_09_lecture9_p014.jpg]]

- `main()` sets `DDRB = 0xFF;` and alternates `PORTB = 0x55;` / `0xAA;`, calling `T0Delay()` after each output.
- **`T0Delay()` 6 mandatory steps:** (1) `TCNT0 = 0x20;` preload, (2) `TCCR0 = 0x01;` start (Normal, `/1`), (3) `while ((TIFR & 0x1) == 0);` poll `TOV0`, (4) **`TCCR0 = 0;`** stop, (5) **`TIFR = 0x1;`** write-1-to-clear `TOV0`, (6) return to reload/repeat.
- Counting `0x20` (32) $\to$ rollover takes $256 - 32 = 224$ ticks: $28\ \mu\text{s}$ at $8\text{ MHz}$ ($14\ \mu\text{s}$ at $16\text{ MHz}$).

> [!question]- Check (slide 14): In `T0Delay()`, compute (a) the tick count before overflow, (b) the delay at $\text{XTAL}=8\text{ MHz}$, and (c) why the final line writes `TIFR = 0x1;` instead of `TIFR = 0x0;`.
> - **(a) Tick count:** `0x20` $= 32 \implies N = 256 - 32 = \mathbf{224}$ ticks (`0xE0`).
> - **(b) Delay at $8\text{ MHz}$ (`/1`):** $T_{\text{clock}} = 1 / 8\text{ MHz} = 0.125\ \mu\text{s} \implies 224 \times 0.125\ \mu\text{s} = \mathbf{28\ \mu\text{s}}$.
> - **(c) Flag clear:** AVR interrupt flags are **write-1-to-clear**; writing `0x0` leaves `TOV0` stuck at `1`.

### Slide 15 · Example 2: $70\ \mu\text{s}$ Normal-mode delay at $8\text{ MHz}$ (`1:8`)
![[cmpe453_lecture_09_lecture9_p015.jpg]]

- $T_{\text{clock}} = 8/8\text{ MHz} = 1\ \mu\text{s} \implies N = 70$ ticks $\implies \text{TCNT0} = 256 - 70 = 186 = \texttt{0xBA}$, `TCCR0 = 0x02`.
- Toggling `PORTB.4` (`PORTB ^= 0x10;`) every $70\ \mu\text{s}$ produces a full square-wave period of $2\cdot 70 = 140\ \mu\text{s}$ ($f\approx 7.14\text{ kHz}$).

> [!question]- Check (slide 15): Redesign Example 2 for a **$1\text{ ms}$** delay at $\text{XTAL} = 8\text{ MHz}$, Normal mode, prescaler **`1:64`**. Find $T_{\text{clock}}$, $N$, initial `TCNT0` (dec & hex), and `TCCR0` (hex).
> - **Step 1 (timer tick):** $T_{\text{clock}} = 64 / 8\text{ MHz} = \mathbf{8\ \mu\text{s}}$.
> - **Step 2 (tick count):** $N = 1000\ \mu\text{s} / 8\ \mu\text{s} = \mathbf{125}$ ticks.
> - **Step 3 (Normal-mode preload):** $\text{TCNT0} = 256 - 125 = \mathbf{131} = 128 + 3 = \texttt{0b1000\,0011} = \mathbf{\texttt{0x83}}$.
> - **Step 4 (`TCCR0` bit-fields):** Normal mode (`WGM00 (b6) = 0`, `WGM01 (b3) = 0`), `FOC0 = 0`, `COM01:00 = 00`, and `clk/64` (`CS02:00 (b2:0) = 011`) $\implies$ `0b0000_0011` = **`0x03`**.

## 7. CTC mode: Clear Timer on Compare Match (slides 16–18)

### Slide 16 · CTC sawtooth and auto-clear on `OCR0`
![[cmpe453_lecture_09_lecture9_p016.jpg]]

- Setting `WGM00 = 0` and `WGM01 = 1` (ATmega32 `TCCR0` bit 3, `0x08`) selects **CTC (Clear Timer on Compare Match)** mode, where `OCR0` replaces `0xFF` as the programmable `TOP` limit.
- Hardware automatically resets `TCNT0` to `0` on the tick after matching `OCR0` and asserts **`OCF0 = 1`** (bit 1 of `TIFR`, mask `0x02`), eliminating the software reload latency and cumulative drift inherent to Normal mode.

> [!question]- Check (slide 16): Why does CTC mode avoid Normal mode's reload drift, which register sets the top value, and which `TIFR` flag signals completion?
> - **Zero reload drift:** Hardware clears `TCNT0` to `0` automatically on compare match instead of relying on software latency to reload `256 - N`.
> - **Target & flag:** **`OCR0`** defines the top match value, and **`OCF0`** (bit 1 of `TIFR`, mask **`0x02`**) signals completion.

### Slide 17 · CTC off-by-one rule ($\text{OCR0} + 1$ clocks)
![[cmpe453_lecture_09_lecture9_p017.jpg]]

- Because `TCNT0` starts at `0`, visits every integer `0, 1, ..., OCR0`, and uses one final clock edge after matching `OCR0` to clear back to `0` and set `OCF0 = 1`, each CTC cycle spans **$N = \text{OCR0} + 1$** clocks.
- Rearranging gives the design rule **$\text{OCR0} = N - 1$** and exact delay $\text{Delay} = (\text{OCR0} + 1) \cdot (\text{prescaler} / f_{\text{XTAL}})$; forgetting the `- 1` makes every CTC delay one timer tick too long.

> [!warning] Slide typo (slide 17)
> Step 2.1 writes *"As the timer (`TCCR0`) counts up"*—it must be **`TCNT0`**. Steps 3–4 also omit waiting for `OCF0 == 1` before stopping and clearing `OCF0` with `TIFR = 0x02;`.

> [!question]- Check (slide 17): With `OCR0 = 49` starting from `TCNT0 = 0`, how many timer clocks elapse before `TCNT0` clears to `0` and `OCF0` sets? Explain why it is not 49.
> - **Clock count:** $N = \text{OCR0} + 1 = 49 + 1 = \mathbf{50}$ timer clocks.
> - **Why not 49:** States `0, 1, ..., 49` comprise **50** distinct counter values; after 49 clocks `TCNT0` reaches `49`, and the **50th** clock clears `TCNT0` back to `0` and asserts `OCF0 = 1`.

### Slide 18 · Example 3: CTC timing and `OC0` pin toggle
![[cmpe453_lecture_09_lecture9_p018.jpg]]

- `OCR0 = 9` at $8\text{ MHz}$ (`/1`, $0.125\ \mu\text{s}$) $\implies (9+1)\cdot 0.125 = 1.25\ \mu\text{s}$ per compare match. Toggling pin `OC0` (`PB3` on ATmega32; `OC0A = PD6` on Uno) every match yields full period $2\cdot 1.25 = 2.5\ \mu\text{s}$ ($400\text{ kHz}$).
- Prefix meanings: **`OC`** = output pin, **`OCF`** = flag in `TIFR`, **`OCR`** = compare register.

> [!question]- Check (slide 18): Repeat Example 3 ($8\text{ MHz}$, `/1`, CTC) with `OCR0 = 39`. Find (a) time until `OCF0` sets, and (b) square-wave period and frequency if `OC0` toggles on every match.
> - **(a) Match interval:** $T_{\text{clock}} = 1 / 8\text{ MHz} = 0.125\ \mu\text{s}$, ticks $= \text{OCR0} + 1 = 39 + 1 = 40 \implies 40 \times 0.125\ \mu\text{s} = \mathbf{5\ \mu\text{s}}$.
> - **(b) Square wave on `OC0`:** two toggles per full cycle $\implies T = 2 \times 5\ \mu\text{s} = \mathbf{10\ \mu\text{s}}$, $f = 1 / 10\ \mu\text{s} = \mathbf{100\text{ kHz}}$.

## 8. Example 4: $25.6\text{ ms}$ delay in CTC mode (slides 19–20)

### Slide 19 · Example 4 CTC program and its five bugs
![[cmpe453_lecture_09_lecture9_p019.jpg]]

- At $\text{XTAL} = 8\text{ MHz}$ with prescaler `1:1024`, each timer tick lasts $T_{\text{clock}} = 1024 / 8\text{ MHz} = 128\ \mu\text{s}$, so a $25.6\text{ ms}$ ($25\,600\ \mu\text{s}$) delay needs $N = 25\,600 / 128 = 200$ clocks $\implies \text{OCR0} = 200 - 1 = \mathbf{199}$.
- In CTC mode, software must poll bit 1 (`OCF0`, mask `0x02`), stop the clock with `TCCR0 = 0;`, and clear the compare flag via write-1-to-clear (`TIFR = 0x02;`).

> [!warning] Slide error (slide 19)
> Five errors in the C listing (the first is a silent infinite hang):
> 1. **`while((TIFR & 0x2)==0)` lacks `;`** — makes `TCCR0 = 0;` the loop body, stopping the timer on iteration 1 so `OCF0` never sets.
> 2. `TCNT = 0;` $\to$ **`TCNT0 = 0;`**.
> 3. `Void T0Delay()` $\to$ **`void T0Delay(void)`** (plus missing `#include <avr/io.h>` and prototype).
> 4. Missing semicolons after `DDRB = 0xFF` and `TCCR0 = 0x0D`.

> [!question]- Check (slide 19): (a) Why does omitting the semicolon after `while ((TIFR & 0x2) == 0)` cause an infinite hang even if all syntax errors are fixed? (b) Why poll `0x02` instead of `0x01`?
> - **(a) Missing semicolon hang:** Without `;`, the next statement (`TCCR0 = 0;`) becomes the `while` loop body, stopping the timer clock on iteration 1 while `OCF0 == 0` so `OCF0` can never become `1`.
> - **(b) Polling `0x02`:** Bit 1 (`0x02`) is **`OCF0`** (compare match); `TOV0` (`0x01`) never sets because CTC clears `TCNT0` at `199` before it ever reaches `0xFF`.

### Slide 20 · Building `TCCR0 = 0x0D` for CTC + `/1024`
![[cmpe453_lecture_09_lecture9_p020.jpg]]

- At $8\text{ MHz}$ with `1:1024`, $T_{\text{clock}} = 1024 \times 0.125 = 128\ \mu\text{s}$, so $25.6\text{ ms}$ needs $25\,600 / 128 = 200$ clocks $\implies$ **`OCR0 = 199`**.
- Bit-by-bit ATmega32 `TCCR0`: `FOC0(b7)=0`, `WGM00(b6)=0`, `COM01:00(b5:4)=00`, `WGM01(b3)=1` (CTC), `CS02:00(b2:0)=101` (`clk/1024`).
- Combining nibbles yields `0b0000_1101` = **`0x0D`** (`0x08 | 0x05`).

> [!question]- Check (slide 20): Redesign Example 4 for a **$4\text{ ms}$** delay at $\text{XTAL}=8\text{ MHz}$, CTC mode, prescaler **`1:256`**. Find $T_{\text{clock}}$, `OCR0`, and `TCCR0` (binary & hex).
> - **Step 1 (timer tick):** $T_{\text{clock}} = 256 / 8\text{ MHz} = \mathbf{32\ \mu\text{s}}$.
> - **Step 2 (CTC compare register):** $N = 4000\ \mu\text{s} / 32\ \mu\text{s} = 125$ ticks $\implies \text{OCR0} = N - 1 = 125 - 1 = \mathbf{124}$ (`0x7C`).
> - **Step 3 (`TCCR0` bit-fields):** `FOC0 (b7) = 0`, `WGM00 (b6) = 0`, `COM01:00 (b5:4) = 00`, `WGM01 (b3) = 1` (CTC), `CS02:00 (b2:0) = 100` (`clk/256`).
> - **Binary $\to$ hex:** `0b0000_1100` = **`0x0C`** (`0x08 | 0x04`).

## 9. Programming Timer0 as a counter and Example 5 (slides 21–24)

### Slide 21 · External counter pins (`T0`/`T1`) and `CS02:00`
![[cmpe453_lecture_09_lecture9_p021.jpg]]

- `CS02:00 = 110` counts **falling edges** on `T0`; `111` counts **rising edges** on `T0`.
- Pin mapping: ATmega32 `T0 = PB0`, `T1 = PB1`; ATmega328P (Uno) **`T0 = PD4` (D4)**, **`T1 = PD5` (D5)**.
- **Speed limit (beyond slides):** external pulse rate must stay below $f_{\text{clk}}/2.5$ (~$6.4\text{ MHz}$ at $16\text{ MHz}$) due to input synchronization.

> [!question]- Check (slide 21): Which two `CS02:00` settings put Timer0 in counter mode, what is the difference between them, and which physical Uno pin is `T0`?
> - **Counter clock settings:** `CS02:00 = 110` increments `TCNT0` on **`T0` falling edges**, whereas `CS02:00 = 111` increments `TCNT0` on **`T0` rising edges** (both bypass the internal prescaler).
> - **Physical pin:** On Arduino Uno (`ATmega328P`), `T0` is **`PD4` (D4)** (on ATmega32 in the slides, `T0` is `PB0`).

### Slide 22 · Example 5: 16-bit pulse counter specification
![[cmpe453_lecture_09_lecture9_p022.jpg]]

- Because `TCNT0` is only 8 bits wide (`0..255`), Example 5 cascades hardware and software to build a 16-bit pulse counter (`0..65,535`) clocked by external $1\text{ Hz}$ pulses on `T0`.
- `PORTC` mirrors the live low byte (`TCNT0`) while `PORTD` increments as the high byte on every `TOV0` rollover, giving $\text{count} = 256\cdot\text{PORTD} + \text{PORTC}$ (note Uno `PORTC` exposes only 6 I/O pins `PC0..PC5`, since `PC6` is `RESET`).

### Slide 23 · Configuring `TCCR0 = 0x06` for falling-edge counting
![[cmpe453_lecture_09_lecture9_p023.jpg]]

- Example 5 feeds a $1\text{ Hz}$ pulse train into external pin `T0` and relies on `TOV0` overflow (`0xFF` $\to$ `0x00`), which requires **Normal mode** (`WGM00 = 0` at b6, `WGM01 = 0` at b3) rather than CTC.
- Setting `CS02:00 = 110` (b2:0) selects the **external clock source on `T0`, clocked on falling edges** (`111` selects rising edges), bypassing the internal prescaler completely.
- With `FOC0 = 0` and `COM01:00 = 00`, `TCCR0` evaluates to `0b0000_0110` = **`0x06`**.

> [!warning] Slide typo (slide 23)
> The red rectangle still highlights CTC (`0 1`) left over from slide 7, whereas the actual binary `00000110` (`0x06`) has `WGM01 = 0` (**Normal mode**).

> [!question]- Check (slides 22–23): Change Example 5 to count **rising edges** in Normal mode. (a) Give `TCCR0` in binary and hex. (b) With a $1\text{ Hz}$ input, after how many seconds does `PORTD` first become `0x01`, and what is the max 16-bit count?
> - **(a) `TCCR0` bit-fields:** `FOC0 (b7) = 0`, `WGM00 (b6) = 0`, `COM01:00 (b5:4) = 00`, `WGM01 (b3) = 0` (Normal mode), and `CS02:00 (b2:0) = 111` (external `T0` **rising edge**) $\implies$ `0b0000_0111` = **`0x07`**.
> - **(b) Rollover & max count:** At $1\text{ Hz}$ ($1\text{ pulse/s}$), `TCNT0` wraps `0xFF` $\to$ `0x00` on the **256th** rising edge, setting `TOV0 = 1` and incrementing `PORTD` to `0x01` after **$256\text{ s}$**. When `PORTD:PORTC = 0xFF:0xFF`, max count is $2^{16} - 1 = \mathbf{65\,535}$ (`0xFFFF`).

### Slide 24 · Example 5 implementation (`PORTD:PORTC` rollover)
![[cmpe453_lecture_09_lecture9_p024.jpg]]

- `PORTB = 0x01;` activates `PB0`'s internal pull-up (`DDRB` defaults to `0` = input). Inside `while (1)`, `do { PORTC = TCNT0; } while ((TIFR & (1 << TOV0)) == 0);` tracks the low byte until rollover, then clears `TOV0` (`TIFR = 1 << TOV0;`) and increments `PORTD++`.

> [!warning] Slide typo (slide 24)
> Comment `//output clock source` on `TCCR0 = 0x06;` is wrong: `0x06` selects an **external input clock** on `T0` (falling edge).

> [!question]- Check (slide 24): Starting from `0x0000` on slide 24: (a) after **600** falling edges, give `PORTD` and `PORTC` in hex; (b) what happens if you delete `TIFR = 0x1 << TOV0;`?
> - **(a) 16-bit split:** $600 \div 256 = \mathbf{2}$ overflows with remainder $600 - 512 = \mathbf{88} = 5 \times 16 + 8 = \texttt{0x58} \implies$ `PORTD =` **`0x02`**, `PORTC =` **`0x58`** (`0x0258`).
> - **(b) Missing flag clear:** After pulse 256, `TOV0` remains `1` forever, so `do-while` exits immediately on every loop pass and `PORTD++` **races upward at full CPU speed**.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Timer vs Counter | Timer counts system clock via prescaler; Counter counts external edges on `T0` / `T1` |
| `TCNTn` | Count register (Timer0/2: 8-bit `0–255`; Timer1: 16-bit `0–65,535`) |
| `OCRn` | Output Compare Register compared continuously with `TCNTn` |
| `TCCR0` (ATmega32) | `FOC0 WGM00 COM01 COM00 WGM01 CS02 CS01 CS00` (ATmega328P: `TCCR0A` + `TCCR0B`) |
| `CS02:00` | `000` stop, `001` `/1`, `010` `/8`, `011` `/64`, `100` `/256`, `101` `/1024`, `110` `T0` falling, `111` `T0` rising |
| `WGM00, WGM01` | `0,0` Normal; `0,1` CTC; `1,0` Phase-Correct PWM; `1,1` Fast PWM |
| Timer clock | $f_{\text{timer}} = f_{\text{XTAL}} / N$, $T_{\text{timer}} = N / f_{\text{XTAL}}$ |
| Normal mode | Wraps `0xFF` $\to$ `0x00`, sets `TOV0 = 1`. Initial load: $\text{TCNT0} = 256 - N$ |
| CTC mode | Counts `0..OCR0`, clears on next clock, sets `OCF0 = 1`. Ticks $= \text{OCR0} + 1$, $\text{OCR0} = N - 1$ |
| `TIFR` (ATmega32) | `TOV0` = b0 (`0x01`), `OCF0` = b1 (`0x02`). ATmega328P: `TIFR0` (`TOV0`, `OCF0A`, `OCF0B`) |
| Clear flag | Write **`1`** with `=` (`TIFR = 0x01;`, `TIFR = 0x02;`), never `0`, avoid `\|=` |
| Square-wave toggle | Toggling on compare match gives period $T = 2(\text{OCR0} + 1)T_{\text{timer}}$ |
| 16-bit extension | $\text{total} = 256\cdot\text{high byte} + \text{TCNT0}$ (increment high byte on `TOV0`) |

## Check yourself
> [!question]- 1. Uno ($16\text{ MHz}$), Timer0, prescaler `1:64`, target delay **$1\text{ ms}$**. Find (a) $T_{\text{timer}}$, (b) $N$, (c) Normal-mode `TCNT0`, and (d) CTC-mode `OCR0`.
> - **(a) Tick period:** $T_{\text{timer}} = 64 / 16\text{ MHz} = \mathbf{4\ \mu\text{s}}$.
> - **(b) Tick count:** $N = 1000\ \mu\text{s} / 4\ \mu\text{s} = \mathbf{250}$ ticks.
> - **(c) Normal mode:** $\text{TCNT0} = 256 - 250 = \mathbf{6}$ (`0x06`).
> - **(d) CTC mode:** $\text{OCR0} = N - 1 = 250 - 1 = \mathbf{249}$ (`0xF9`).

> [!question]- 2. At $8\text{ MHz}$, can 8-bit Timer0 produce a **$50\text{ ms}$** delay in one pass? Find its max single-pass delay and give two ways to achieve $50\text{ ms}$.
> - **Slowest timer tick:** Maximum prescaler is `1:1024` (`CS02:00 = 101`) $\implies T_{\text{timer}} = 1024 / 8\text{ MHz} = \mathbf{128\ \mu\text{s}}$.
> - **Max single-pass 8-bit delay:** Starting from `TCNT0 = 0`, 256 ticks give $256 \times 128\ \mu\text{s} = 32\,768\ \mu\text{s} = \mathbf{32.768\text{ ms}} < 50\text{ ms}$ $\implies$ **No**, impossible in one pass.
> - **Two solutions:** (1) Loop a shorter Timer0 delay in software (e.g., call a $10\text{ ms}$ CTC/Normal delay 5 times), or (2) switch to 16-bit **Timer1** (max single-pass delay $65\,536 \times 128\ \mu\text{s} = 8.39\text{ s}$).

> [!question]- 3. Decode ATmega32 `TCCR0`: (a) `0x0A`, (b) `0x04`.
> Reference layout: `TCCR0 = [FOC0(b7) WGM00(b6) COM01(b5) COM00(b4) WGM01(b3) CS02(b2) CS01(b1) CS00(b0)]`.
> - **(a) `0x0A` = `0b0000_1010`:**
>   - `WGM00 (b6) = 0`, `WGM01 (b3) = 1` $\implies$ **CTC mode** (`0, 1`).
>   - `CS02:00 (b2:0) = 010` $\implies$ prescaler **`clk/8`** (`FOC0 = 0`, `COM01:00 = 00`).
> - **(b) `0x04` = `0b0000_0100`:**
>   - `WGM00 (b6) = 0`, `WGM01 (b3) = 0` $\implies$ **Normal mode** (`0, 0`).
>   - `CS02:00 (b2:0) = 100` $\implies$ prescaler **`clk/256`** (`FOC0 = 0`, `COM01:00 = 00`).

> [!question]- 4. At $8\text{ MHz}$ with prescaler `1:64`, Timer0 in CTC mode toggles a pin every compare match to generate a **$250\text{ Hz}$** square wave. Find half-period, ticks per toggle, and `OCR0`.
> - **Full period & half-period:** $T = 1 / 250\text{ Hz} = 4\text{ ms} \implies T_{\text{half}} = T / 2 = \mathbf{2\text{ ms}} = 2000\ \mu\text{s}$.
> - **Ticks per toggle:** $T_{\text{timer}} = 64 / 8\text{ MHz} = 8\ \mu\text{s} \implies N = 2000\ \mu\text{s} / 8\ \mu\text{s} = \mathbf{250}$ ticks.
> - **Compare register:** $\text{OCR0} = N - 1 = 250 - 1 = \mathbf{249}$ (`0xF9`).

> [!question]- 5. Why can `TIFR |= (1 << TOV0);` cause a bug when Timer1 is also running?
> - **W1C read-modify-write hazard:** `TIFR` is shared across all timers and uses write-1-to-clear flags; `|=` reads every currently set flag (such as `TOV1 = 1` or `OCF1A = 1`) as `1` and writes `1` back to them, **accidentally clearing Timer1's pending flags**.
> - **Safe clear:** Always use direct assignment `TIFR = (1 << TOV0);` — writing `0` to the other flag positions leaves them untouched.

> [!question]- 6. (beyond slides) Port Example 4 (`OCR0 = 199`, CTC, `/1024`) to ATmega328P (Uno, $16\text{ MHz}$): give the register lines and the new delay.
> - **ATmega328P register lines:** `OCR0A = 199;`, `TCCR0A = (1 << WGM01);` (CTC), `TCCR0B = (1 << CS02) | (1 << CS00);` (`/1024`), poll `while ((TIFR0 & (1 << OCF0A)) == 0);`, stop `TCCR0B = 0;`, and W1C clear `TIFR0 = (1 << OCF0A);`.
> - **New delay at $16\text{ MHz}$:** $T_{\text{timer}} = 1024 / 16\text{ MHz} = 64\ \mu\text{s}$, and $N = \text{OCR0A} + 1 = 200$ ticks $\implies 200 \times 64\ \mu\text{s} = \mathbf{12.8\text{ ms}}$ (half of the $8\text{ MHz}$ delay).

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L08 - Interrupt handling]]
- Bitwise operations (`|=`, `&=`, `^`, `1 << n`): [[CMPE453 L03.2 - Bitwise operations]]
- Internal pull-ups (`PORTB = 0x01` on input pin): [[CMPE453 L04 - Digital input and pull-ups]]
- Original slides (PDF): [Lecture9.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_09/Lecture9.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_09/Lecture9.pdf`
- Quiz: [[CMPE453 L09 - Timers and counters - quiz]]

Slides not embedded: 1 (title).
