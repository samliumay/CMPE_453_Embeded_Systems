---
course: CMPE 453 Embedded Systems
lecture: 9
title: "Timers and counters: Timer0 in Normal, CTC and Counter modes"
tags: [cmpe453, lecture]
slides: lectures/lecture_09/Lecture9.pdf
---
# CMPE 453 · Lecture 9 · Timers and counters

> [!summary] In short
> - A hardware **Timer/Counter** counts ticks on its own, without keeping the CPU stuck in a `for` delay loop.
> - Driven by the system clock (through a **prescaler**) it works as a **timer** (time delays, periodic ticks). Driven by an external pin (`T0`, `T1`) it works as a **counter** (counting external pulses).
> - ATmega chips have three timers: two 8-bit timers (**Timer0** and **Timer2**, 0 to 255) and one 16-bit timer (**Timer1**, 0 to 65,535).
> - Slides 7 to 24 use **ATmega32** registers (`TCCR0`, `OCR0`, `TIFR`, `T0` = `PB0`, `OC0` = `PB3`). On the **ATmega328P** (Arduino Uno), Timer0 splits control into `TCCR0A`/`TCCR0B`, uses `OCR0A`/`OCR0B` and `TIFR0`, and has `T0` = `PD4` (D4).
> - **Normal mode** (`WGM00=0, WGM01=0`): `TCNT0` counts up to `0xFF`, wraps to `0x00`, and sets the overflow flag `TOV0 = 1`. Initial value for $N$ ticks: $\text{TCNT0} = 256 - N$.
> - **CTC mode** (`WGM00=0, WGM01=1`): `TCNT0` counts from `0` up to `OCR0`, then resets to `0` on the next clock and sets `OCF0 = 1`. Number of ticks: $\text{OCR0} + 1$, so $\text{OCR0} = N - 1$.
> - Clear timer flags (`TOV0`, `OCF0`) by writing a **1** to the flag bit in `TIFR` (for example `TIFR = 0x01;`).
> - **Counter mode** (`CS02:00 = 110` falling edge, `111` rising edge): `TCNT0` increments on external pulses at `T0`. Counting `TOV0` overflows in software extends an 8-bit timer to 16 bits.

## 1. Why use a Timer/Counter (slides 2-3)
![[cmpe453_lecture_09_lecture9_p002.jpg]]
![[cmpe453_lecture_09_lecture9_p003.jpg]]

**Notes.** Slide 2 shows a software delay loop for blinking LEDs on `PORTB`:

```c
#include <avr/io.h>

void delay100ms(void)
{
  unsigned int i;
  for (i = 0; i < 42150; i++);
}

int main(void)
{
  DDRB = 0xFF;        // PORTB is output
  while (1)
  {
    PORTB = 0xAA;
    delay100ms();
    PORTB = 0x55;
    delay100ms();
  }
  return 0;
}
```

`0xAA` is `0b10101010` and `0x55` is `0b01010101`, so every pin of `PORTB` flips on each step. The problem is that the CPU spends almost 100 % of its time running the empty `for` loop. It cannot do other work, and the magic number `42150` depends on the crystal frequency and on what code the compiler generates.

A hardware **Timer/Counter** (slide 3) is a separate peripheral inside the chip that counts in hardware while the CPU is free to run other code. Its current count lives in an internal register called **`TCNTn`** ($n = 0, 1, 2$ for Timer0, Timer1, Timer2).

Look at Figure 9-1 on slide 3. The counter has two possible clock inputs:
- **System clock (XTAL)** through a **Clock Prescaler** (divides the clock down to slower ticks): the peripheral acts as a **timer**, measuring time intervals.
- **External clock events** on a dedicated input pin (`T0` for Counter0): the peripheral acts as a **generic counter**, counting voltage transitions from outside the chip.

> [!info] Why empty `for` loops break with optimisation (beyond the slides)
> In `avr-gcc` with optimisation on (`-O1`, `-O2`, `-Os`), the compiler sees that the `for (i = 0; i < 42150; i++);` loop has no observable effect because `i` is not `volatile`. It deletes the entire loop, and the delay becomes 0 ms. That is why avr-libc provides `_delay_ms()` (which uses assembly loops tuned to `F_CPU`) for quick busy-waits, and why real programs use hardware timers (often with interrupts from [[CMPE453 L08 - Interrupt handling]]).

> [!question]- Check (slide 2): In the program on slide 2, `PORTB` alternates between `0xAA` and `0x55`. (a) Write both values in 8-bit binary and say how many pins of `PORTB` change state at each step. (b) Give two reasons why a hardware timer is better than `for (i = 0; i < 42150; i++);`.
> (a) `0xAA` = `0b10101010` and `0x55` = `0b01010101`. Every bit is the inverse of the other, so all **8 pins** of `PORTB` change state at each step.
> (b) First, the `for` loop ties up 100 % of the CPU time so the CPU cannot do other work during the delay. Second, the delay length depends on the clock speed and on compiler settings (the compiler can even delete an empty loop when optimising). A hardware timer counts on its own with exact clock-based timing.

> [!question]- Check (slide 3): Using Figure 9-1 on slide 3, explain the difference between using a Timer/Counter as a **timer** and using it as a **counter**. Trace the input path to `TCNTn` in both cases.
> - **As a timer:** the input comes from the **System Clock** (XTAL), goes through the **Clock Prescaler**, and then drives the **Counter** that increments `TCNTn`. Because the system clock period is known, the count measures elapsed time.
> - **As a counter:** the input comes from **External Clock Events** on a dedicated input pin (`T0` for Counter0), bypassing the system clock prescaler, and drives the **Counter** directly. Each pulse on the pin increments `TCNTn`, counting external events.

## 2. Two approaches to a time delay (slides 4-5)
![[cmpe453_lecture_09_lecture9_p004.jpg]]
![[cmpe453_lecture_09_lecture9_p005.jpg]]

**Notes.** Slides 4 and 5 show the general microcontroller view of a timer/counter: a multiplexer picks either the **Oscillator** (for a time delay) or an **External source** (for counting) and feeds the **Counter register**, which drives a **Flag**.

There are two basic ways to build a time delay from a counter register:

| | Approach 1: Clear and wait (slide 4) | Approach 2: Count until overflow (slide 5) |
|---|---|---|
| Starting value | Clear counter to `0` | Load counter with $\text{max} + 1 - N$ |
| Stopping condition | Wait until counter reaches target value $N$ | Wait until counter rolls over (`0xFF` to `0x00`) and sets the overflow flag |
| Time formula | $\text{Time} = T_{\text{tick}} \times N$ | $N = \text{Time} / T_{\text{tick}}$, initial load $= 256 - N$ (8-bit) |

**Approach 1 (slide 4).** Clear the counter to `0` and watch it climb. Each oscillator tick increments the counter by 1. The tick period is $T_{\text{tick}} = 1 / f_{\text{osc}}$, so the elapsed time ("A.O.Time" = amount of time) is:

$$\text{Time} = T_{\text{tick}} \times \text{register content}$$

Slide 4 example: $f_{\text{osc}} = 1\ \text{MHz} \implies T_{\text{tick}} = 1 / 10^6\ \text{s} = 1\ \mu\text{s}$. A 1 s delay needs $10^6$ ticks. (Note that $10^6$ is larger than an 8-bit register's 255 or even a 16-bit register's 65,535, so in practice you combine a prescaler with software rounds.)

**Approach 2 (slide 5).** Instead of comparing the counter value in software, load the counter near the top so that it **overflows** after exactly $N$ ticks. On an 8-bit counter (0 to 255 = `0xFF`), there are 256 possible values, so:

$$\text{initial value} = 256 - N = \text{0x100} - N = 1 + \text{0xFF} - N$$

Slide 5 example: $f_{\text{osc}} = 1\ \text{MHz}$ ($T_{\text{tick}} = 1\ \mu\text{s}$), desired delay $= 4\ \mu\text{s} \implies N = 4$ ticks. Load `256 - 4 = 252 = 0xFC`:
- Tick 1: `0xFC` $\to$ `0xFD`
- Tick 2: `0xFD` $\to$ `0xFE`
- Tick 3: `0xFE` $\to$ `0xFF`
- Tick 4: `0xFF` $\to$ `0x00` (overflow! The overflow flag becomes **1**.)

> [!warning] Slide error
> Slide 5 says: *"Counter flag is cleared when it is overflow. Load counter register, wait upto it is cleared."* That is backwards. On the AVR, the overflow flag (`TOV0`) is **set (becomes 1)** when the counter overflows from `0xFF` to `0x00`. Your program loads `TCNT0` and waits until the flag becomes **1** (as slides 9, 11, 13 and 14 show correctly). Afterward, software clears the flag for the next round.

> [!question]- Check (slide 4): An oscillator runs at $4\ \text{MHz}$ with no prescaler. (a) What is one tick period? (b) If the counter starts at `0` and now reads `250`, how much time has passed? (c) How many ticks are needed for a $1\ \text{ms}$ delay, and can an 8-bit counter count that many in one pass?
> (a) $T_{\text{tick}} = 1 / (4 \times 10^6\ \text{Hz}) = \mathbf{0.25\ \mu\text{s}}$.
> (b) $\text{Time} = 250 \times 0.25\ \mu\text{s} = \mathbf{62.5\ \mu\text{s}}$.
> (c) $N = 1\ \text{ms} / 0.25\ \mu\text{s} = 1000 / 0.25 = \mathbf{4000\ \text{ticks}}$. **No**, an 8-bit counter only counts up to 255 (256 ticks per overflow), so 4000 ticks cannot fit in one pass without a prescaler, a 16-bit timer, or a software loop.

> [!question]- Check (slide 5): An 8-bit timer runs from a $2\ \text{MHz}$ oscillator with no prescaler. You want a $20\ \mu\text{s}$ delay using Approach 2 (count until overflow). (a) How many ticks are needed? (b) What initial value (in decimal and hex) do you load into the counter register? (c) What actually happens to the overflow flag when the counter rolls from `0xFF` to `0x00`?
> (a) $T_{\text{tick}} = 1 / (2 \times 10^6\ \text{Hz}) = 0.5\ \mu\text{s}$. Number of ticks: $N = 20\ \mu\text{s} / 0.5\ \mu\text{s} = \mathbf{40\ \text{ticks}}$.
> (b) Initial value $= 256 - 40 = \mathbf{216} = \mathbf{\text{0xD8}}$ (check: `0xD8` = $13 \times 16 + 8 = 216$).
> (c) The overflow flag is **set to 1** (not cleared, correcting slide 5).

## 3. Core timer blocks: TCNTn, OCRn and Waveform Generator (slide 6)
![[cmpe453_lecture_09_lecture9_p006.jpg]]

**Notes.** Slide 6 explains the right half of Figure 9-1. Three blocks work together:

| Block | Role | Everyday analogy |
|---|---|---|
| `TCNTn` (Timer/Counter Register) | Holds the current count. Can be read or written by the program at any time. | **Stopwatch** |
| `OCRn` (Output Compare Register) | Holds a fixed target value. A **Compare Unit** constantly checks whether `TCNTn == OCRn`. When they match, a compare event fires. | **Alarm clock** |
| **Waveform Generator** | Uses the compare event, the **Output Mode** and the **Waveform Mode** to drive an output pin (or reset the timer). Supports Counter, Timer and **PWM** (next week). | Bell / output switch |

Because `TCNTn` can be read at any moment, you can time an external event by reading `TCNTn` at the start and end (stopwatch). Because `OCRn` triggers an event automatically when `TCNTn` matches it, you do not have to watch `TCNTn` continuously in software (alarm clock).

> [!question]- Check (slide 6): Compare `TCNT0` and `OCR0` using the stopwatch and alarm-clock analogies. Suppose `TCNT0` starts at `0` and `OCR0 = 50`. Which register changes on each clock tick, which stays constant, and what triggers the Waveform Generator?
> `TCNT0` is the stopwatch: it **changes on every clock tick** (`0, 1, 2, ...`).
> `OCR0` is the alarm setting: it **stays constant at `50`** until your program writes a new number to it.
> When the Compare Unit sees **`TCNT0 == OCR0`** (both equal to 50), it fires a **compare-match event** that triggers the Waveform Generator.

## 4. Timer0 registers and clock prescaler (slides 7-9)
![[cmpe453_lecture_09_lecture9_p007.jpg]]
![[cmpe453_lecture_09_lecture9_p008.jpg]]
![[cmpe453_lecture_09_lecture9_p009.jpg]]

**Notes.** Notice the red warning at the top of slide 7: **slides 7 to 24 use the ATmega32 Timer0 registers**, which have a single control register `TCCR0` (from the Mazidi textbook). The ATmega328P on your Arduino Uno uses slightly different register names (see the comparison box below).

**`TCNT0` (slide 7).** An 8-bit counter register (`D7` to `D0`), holding `0` to `255` (`0x00` to `0xFF`).

**`TCCR0` (Timer/Counter Control Register, ATmega32, slide 7).**

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Name | `FOC0` | `WGM00` | `COM01` | `COM00` | `WGM01` | `CS02` | `CS01` | `CS00` |

Two bit groups matter in this lecture:

1. **Clock selector `CS02:00` (bits 2, 1, 0):** starts/stops the timer and picks the prescaler or external pin.

| `CS02` | `CS01` | `CS00` | Clock source | Hex (Normal mode) |
|---|---|---|---|---|
| 0 | 0 | 0 | No clock source (Timer0 stopped) | `0x00` |
| 0 | 0 | 1 | `clk` (no prescaling, divide by 1) | `0x01` |
| 0 | 1 | 0 | `clk / 8` | `0x02` |
| 0 | 1 | 1 | `clk / 64` | `0x03` |
| 1 | 0 | 0 | `clk / 256` | `0x04` |
| 1 | 0 | 1 | `clk / 1024` | `0x05` |
| 1 | 1 | 0 | External clock on `T0` pin, falling edge | `0x06` |
| 1 | 1 | 1 | External clock on `T0` pin, rising edge | `0x07` |

2. **Waveform generation mode `WGM00` (bit 6) and `WGM01` (bit 3):** note that the two `WGM` bits are **not next to each other** in `TCCR0`, and the slide table lists `WGM00` in the left column and `WGM01` in the right column.

| `WGM00` (bit 6) | `WGM01` (bit 3) | Mode |
|---|---|---|
| 0 | 0 | **Normal** (this week) |
| 0 | 1 | **CTC** (Clear Timer on Compare Match, this week) |
| 1 | 0 | PWM, phase correct (next week) |
| 1 | 1 | Fast PWM (next week) |

With a prescaler factor $N \in \{1, 8, 64, 256, 1024\}$:

$$f_{\text{timer}} = \frac{f_{\text{XTAL}}}{N}, \qquad T_{\text{timer}} = \frac{1}{f_{\text{timer}}} = \frac{N}{f_{\text{XTAL}}}$$

**Slide 8 examples.**
- **Example 9-1:** Normal mode (`WGM00=0, WGM01=0`), no prescaler (`CS02:00=001`), `FOC0=0`, `COM01:00=00` gives `TCCR0 = 0b00000001 = 0x01`.
- **Example 9-2:** No prescaler ($N = 1$):
  - $10\ \text{MHz} \implies T = 1 / 10\ \text{MHz} = 0.1\ \mu\text{s}$
  - $8\ \text{MHz} \implies T = 1 / 8\ \text{MHz} = 0.125\ \mu\text{s}$
  - $1\ \text{MHz} \implies T = 1 / 1\ \text{MHz} = 1\ \mu\text{s}$

**`TIFR` (Timer/Counter Interrupt Flag Register, ATmega32, slide 9).** On the ATmega32, all three timers share one flag register:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Name | `OCF2` | `TOV2` | `ICF1` | `OCF1A` | `OCF1B` | `TOV1` | `OCF0` | `TOV0` |

- **`TOV0` (bit 0, mask `0x01`):** `0` = Timer0 has not overflowed; `1` = Timer0 overflowed (rolled from `0xFF` to `0x00`; the slide writes `$FF` to `$00` in assembly hex notation).
- **`OCF0` (bit 1, mask `0x02`):** `1` = `TCNT0` matched `OCR0` (used in CTC mode).

> [!info] ATmega32 (slides) vs ATmega328P (Arduino Uno) (beyond the slides)
> Your Arduino Uno lab board has an **ATmega328P** at 16 MHz, while the lecture slides come from the ATmega32 textbook. The concepts and formulas are identical, only the register and pin names change:
>
> | Feature | ATmega32 (slides) | ATmega328P (Arduino Uno) |
> |---|---|---|
> | Timer0 control | `TCCR0` (1 register) | `TCCR0A` (`COM0A/B`, `WGM01:00`) + `TCCR0B` (`FOC0A/B`, `WGM02`, `CS02:00`) |
> | Timer0 compare | `OCR0` (1 channel) | `OCR0A`, `OCR0B` (2 channels) |
> | Timer0 flags | `TIFR` (shared; `TOV0`=b0, `OCF0`=b1) | `TIFR0` (own; `TOV0`=b0, `OCF0A`=b1, `OCF0B`=b2) |
> | External counter pin `T0` | `PB0` | `PD4` (Uno D4) |
> | External counter pin `T1` | `PB1` | `PD5` (Uno D5) |
> | Output compare pin `OC0` | `PB3` | `OC0A` = `PD6` (Uno D6), `OC0B` = `PD5` (Uno D5) |
>
> In `TCCR0A` on ATmega328P, `WGM01` is bit 1 and `WGM00` is bit 0 (right next to each other), so CTC mode is `TCCR0A = (1 << WGM01);` (`0x02`), and `CS02:00` are still bits 2:0 in `TCCR0B`.

> [!warning] Watch out
> In ATmega32 `TCCR0`, `WGM01` is **bit 3** (`0x08`) and `WGM00` is **bit 6** (`0x40`). Students often confuse `WGM00, WGM01 = 0, 1` (CTC = bit 3 set = `0x08`) with bit 6 set (`0x40`, which is Phase-Correct PWM). Always check the bit positions in the register picture.

> [!question]- Check (slide 7): Using the ATmega32 `TCCR0` register on slide 7 (with `FOC0 = 0`, `COM01:00 = 00`): (a) Find the binary and hex value of `TCCR0` for **CTC mode** with prescaler **`clk / 64`**. (b) Decode `TCCR0 = 0x05`.
> (a) CTC mode needs `WGM00 = 0` (bit 6) and `WGM01 = 1` (bit 3). Prescaler `clk / 64` needs `CS02:00 = 011` (bits 2:0).
> Putting bits 7 down to 0 together: `0 0 0 0 1 0 1 1` = `0b00001011` = **`0x0B`**.
> (b) `0x05` = `0b00000101`. `WGM00 = 0`, `WGM01 = 0` $\implies$ **Normal mode**. `CS02:00 = 101` $\implies$ prescaler **`clk / 1024`**.

> [!question]- Check (slide 8): An AVR system has a $16\ \text{MHz}$ crystal (like the Arduino Uno) and Timer0 uses prescaler `clk / 64`. Find (a) the timer clock frequency, (b) the timer tick period, and (c) the longest delay an 8-bit timer can produce in one overflow round starting from `TCNT0 = 0`.
> (a) $f_{\text{timer}} = 16\ \text{MHz} / 64 = 16\,000\,000 / 64 = \mathbf{250\ \text{kHz}}$.
> (b) $T_{\text{timer}} = 1 / 250\,000\ \text{Hz} = \mathbf{4\ \mu\text{s}}$.
> (c) Starting from `0`, an 8-bit timer overflows after 256 ticks: $256 \times 4\ \mu\text{s} = 1024\ \mu\text{s} = \mathbf{1.024\ \text{ms}}$.

> [!question]- Check (slide 9): Look at the ATmega32 `TIFR` register on slide 9. (a) Which two bits belong to Timer0, and what are their hex masks? (b) What does `(TIFR & 0x01) == 0` check, and what line clears `TOV0` once it becomes 1?
> (a) Bit 0 is **`TOV0`** (mask `0x01`, overflow flag) and bit 1 is **`OCF0`** (mask `0x02`, output compare flag).
> (b) `(TIFR & 0x01) == 0` is true as long as bit 0 (`TOV0`) is 0, meaning Timer0 has **not overflowed yet**. Once `TOV0` becomes 1, you clear it by writing a 1 to bit 0: **`TIFR = 0x01;`** (or `TIFR = (1 << TOV0);`).

## 5. Normal mode and the three ATmega timers (slides 10-12)
![[cmpe453_lecture_09_lecture9_p010.jpg]]
![[cmpe453_lecture_09_lecture9_p011.jpg]]
![[cmpe453_lecture_09_lecture9_p012.jpg]]

**Notes.** **Normal mode (slide 10)** is selected by `WGM00 = 0, WGM01 = 0`. The sawtooth graph shows how `TCNT0` behaves: it counts steadily up by 1 on each timer clock until it reaches `0xFF` (255). On the very next clock it rolls over to `0x00`, sets `TOV0 = 1`, and immediately starts counting up again from `0x00` unless software stops or reloads it.

**The three timers (slides 11-12).** ATmega microcontrollers provide three timers:

| Timer | Width | Steps (range) | Control register (ATmega32) | Compare register(s) | Flags in `TIFR` |
|---|---|---|---|---|---|
| **Timer0** | 8-bit | 256 (`0` to `255`) | `TCCR0` | `OCR0` | `TOV0`, `OCF0` |
| **Timer1** | 16-bit | 65,536 (`0` to `65,535`) | `TCCR1A`, `TCCR1B` | `OCR1A`, `OCR1B` (two channels) | `TOV1`, `OCF1A`, `OCF1B`, `ICF1` |
| **Timer2** | 8-bit | 256 (`0` to `255`) | `TCCR2` | `OCR2` | `TOV2`, `OCF2` |

Each timer has the same building blocks:
- **`TCNTn`**: resets to `0`, counts up on every pulse; can be loaded or read in code.
- **`TOVn`**: overflow flag, set to `1` when `TCNTn` wraps from its maximum value (`0xFF` or `0xFFFF`) to `0`.
- **`TCCRn`**: control register; resets to `0` (timer stopped), selects waveform mode, prescaler, and timer vs counter mode.
- **`OCRn`**: Output Compare Register; holds a target count.
- **`OCFn`**: Output Compare Flag; set to `1` by the comparator whenever `TCNTn == OCRn`. (Timer1 has two comparators, one for `OCR1A` $\to$ `OCF1A` and one for `OCR1B` $\to$ `OCF1B`.)

> [!warning] Slide error
> Slide 12 says: *"`TCCRn` : 0 when reset, counts up for each pulse"*. The second half was copy-pasted from `TCNTn` on slide 11. `TCCRn` is the **control register**: it resets to 0 (meaning the timer is stopped) and stays at whatever settings you write to it. It does **not** count up; **`TCNTn`** is the register that counts up for each pulse.

> [!question]- Check (slide 10): Timer0 runs in Normal mode starting from `TCNT0 = 0`, with $f_{\text{XTAL}} = 8\ \text{MHz}$ and prescaler `clk / 8`. (a) What is the top value `TCNT0` reaches on the sawtooth before dropping to `0`? (b) How much time passes between two consecutive overflows? (c) If `OCR0` holds `100`, does Normal mode reset `TCNT0` at `100`?
> (a) **`0xFF`** (255).
> (b) $T_{\text{timer}} = 8 / (8 \times 10^6\ \text{Hz}) = 1\ \mu\text{s}$. One full sawtooth takes 256 ticks: $256 \times 1\ \mu\text{s} = \mathbf{256\ \mu\text{s}}$.
> (c) **No.** Normal mode always counts all the way to `0xFF` and wraps to `0`. Clearing on `OCR0` happens only in CTC mode.

> [!question]- Check (slide 11): Use slide 11 to compare the three ATmega timers. (a) Which timer has 16-bit resolution and how many steps is that? (b) How many `OCR` registers does Timer1 have compared with Timer0 and Timer2 on the ATmega32? (c) At $8\ \text{MHz}$ with no prescaler ($T = 0.125\ \mu\text{s}$), how long is one full overflow of Timer0 versus Timer1?
> (a) **Timer1** is 16-bit, with $2^{16} = \mathbf{65,536\ \text{steps}}$ (`0` to `65,535`).
> (b) Timer1 has **two** (`OCR1A` and `OCR1B`), while Timer0 (`OCR0`) and Timer2 (`OCR2`) each have **one** on the ATmega32.
> (c) Timer0: $256 \times 0.125\ \mu\text{s} = \mathbf{32\ \mu\text{s}}$. Timer1: $65,536 \times 0.125\ \mu\text{s} = 8192\ \mu\text{s} = \mathbf{8.192\ \text{ms}}$ (256 times longer).

> [!question]- Check (slide 12): (a) What is wrong with the first bullet on slide 12 (`TCCRn : 0 when reset, counts up for each pulse`)? (b) According to the diagrams on slide 12, what condition sets `OCF0` to `1`, and in which register is `OCF0` found?
> (a) `TCCRn` does **not** count up. It is the control register (which configures mode, prescaler, and timer vs counter). **`TCNTn`** is the register that counts up for each pulse.
> (b) `OCF0` is set to `1` by the comparator when **`TCNT0 == OCR0`**. On the ATmega32, `OCF0` is bit 1 of **`TIFR`**.

## 6. Programming Timer0 in Normal mode (slides 13-15)
![[cmpe453_lecture_09_lecture9_p013.jpg]]
![[cmpe453_lecture_09_lecture9_p014.jpg]]
![[cmpe453_lecture_09_lecture9_p015.jpg]]

**Notes.** Slide 13 gives the 6-step recipe for generating a polled delay with Timer0 in Normal mode:
1. Load `TCNT0` with the initial count value ($256 - N$).
2. Load `TCCR0` with the mode (`00` for Normal) and the clock/prescaler bits (`CS02:00`). As soon as a non-zero clock source is written, Timer0 starts counting up.
3. Poll `TOV0` in `TIFR` until it becomes `1` (meaning `TCNT0` rolled over from `0xFF` to `0x00`).
4. Stop the timer by clearing the clock bits: `TCCR0 = 0;`.
5. Clear `TOV0` for the next round by writing a **1** to bit 0: `TIFR = 0x01;`.
6. Go back to Step 1 to reload `TCNT0` for the next delay.

**Example 1 (slide 14).** Toggle all bits of `PORTB` (`0x55` / `0xAA`) with a delay from Timer0 in Normal mode, no prescaler:

```c
void T0Delay(void)
{
  TCNT0 = 0x20;                   // Step 1: load TCNT0 (32)
  TCCR0 = 0x01;                   // Step 2: Normal mode, no prescaler (clk/1)
  while ((TIFR & 0x1) == 0);      // Step 3: wait for TOV0 to become 1
  TCCR0 = 0;                      // Step 4: stop Timer0
  TIFR  = 0x1;                    // Step 5: clear TOV0 by writing 1
}
```

How long is `T0Delay()`? `0x20` is 32, so the timer counts $256 - 32 = 224$ ticks (`0x100 - 0x20 = 0xE0`). At 8 MHz ($0.125\ \mu\text{s}$ per tick), that is $224 \times 0.125\ \mu\text{s} = 28\ \mu\text{s}$ (at 16 MHz on the Uno, $14\ \mu\text{s}$), plus a tiny amount of loop overhead.

**Example 2 (slide 15).** Toggle only bit 4 of `PORTB` (`PORTB = PORTB ^ 0x10;`, since `1 << 4 = 0x10`) every $70\ \mu\text{s}$ using Timer0, Normal mode, prescaler `1:8`, $\text{XTAL} = 8\ \text{MHz}$.

Step-by-step calculation:
1. Machine cycle period: $T_{\text{machine}} = 1 / 8\ \text{MHz} = 0.125\ \mu\text{s}$.
2. Prescaled timer clock period (`1:8`): $T_{\text{clock}} = 8 \times 0.125\ \mu\text{s} = 1\ \mu\text{s}$.
3. Ticks needed: $N = 70\ \mu\text{s} / 1\ \mu\text{s} = 70$ ticks (`0x46`).
4. Initial `TCNT0`: $1 + \text{0xFF} - 70 = 256 - 70 = 186 = \text{0xBA}$.
   Counting `186, 187, ..., 255` covers $255 - 186 + 1 = 70$ states; on the 70th tick `TCNT0` wraps from `255` to `0` and sets `TOV0 = 1`.
5. `TCCR0 = 0x02;` (Normal mode, `CS02:00 = 010` for `clk / 8`).

> [!example] Full wave period of Example 2 (beyond the slides)
> `PORTB.4` toggles every $70\ \mu\text{s}$, so it stays high for $70\ \mu\text{s}$ and low for $70\ \mu\text{s}$. One full square-wave period is $T = 2 \times 70\ \mu\text{s} = 140\ \mu\text{s}$, which is a frequency of $f = 1 / 140\ \mu\text{s} \approx 7.14\ \text{kHz}$.

> [!warning] Slide typo
> - Slide 13, step 2 says *"indicating which mode (8-bit or 16-bit) is to be used"*. That is a leftover from an 8051 textbook: on the AVR, Timer0 is **always 8-bit**. `TCCR0` chooses the waveform mode (Normal, CTC, Phase-Correct PWM, Fast PWM) and the clock/prescaler, not the bit width.
> - Slide 13, step 4 ends with *"using the following instructions:"* but omits the line itself. The instruction is `TCCR0 = 0;` (shown in Example 1 on slide 14).

> [!warning] Watch out
> **Writing 1 clears a flag bit on AVR** (write-1-to-clear, same as `EIFR` and `PCIFR` in [[CMPE453 L08 - Interrupt handling]]). Writing `TIFR = 0x0;` does **not** clear `TOV0`. Also use `=` (`TIFR = 0x01;`), not `|=` (`TIFR |= 0x01;`), because `|=` reads all other set flags in `TIFR` and writes `1` back to them, clearing flags that belong to other timers.

> [!question]- Check (slide 13): Look at the 6 steps on slide 13. (a) Why must you load `TCNT0` (Step 1) **before** writing the prescaler into `TCCR0` (Step 2)? (b) What happens on the second call to the delay function if you forget Step 5 (clearing `TOV0`)?
> (a) Writing a non-zero clock source to `TCCR0` starts the timer immediately. If `TCNT0` was not loaded first, the timer begins counting from whatever old value was left in `TCNT0`, giving the wrong delay (or an early overflow).
> (b) `TOV0` remains `1` from the first overflow. On the next call, the wait loop `while ((TIFR & 0x01) == 0);` sees `TOV0 == 1` right away and **exits immediately with zero delay**.

> [!question]- Check (slide 14): In `T0Delay()` on slide 14 (`TCNT0 = 0x20; TCCR0 = 0x01;`): (a) How many timer ticks pass before `TOV0` is set? (b) What is the delay in microseconds if $\text{XTAL} = 8\ \text{MHz}$? (c) Why does the last line write `TIFR = 0x1;` instead of `TIFR = 0x0;`?
> (a) `0x20` = 32. Ticks until overflow: $256 - 32 = \mathbf{224\ \text{ticks}}$ (`0xE0`).
> (b) At $8\ \text{MHz}$ with no prescaler, $T_{\text{tick}} = 1 / 8\ \text{MHz} = 0.125\ \mu\text{s}$. Delay $= 224 \times 0.125\ \mu\text{s} = \mathbf{28\ \mu\text{s}}$.
> (c) AVR interrupt flag bits are **cleared by writing 1** to the flag position. Writing `0` leaves `TOV0` unchanged at `1`.

> [!question]- Check (slide 15): Modify Example 2 to produce a **$1\ \text{ms}$** ($1000\ \mu\text{s}$) delay with $\text{XTAL} = 8\ \text{MHz}$, Timer0 in Normal mode, and prescaler **`1:64`**. Find (a) the timer clock period, (b) the number of ticks needed, (c) the initial value for `TCNT0` in decimal and hex, and (d) the hex value of `TCCR0`.
> (a) $T_{\text{clock}} = 64 / (8 \times 10^6\ \text{Hz}) = \mathbf{8\ \mu\text{s}}$.
> (b) $N = 1000\ \mu\text{s} / 8\ \mu\text{s} = \mathbf{125\ \text{ticks}}$.
> (c) $\text{TCNT0} = 256 - 125 = \mathbf{131} = \mathbf{\text{0x83}}$ (check: $8 \times 16 + 3 = 131$).
> (d) Normal mode (`WGM00=0, WGM01=0`) + `clk / 64` (`CS02:00 = 011`): `TCCR0 = 0b00000011` = **`0x03`**.

## 7. CTC mode: Clear Timer on Compare Match (slides 16-18)
![[cmpe453_lecture_09_lecture9_p016.jpg]]
![[cmpe453_lecture_09_lecture9_p017.jpg]]
![[cmpe453_lecture_09_lecture9_p018.jpg]]

**Notes.** **CTC (Clear Timer on Compare Match)** is selected on the ATmega32 by `WGM00 = 0, WGM01 = 1` (bit 3 of `TCCR0` set).

Instead of counting all the way to `0xFF`, the timer starts at `TCNT0 = 0` and counts up to the value stored in **`OCR0`** (slides 16-17):
- `TCNT0` counts `0, 1, 2, ..., OCR0`.
- On the **next** timer clock after `TCNT0 == OCR0`, hardware automatically **clears `TCNT0` back to `0`** and **sets the Output Compare Flag `OCF0 = 1`** (bit 1 of `TIFR`, mask `0x02`).
- Notice the **off-by-one rule**: because `0` is included and clearing takes one clock after matching `OCR0`, one full cycle takes **`OCR0 + 1` timer clocks**:

$$N = \text{OCR0} + 1 \quad \Longleftrightarrow \quad \text{OCR0} = N - 1$$

$$\text{Delay} = (\text{OCR0} + 1) \times T_{\text{timer}} = (\text{OCR0} + 1) \times \frac{\text{prescaler}}{f_{\text{XTAL}}}$$

Compare Normal mode and CTC mode:
- In **Normal mode** you must compute `256 - N`, reload `TCNT0` on every round, and watch `TOV0` (bit 0). Any software delay between overflow and reloading causes timing drift.
- In **CTC mode** hardware resets `TCNT0` to `0` automatically on every compare match, you load `OCR0 = N - 1` once, and you watch `OCF0` (bit 1).

**Example 3 (slide 18).** $\text{XTAL} = 8\ \text{MHz}$ (no prescaler, $T = 0.125\ \mu\text{s}$), CTC mode, `OCR0 = 9`:
- `TCNT0` visits `0, 1, 2, 3, 4, 5, 6, 7, 8, 9` and resets on the next tick: $9 + 1 = 10$ clocks.
- Delay $= 10 \times 0.125\ \mu\text{s} = 1.25\ \mu\text{s}$.
- The timing diagram on slide 18 also shows pin **`PB3`** (the **`OC0`** pin on ATmega32) toggling automatically on every compare match (when `COM01:00 = 01` is set). Because it toggles every $1.25\ \mu\text{s}$, the full square-wave period is $2 \times 1.25\ \mu\text{s} = 2.5\ \mu\text{s}$ ($f = 400\ \text{kHz}$).

The three `OC` prefixes from slide 18:

| Prefix | Meaning | Function |
|---|---|---|
| `OC` | Output Compare | Physical output pin (`PB3` on ATmega32; `PD6` = `OC0A` on ATmega328P), can toggle on match |
| `OCF` | Output Compare Flag | Flag bit in `TIFR` (`OCF0`, bit 1) that signals a compare-match event |
| `OCR` | Output Compare Register | Register (`OCR0`) that holds the top comparison value |

> [!warning] Slide typo
> - Slide 17, step 2.1 says *"As the timer (`TCCR0`) counts up: 00, 01, 02, ..."*. It means **`TCNT0`**, not `TCCR0`. `TCCR0` is the control register and never counts.
> - Slide 17 lists steps "3. Stop timer0" and "4. `OCF0` is set" without explicitly stating that you first **wait for `OCF0 == 1`**, then stop Timer0, and finally **clear `OCF0`** by writing `TIFR = 0x02;` (shown in Example 4 on slide 19).

> [!question]- Check (slide 16): Why does CTC mode avoid the manual reload of `TCNT0` that Normal mode requires? Which register holds the target count in CTC mode, and which flag bit in `TIFR` signals the match?
> In Normal mode `TCNT0` always wraps to `0` after `0xFF`, so software must reload `256 - N` into `TCNT0` for every round. In CTC mode, the comparator clears `TCNT0` to `0` automatically as soon as `TCNT0` reaches **`OCR0`**, so `OCR0` only needs to be loaded once. The flag that becomes `1` is **`OCF0`** (bit 1 of `TIFR`, mask `0x02`), not `TOV0`.

> [!question]- Check (slide 17): (a) Fix the register name typo in step 2.1 on slide 17 (`As the timer (TCCR0) counts up`). (b) If `OCR0 = 49` and `TCNT0` starts at `0`, how many timer clock ticks pass before `TCNT0` resets to `0` and `OCF0` becomes `1`? Explain why it is not 49.
> (a) **`TCNT0`** counts up (`TCCR0` is only the control register).
> (b) **$49 + 1 = \mathbf{50\ \text{ticks}}$**. After 49 clocks `TCNT0` has reached `49` (`0` through `49` is 50 distinct states), and it takes **one more clock** to clear `TCNT0` back to `0` and set `OCF0 = 1`.

> [!question]- Check (slide 18): Repeat Example 3 ($\text{XTAL} = 8\ \text{MHz}$, no prescaler, CTC mode) with `OCR0 = 39`. (a) What is the time until `OCF0` is set? (b) If pin `PB3` (`OC0`) toggles on each compare match as in the diagram, what are the period and frequency of the square wave on `PB3`?
> (a) Number of clocks $= \text{OCR0} + 1 = 39 + 1 = 40$. With $T_{\text{tick}} = 1 / 8\ \text{MHz} = 0.125\ \mu\text{s}$, the compare-match delay is $40 \times 0.125\ \mu\text{s} = \mathbf{5\ \mu\text{s}}$.
> (b) Each toggle is half a period, so the full period is $T = 2 \times 5\ \mu\text{s} = \mathbf{10\ \mu\text{s}}$, and the frequency is $f = 1 / (10 \times 10^{-6}\ \text{s}) = \mathbf{100\ \text{kHz}}$.

## 8. Example 4: 25.6 ms delay in CTC mode (slides 19-20)
![[cmpe453_lecture_09_lecture9_p019.jpg]]
![[cmpe453_lecture_09_lecture9_p020.jpg]]

**Notes.** Task (slides 19-20): $\text{XTAL} = 8\ \text{MHz}$, Timer0 in CTC mode, prescaler `1024`, generate a delay of **$25.6\ \text{ms}$** and toggle bit 4 of `PORTB`.

Step-by-step math:
1. Machine cycle: $T_{\text{machine}} = 1 / 8\ \text{MHz} = 0.125\ \mu\text{s}$.
2. Timer clock period (prescaler `1024`): $T_{\text{clock}} = 1024 \times 0.125\ \mu\text{s} = 128\ \mu\text{s}$.
3. Ticks needed: $N = 25.6\ \text{ms} / 128\ \mu\text{s} = 25\,600 / 128 = 200$ ticks.
4. `OCR0` value: $\text{OCR0} = 200 - 1 = 199$.
5. `TCCR0` value (slide 20): CTC mode (`WGM00 = 0`, `WGM01 = 1` at bit 3) + prescaler `1024` (`CS02:00 = 101` at bits 2:0):
   `0b00001101` = **`0x0D`**.

Corrected version of the C code from slide 19 (for ATmega32):

```c
#include <avr/io.h>

void T0Delay(void);

int main(void)
{
  DDRB = 0xFF;
  while (1)
  {
    T0Delay();
    PORTB = PORTB ^ 0x10;
  }
}

void T0Delay(void)
{
  OCR0  = 199;
  TCNT0 = 0;
  TCCR0 = 0x0D;                 // CTC mode (WGM01=1), prescaler 1024 (CS02:00=101)
  while ((TIFR & 0x02) == 0);   // wait for OCF0 (bit 1)
  TCCR0 = 0;                    // stop Timer0
  TIFR  = 0x02;                 // clear OCF0 by writing 1
}
```

> [!warning] Slide error
> The C listing on slide 19 has five errors (one of them a silent runtime hang):
> 1. **`while((TIFR & 0x2)==0)` has no semicolon `;` at the end.** Without `;`, the next statement `TCCR0 = 0;` becomes the body of the `while` loop! On the very first check `OCF0` is `0`, so `TCCR0 = 0;` stops the timer immediately and the loop waits forever.
> 2. **`TCNT = 0;`** should be **`TCNT0 = 0;`** (there is no register named `TCNT`).
> 3. **`Void T0Delay()`** has a capital `V` (C is case-sensitive: must be `void`), and the file omits `#include <avr/io.h>` and the prototype `void T0Delay(void);`.
> 4. **`DDRB = 0xFF`** and **`TCCR0 = 0x0D`** are both missing semicolons `;`.

> [!question]- Check (slide 19): In `T0Delay()` on slide 19, explain (a) what happens at runtime if you fix the compiler errors (`Void`, `TCNT`, missing semicolons on `DDRB` and `TCCR0`) but still leave off the semicolon after `while((TIFR & 0x2)==0)`, and (b) why the code uses mask `0x02` instead of `0x01`.
> (a) Without a semicolon after `while ((TIFR & 0x2) == 0)`, the next line **`TCCR0 = 0;`** becomes the body of the loop. Because `OCF0` is 0 right after the timer starts, the loop immediately executes `TCCR0 = 0;`, which disconnects the clock and stops Timer0. `OCF0` can never become 1, so the program **hangs forever**.
> (b) In CTC mode you wait for the output compare flag **`OCF0`**, which is **bit 1** (`0x02`) of `TIFR`. Mask `0x01` is bit 0 (`TOV0`, the overflow flag), which never sets here because `TCNT0` resets at `199` and never reaches `255`.

> [!question]- Check (slide 20): Redesign Example 4 for a **$4\ \text{ms}$** delay with $\text{XTAL} = 8\ \text{MHz}$, Timer0 in **CTC mode**, and prescaler **`1:256`**. Using the `TCCR0` bit map on slide 20, find (a) the timer clock period, (b) `OCR0`, and (c) the binary and hex value of `TCCR0`.
> (a) $T_{\text{clock}} = 256 / (8 \times 10^6\ \text{Hz}) = \mathbf{32\ \mu\text{s}}$.
> (b) Ticks needed: $N = 4\ \text{ms} / 32\ \mu\text{s} = 4000 / 32 = 125$. Since CTC takes $\text{OCR0} + 1$ ticks, $\text{OCR0} = 125 - 1 = \mathbf{124}$.
> (c) CTC (`WGM00 = 0`, `WGM01 = 1` at bit 3) + prescaler `256` (`CS02:00 = 100` at bits 2:0): `TCCR0` = `0b00001100` = **`0x0C`**.

## 9. Programming Timer0 as a counter and Example 5 (slides 21-24)
![[cmpe453_lecture_09_lecture9_p021.jpg]]
![[cmpe453_lecture_09_lecture9_p022.jpg]]
![[cmpe453_lecture_09_lecture9_p023.jpg]]
![[cmpe453_lecture_09_lecture9_p024.jpg]]

**Notes.** **Counter mode (slide 21).** When `CS02:00` is set to `110` or `111`, Timer0 stops using the internal oscillator and instead increments `TCNT0` on external voltage transitions at pin **`T0`**:
- `CS02:00 = 110`: clock on **falling edge** (1 to 0) on `T0`.
- `CS02:00 = 111`: clock on **rising edge** (0 to 1) on `T0`.

On the ATmega32 (slide 21), `T0` is **`PB0`** (Timer0) and `T1` is **`PB1`** (Timer1). (On the ATmega328P / Arduino Uno, `T0` is `PD4` = D4 and `T1` is `PD5` = D5.)

**Example 5 (slides 22-24).** Feed a 1 Hz clock pulse into `T0` (`PB0`), use the `TOV0` flag to extend 8-bit Timer0 into a **16-bit counter**, and display the 16-bit count on `PORTC` (low byte) and `PORTD` (high byte), connected to 16 LEDs.

**Configuration (slide 23).** Normal mode (`WGM00 = 0, WGM01 = 0`) + external clock on `T0` falling edge (`CS02:00 = 110`):
`TCCR0 = 0b00000110 = 0x06`.

**Program (slide 24):**

```c
#include <avr/io.h>

int main(void)
{
  PORTB = 0x01;       // activate pull-up of PB0 (DDRB is 0 after reset -> input)
  DDRC  = 0xFF;       // PORTC as output (low byte of 16-bit count)
  DDRD  = 0xFF;       // PORTD as output (high byte of 16-bit count)

  TCCR0 = 0x06;       // external clock source on T0, falling edge, Normal mode
  TCNT0 = 0x00;

  while (1)
  {
    do
    {
      PORTC = TCNT0;
    } while ((TIFR & (0x1 << TOV0)) == 0);   // wait for TOV0 to roll over

    TIFR = 0x1 << TOV0;                      // clear TOV0
    PORTD++;                                 // increment upper byte
  }
}
```

How the 16-bit extension works:
- `TCNT0` counts pulses `0` through `255` and is copied continuously to `PORTC`.
- On the 256th falling edge, `TCNT0` wraps from `0xFF` to `0x00` and sets `TOV0 = 1`.
- The `do-while` loop exits, software clears `TOV0` by writing `1 << TOV0`, and increments `PORTD` (initially `0x00` after reset).
- Together, `PORTD` (upper 8 bits) and `PORTC` (lower 8 bits) hold the 16-bit count:

$$\text{count} = 256 \times \text{PORTD} + \text{PORTC} \qquad (0 \text{ to } 65,535)$$

With a 1 Hz input clock, `PORTD` increments once every $256\ \text{s}$ (4 min 16 s), and the full 16-bit counter rolls over after $65,536\ \text{s} \approx 18.2\ \text{hours}$.

> [!warning] Slide typo
> - Slide 24 comments `TCCR0 = 0x06;` as `//output clock source`. That is wrong: `0x06` selects an **external input clock source** on pin `T0` (falling edge).
> - Slide 23 still shows the red rectangle around CTC (`0 1`) left over from slide 7, even though the binary value `00000110` (`0x06`) has `WGM01 = 0` and uses **Normal mode**.

> [!info] External clock speed limit and Uno note (beyond the slides)
> - Because the AVR synchronises the `T0` input pin to the internal system clock, the external pulse frequency must stay below $f_{\text{clk}} / 2$ (practically below $f_{\text{clk}} / 2.5$). At 16 MHz, that is up to about 6.4 MHz.
> - On the ATmega328P (Arduino Uno), `PORTC` has only 7 pins (`PC0` to `PC6`, with `PC6` being RESET), so Example 5's 8-bit display on `PORTC` only applies directly to the ATmega32.

> [!question]- Check (slide 21): You connect a sensor pulse output to pin `T0` and configure Timer0 as a counter. (a) What causes `TCNT0` to increment in counter mode instead of the crystal oscillator? (b) Which two `CS02:00` bit combinations select external clocking on `T0`, and what is the difference between them?
> (a) Voltage transitions (edges) arriving from outside the chip on the **`T0`** pin (`PB0` on ATmega32, `PD4` on ATmega328P).
> (b) `CS02:00 = 110` clocks on the **falling edge** (high to low) of `T0`; `CS02:00 = 111` clocks on the **rising edge** (low to high) of `T0`.

> [!question]- Check (slides 22-23): In Example 5, suppose you want to count **rising edges** on `T0` instead of falling edges, still in Normal mode. (a) What binary and hex value do you write to `TCCR0`? (b) With a 1 Hz clock on `T0`, after how many seconds does `PORTD` first change from `0x00` to `0x01`, and what is the largest count the 16-bit pair (`PORTD:PORTC`) can display?
> (a) Normal mode (`WGM00=0, WGM01=0`) + external clock rising edge (`CS02:00 = 111`): `TCCR0` = `0b00000111` = **`0x07`**.
> (b) `TOV0` is set on the **256th** pulse, so `PORTD` changes to `0x01` after **256 seconds** (4 min 16 s). The largest 16-bit count is $2^{16} - 1 = \mathbf{65,535}$ (`0xFFFF`).

> [!question]- Check (slide 24): Trace the program on slide 24 starting from `TCNT0 = 0x00`, `PORTD = 0x00`, with a 1 Hz signal on `PB0`. (a) After **600** falling edges, what hex values are on `PORTD` and `PORTC`? (b) What happens to `PORTD` if you delete the line `TIFR = 0x1 << TOV0;`?
> (a) Divide 600 by 256: $600 = 2 \times 256 + 88$.
> Upper byte: `PORTD` = 2 = **`0x02`**. Lower byte: `PORTC` = 88 = **`0x58`** (check: $5 \times 16 + 8 = 88$; combined `0x0258` = 600).
> (b) After the first overflow (at pulse 256), `TOV0` stays `1` forever. Every turn of `while (1)` runs the `do` loop once and exits at once, so `PORTD++` **races upward at full CPU speed** instead of waiting for the next 256 pulses.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Timer vs Counter | Timer counts system clock ticks (through prescaler); Counter counts external edges on `T0` / `T1` |
| `TCNTn` | Timer/Counter count register (8-bit for Timer0/2: 0 to 255; 16-bit for Timer1: 0 to 65,535) |
| `OCRn` | Output Compare Register: target value compared continuously against `TCNTn` |
| `TCCR0` (ATmega32) | `FOC0 WGM00 COM01 COM00 WGM01 CS02 CS01 CS00`. On ATmega328P split into `TCCR0A` and `TCCR0B` |
| `CS02:00` | `000` stop, `001` /1, `010` /8, `011` /64, `100` /256, `101` /1024, `110` `T0` falling, `111` `T0` rising |
| `WGM00, WGM01` | `0,0` Normal; `0,1` CTC; `1,0` Phase-Correct PWM; `1,1` Fast PWM |
| Timer clock | $f_{\text{timer}} = f_{\text{XTAL}} / N$, $T_{\text{timer}} = N / f_{\text{XTAL}}$ |
| Normal mode | Counts up to `0xFF`, wraps to `0x00`, sets `TOV0 = 1`. Initial value for $N$ ticks: $\text{TCNT0} = 256 - N$ |
| CTC mode | Counts `0` to `OCR0`, resets to `0` on the next clock, sets `OCF0 = 1`. Ticks $= \text{OCR0} + 1$, so $\text{OCR0} = N - 1$ |
| `TIFR` (ATmega32) | Shared flag register: `TOV0` = bit 0 (`0x01`), `OCF0` = bit 1 (`0x02`). On ATmega328P: `TIFR0` (`TOV0`, `OCF0A`, `OCF0B`) |
| Clear a flag | Write **1** to the flag bit using `=` (e.g. `TIFR = 0x01;` or `TIFR = 0x02;`), never `0` and avoid `\|=` |
| Square-wave toggle | Toggling a pin every compare match gives full period $T = 2 \times (\text{OCR0} + 1) \times T_{\text{timer}}$ |
| 16-bit extension | Count `TOV0` overflows in a second byte: $\text{total} = 256 \times \text{high byte} + \text{TCNT0}$ |

## Check yourself
> [!question]- 1. Your Arduino Uno runs at $f_{\text{XTAL}} = 16\ \text{MHz}$. You want a **$1\ \text{ms}$** delay from Timer0 using prescaler **`1:64`**. Compute (a) the timer tick period, (b) the number of ticks, (c) the initial `TCNT0` value for **Normal mode**, and (d) the `OCR0` value for **CTC mode**.
> (a) $T_{\text{timer}} = 64 / (16 \times 10^6\ \text{Hz}) = \mathbf{4\ \mu\text{s}}$.
> (b) $N = 1000\ \mu\text{s} / 4\ \mu\text{s} = \mathbf{250\ \text{ticks}}$.
> (c) Normal mode: $\text{TCNT0} = 256 - 250 = \mathbf{6}$ (`0x06`).
> (d) CTC mode: `TCNT0 = 0`, $\text{OCR0} = 250 - 1 = \mathbf{249}$ (`0xF9`).

> [!question]- 2. With $\text{XTAL} = 8\ \text{MHz}$, can 8-bit Timer0 generate a **$50\ \text{ms}$** delay in a single round? Compute the longest possible single-round delay of Timer0 at $8\ \text{MHz}$, and give two ways to achieve $50\ \text{ms}$.
> The largest prescaler is `1024`, giving $T_{\text{timer}} = 1024 / (8 \times 10^6\ \text{Hz}) = 128\ \mu\text{s}$.
> The maximum 8-bit count is 256 ticks, so the longest single-round delay is $256 \times 128\ \mu\text{s} = 32\,768\ \mu\text{s} = \mathbf{32.768\ \text{ms}}$.
> Since $32.768\ \text{ms} < 50\ \text{ms}$, **no**, one round cannot reach 50 ms.
> Two fixes: (1) call a shorter Timer0 delay inside a loop (for example, `25 ms` twice or `10 ms` five times), or (2) use the 16-bit **Timer1**.

> [!question]- 3. Decode these two ATmega32 `TCCR0` values: (a) `0x0A`, (b) `0x04`. Give the mode and the clock source for each.
> (a) `0x0A` = `0b00001010`: `WGM00 = 0` (bit 6), `WGM01 = 1` (bit 3) $\implies$ **CTC mode**; `CS02:00 = 010` $\implies$ **`clk / 8`**.
> (b) `0x04` = `0b00000100`: `WGM00 = 0`, `WGM01 = 0` $\implies$ **Normal mode**; `CS02:00 = 100` $\implies$ **`clk / 256`**.

> [!question]- 4. With $\text{XTAL} = 8\ \text{MHz}$ and prescaler **`1:64`**, Timer0 runs in CTC mode and toggles an output pin on every compare match. You want a **$250\ \text{Hz}$** square wave on that pin. Find (a) the full wave period and the toggle interval (half period), (b) the number of timer clocks per toggle, and (c) `OCR0`.
> (a) Full period $T = 1 / 250\ \text{Hz} = 4\ \text{ms}$. Each toggle is half a period: $T_{\text{half}} = \mathbf{2\ \text{ms}} = 2000\ \mu\text{s}$.
> (b) $T_{\text{timer}} = 64 / (8 \times 10^6\ \text{Hz}) = 8\ \mu\text{s}$. Ticks per toggle $= 2000\ \mu\text{s} / 8\ \mu\text{s} = \mathbf{250\ \text{clocks}}$.
> (c) $\text{OCR0} = 250 - 1 = \mathbf{249}$.

> [!question]- 5. To clear `TOV0` on the ATmega32, a student writes `TIFR |= (1 << TOV0);` instead of `TIFR = (1 << TOV0);`. Why can `|=` cause a bug if Timer1 is also running?
> Every flag bit in `TIFR` is cleared by writing a `1` to it. If `TOV1` (bit 2) happens to be `1` when the line runs, `TIFR |= (1 << TOV0)` reads `TIFR` (getting a `1` in bit 2), ORs in bit 0, and writes `1` back to **both** bit 0 and bit 2, accidentally clearing `TOV1`. Writing `TIFR = (1 << TOV0);` writes `1` only to `TOV0` and `0` to all other bits (writing `0` leaves them unchanged).

> [!question]- 6. (beyond the slides) You port Example 4 (`OCR0 = 199`, CTC mode, prescaler `1024`) from the ATmega32 to the ATmega328P (Arduino Uno, $16\ \text{MHz}$). (a) Write the four replacement register lines for `OCR0`, `TCCR0`, and `TIFR`. (b) With the same `199` and prescaler `1024`, what delay does the Uno produce instead of $25.6\ \text{ms}$?
> (a) `OCR0A = 199;`, `TCCR0A = (1 << WGM01);` (`0x02`), `TCCR0B = (1 << CS02) | (1 << CS00);` (`0x05`), poll `while ((TIFR0 & (1 << OCF0A)) == 0);`, stop with `TCCR0B = 0;`, clear with `TIFR0 = (1 << OCF0A);`.
> (b) At $16\ \text{MHz}$ the clock is twice as fast: $T_{\text{timer}} = 1024 / 16\ \text{MHz} = 64\ \mu\text{s}$, so $200 \times 64\ \mu\text{s} = 12\,800\ \mu\text{s} = \mathbf{12.8\ \text{ms}}$ (half of $25.6\ \text{ms}$).

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L08 - Interrupt handling]]
- Bitwise operations (`|=`, `&=`, `^`, `1 << n`): [[CMPE453 L03.2 - Bitwise operations]]
- Internal pull-ups (`PORTB = 0x01` on input pin): [[CMPE453 L04 - Digital input and pull-ups]]
- Original slides (PDF): [Lecture9.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_09/Lecture9.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_09/Lecture9.pdf`
- Quiz: [[CMPE453 L09 - Timers and counters - quiz]]

Slides not embedded: 1 (title).
