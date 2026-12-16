---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L10 - Pulse width modulation
type: quiz
questions: 19
---

# CMPE453 L10 - Pulse width modulation - quiz

Lesson note: [[CMPE453 L10 - Pulse width modulation]]. One question per check question of the lesson. Pick an option, then open the answer.

## 1. Motivation and theory of PWM (slides 2-4)

### Q1 (slides 2-3)

A 5 V AVR pin outputs a PWM signal that stays HIGH for $3\ \text{ms}$ and LOW for $7\ \text{ms}$ each cycle. What are (a) the PWM frequency and (b) the average output voltage $V_{\text{out}}$?

- A) (a) $100\ \text{Hz}$. (b) $1.5\ \text{V}$.
- B) (a) $100\ \text{Hz}$. (b) $2.14\ \text{V}$.
- C) (a) $333.3\ \text{Hz}$. (b) $1.5\ \text{V}$.
- D) (a) $100\ \text{Hz}$. (b) $150\ \text{V}$.

> [!success]- Answer
> **A.** Total period $T_{\text{total}} = 3\ \text{ms} + 7\ \text{ms} = 10\ \text{ms}$, so $f = 1 / 10\ \text{ms} = 100\ \text{Hz}$. Fractional duty cycle $D = 3 / 10 = 0.30$ (30%), giving $V_{\text{out}} = 0.30 \times 5\ \text{V} = 1.5\ \text{V}$.
> - B: Uses $T_{\text{on}} / T_{\text{off}} = 3 / 7 \approx 0.429$ ($0.429 \times 5 \approx 2.14\ \text{V}$) instead of $T_{\text{on}} / (T_{\text{on}} + T_{\text{off}})$.
> - C: Computes $f = 1 / T_{\text{on}} = 1 / 3\ \text{ms} = 333.3\ \text{Hz}$ instead of $1 / T_{\text{total}}$.
> - D: Multiplies the percentage `30` directly by `5 V` (`30 * 5 = 150 V`) instead of using the fractional duty cycle `0.30`.

### Q2 (slide 4)

![[cmpe453_lecture_10_lecture10_p004.jpg]]

A 5 V PWM signal has a fixed period $T_{\text{total}} = 200\ \mu\text{s}$. Comparing 25% and 75% duty cycle, which pair of values for $(T_{\text{on}}, V_{\text{out}})$ is correct?

- A) 25%: $(50\ \mu\text{s}, 1.25\ \text{V})$; 75%: $(150\ \mu\text{s}, 3.75\ \text{V})$.
- B) 25%: $(50\ \mu\text{s}, 1.25\ \text{V})$; 75%: $(150\ \mu\text{s}, 2.50\ \text{V})$.
- C) 25%: $(150\ \mu\text{s}, 1.25\ \text{V})$; 75%: $(50\ \mu\text{s}, 3.75\ \text{V})$.
- D) 25%: $(40\ \mu\text{s}, 1.00\ \text{V})$; 75%: $(120\ \mu\text{s}, 3.00\ \text{V})$.

> [!success]- Answer
> **A.** At 25%: $T_{\text{on}} = 0.25 \times 200\ \mu\text{s} = 50\ \mu\text{s}$ and $V_{\text{out}} = 0.25 \times 5\ \text{V} = 1.25\ \text{V}$. At 75%: $T_{\text{on}} = 0.75 \times 200\ \mu\text{s} = 150\ \mu\text{s}$ and $V_{\text{out}} = 0.75 \times 5\ \text{V} = 3.75\ \text{V}$.
> - B: $2.50\ \text{V}$ is the voltage for 50% duty cycle, not 75%.
> - C: Swaps $T_{\text{on}}$ and $T_{\text{off}}$ for both duty cycles.
> - D: Computes 20% and 60% instead of 25% and 75%.

## 2. PWM frequency and output smoothness (slides 5-6)

### Q3 (slide 5)

![[cmpe453_lecture_10_lecture10_p005.jpg]]

A 5 V PWM signal runs at $f_{\text{PWM}} = 25\ \text{kHz}$ with $T_{\text{on}} = 12\ \mu\text{s}$. (a) What are its duty cycle and mean output voltage? (b) If you double $f_{\text{PWM}}$ to $50\ \text{kHz}$ while keeping the same duty cycle, what happens to the filtered output?

- A) (a) 30%, $1.5\ \text{V}$. (b) Mean voltage doubles to $3.0\ \text{V}$ and smoothness stays the same.
- B) (a) 30%, $1.5\ \text{V}$. (b) Mean voltage stays $1.5\ \text{V}$ and output smoothness increases.
- C) (a) 48%, $2.4\ \text{V}$. (b) Mean voltage stays $2.4\ \text{V}$ and output smoothness increases.
- D) (a) 30%, $1.5\ \text{V}$. (b) Mean voltage stays $1.5\ \text{V}$ and output smoothness decreases.

> [!success]- Answer
> **B.** Period $T = 1 / 25\,000\ \text{Hz} = 40\ \mu\text{s}$. Duty cycle $D = 12 / 40 = 0.30$ (30%), so $V_{\text{mean}} = 0.30 \times 5\ \text{V} = 1.5\ \text{V}$. Doubling the PWM frequency at the same duty cycle leaves $V_{\text{mean}}$ unchanged at $1.5\ \text{V}$ and cuts the ripple period in half, increasing smoothness.
> - A: Changing frequency at fixed duty cycle does not change the mean voltage.
> - C: Computes $12 / 25 = 48\%$, dividing $T_{\text{on}}$ by the frequency number `25` instead of the period $40\ \mu\text{s}$.
> - D: Higher PWM frequency increases smoothness, not decreases it.

### Q4 (slide 6)

![[cmpe453_lecture_10_lecture10_p006.jpg]]

Look at Figure 10-1 (PWM oscilloscope traces). Where are the PWM pulses widest, and what happens to the ripple period if the PWM frequency is quadrupled?

- A) Widest at the trough of the sine wave; ripple period becomes 4 times longer.
- B) Widest at the trough of the sine wave; ripple period becomes 1/4 as long.
- C) Widest at the peak of the sine wave; ripple period becomes 4 times longer.
- D) Widest at the peak of the sine wave; ripple period becomes 1/4 as long.

> [!success]- Answer
> **D.** Higher average voltage requires a higher duty cycle (wider HIGH pulses), so pulses are widest at the peak of the sine wave and narrowest at the trough. Because PWM frequency is inversely proportional to ripple time ($T = 1 / f_{\text{PWM}}$), quadrupling $f_{\text{PWM}}$ reduces the ripple period to $1/4$.
> - A: Both parts are inverted.
> - B: Ripple period is right, but narrow pulses produce the lowest average voltage (trough), not wide pulses.
> - C: Pulse width location is right, but frequency and ripple time are inversely proportional, not directly proportional.

## 3. Software PWM: LED brightening and dimming (slides 7-8)

### Q5 (slide 7)

![[cmpe453_lecture_10_lecture10_p007.jpg]]

Consider `pwmAllPins(uint8_t brightness)` on slide 7. What is its main architectural drawback compared with hardware timer PWM, and what happens when `brightness == 255`?

- A) It blocks the CPU during every PWM period; at `brightness == 255`, `i >= 255` is never true so LEDs stay ON for all 255 steps.
- B) It blocks the CPU during every PWM period; at `brightness == 255`, `LED_PORT` stays OFF for all 255 steps.
- C) It can only run on Timer0 pins (`PD5`, `PD6`); at `brightness == 255`, LEDs stay ON for all 255 steps.
- D) It requires an external DAC chip; at `brightness == 255`, LEDs blink at 1 Hz.

> [!success]- Answer
> **A.** `pwmAllPins()` uses a busy-wait `for` loop with `_delay_us(LED_DELAY)`, blocking the CPU from doing other work during each PWM period. Because `i` goes from `0` to `254`, when `brightness == 255` the condition `i >= 255` is never satisfied, so `LED_PORT` remains `0xff` (100% ON).
> - B: At `brightness == 255`, `LED_PORT = 0;` is never executed, so the LEDs are fully ON, not OFF.
> - C: Software PWM can toggle any GPIO pin (all 8 pins of `LED_PORT`), not just Timer0 pins.
> - D: PWM avoids the need for an external DAC chip.

### Q6 (slide 8)

![[cmpe453_lecture_10_lecture10_p008.jpg]]

In the software PWM example (255 iterations per period), you change `LED_DELAY` from `20` $\mu\text{s}$ to `10` $\mu\text{s}$ and call `pwmAllPins(51)`. What are (a) the approximate PWM frequency and duty cycle, and (b) how does the true measured frequency compare?

- A) (a) $\approx 392\ \text{Hz}$, $20.0\%$ duty cycle. (b) Slightly **lower** than $392\ \text{Hz}$ due to instruction overhead.
- B) (a) $\approx 392\ \text{Hz}$, $20.0\%$ duty cycle. (b) Slightly **higher** than $392\ \text{Hz}$ due to instruction overhead.
- C) (a) $\approx 196\ \text{Hz}$, $20.0\%$ duty cycle. (b) Slightly **lower** than $196\ \text{Hz}$ due to instruction overhead.
- D) (a) $\approx 392\ \text{Hz}$, $51.0\%$ duty cycle. (b) Slightly **lower** than $392\ \text{Hz}$ due to instruction overhead.

> [!success]- Answer
> **A.** Approximate period $T = 255 \times 10\ \mu\text{s} = 2.55\ \text{ms}$, so $f \approx 1 / 2.55\ \text{ms} \approx 392.2\ \text{Hz}$. Duty cycle $= 51 / 255 = 20.0\%$. Loop increments, comparisons, and branches add extra execution time to each iteration, lengthening $T$ and making the actual frequency slightly **lower**.
> - B: Instruction overhead makes the period longer, which lowers the frequency rather than raising it.
> - C: $196\ \text{Hz}$ is for the original `20 us` delay; halving the delay doubles the frequency.
> - D: Duty cycle is $51 / 255 = 20\%$, not $51\%$ (which treats `51` as a percentage out of 100).

## 4. Hardware PWM on the ATmega328P (slides 9-11)

### Q7 (slide 9)

![[cmpe453_lecture_10_lecture10_p009.jpg]]

On the ATmega328P (Arduino Uno), how many hardware PWM channels exist, and which AVR pins carry `OC0A`, `OC0B`, `OC1A`, and `OC1B`?

- A) 4 channels; `OC0A = PB3`, `OC0B = PB4`, `OC1A = PD4`, `OC1B = PD5`.
- B) 6 channels; `OC0A = PD6`, `OC0B = PD5`, `OC1A = PB1`, `OC1B = PB2`.
- C) 6 channels; `OC0A = PB1`, `OC0B = PB2`, `OC1A = PD6`, `OC1B = PD5`.
- D) 3 channels; `OC0A = PD6`, `OC1A = PB1`, `OC2A = PB3` (one per timer).

> [!success]- Answer
> **B.** The ATmega328P has 6 hardware PWM channels (2 per timer): Timer0 has `OC0A` (`PD6`, D6) and `OC0B` (`PD5`, D5); Timer1 has `OC1A` (`PB1`, D9) and `OC1B` (`PB2`, D10); Timer2 has `OC2A` (`PB3`, D11) and `OC2B` (`PD3`, D3).
> - A: 4 PWM channels (`OC0` on `PB3`, etc.) describes the ATmega32 from Lecture 9, not the ATmega328P.
> - C: Swaps Timer0's pins (`PD6`, `PD5`) with Timer1's pins (`PB1`, `PB2`).
> - D: Each ATmega328P timer has **two** compare channels (`A` and `B`), giving 6 outputs, not 3.

### Q8 (slides 10-11)

![[cmpe453_lecture_10_lecture10_p010.jpg]]

Timer2 drives both `OC2A` (`OCR2A = 100`) and `OC2B` (`OCR2B = 200`) in non-inverting Fast PWM (`TOP = 255`). Which statement accurately compares the two outputs?

- A) They have **different frequencies** and the **same duty cycle**.
- B) They have **different frequencies** and **different duty cycles**.
- C) They share the **same frequency** (synchronized to `TCNT2`) and have **independent duty cycles** ($\approx 39\%$ and $\approx 78\%$).
- D) They share the **same frequency** and must always have the **same duty cycle**.

> [!success]- Answer
> **C.** Both channels compare against the single shared counter `TCNT2`, so their PWM frequency is identical and synchronized. Because each channel has its own compare register (`OCR2A = 100`, `OCR2B = 200`), their duty cycles are independent ($(100+1)/256 \approx 39.5\%$ and $(200+1)/256 \approx 78.5\%$).
> - A: Backwards: frequency is shared and duty cycle is independent.
> - B: One counter (`TCNT2`) cannot produce two different frequencies on its two channels.
> - D: Separate `OCR2A` and `OCR2B` registers exist specifically to produce two independent duty cycles.

## 5. Fast PWM mode (slide 12)

### Q9 (slide 12)

![[cmpe453_lecture_10_lecture10_p012.jpg]]

An ATmega328P runs at $f_{\text{clk}} = 16\ \text{MHz}$ with Timer0 in **Fast PWM** mode and prescaler $N = 64$. What is $f_{\text{PWM}}$ with (a) fixed `TOP = 0xFF` (`255`) and (b) variable `TOP = 249`?

- A) (a) $976.56\ \text{Hz}$. (b) $1000\ \text{Hz}$.
- B) (a) $980.39\ \text{Hz}$. (b) $1004.02\ \text{Hz}$.
- C) (a) $490.20\ \text{Hz}$. (b) $502.01\ \text{Hz}$.
- D) (a) $976.56\ \text{Hz}$. (b) $1004.02\ \text{Hz}$.

> [!success]- Answer
> **A.** Fast PWM uses $f_{\text{PWM}} = f_{\text{clk}} / [N \times (1 + \text{TOP})]$.
> (a) $16\,000\,000 / (64 \times 256) = 976.56\ \text{Hz}$.
> (b) $16\,000\,000 / (64 \times 250) = 1000\ \text{Hz}$.
> - B: Forgets the `+ 1` in `(1 + TOP)` for both parts ($16\text{ MHz} / (64 \times 255) = 980.39\ \text{Hz}$, $16\text{ MHz} / (64 \times 249) = 1004.02\ \text{Hz}$).
> - C: Uses the Phase Correct formula ($2 \times N \times \text{TOP}$) instead of the Fast PWM formula.
> - D: (a) is right, but (b) forgets to add `1` to `TOP = 249`.

## 6. Phase Correct and Phase and Frequency Correct PWM (slides 13-14)

### Q10 (slide 13)

![[cmpe453_lecture_10_lecture10_p013.jpg]]

An ATmega328P ($f_{\text{clk}} = 16\ \text{MHz}$) runs in **Phase Correct PWM** mode with prescaler $N = 64$, `TOP = 0xFF` (`255`), non-inverting. (a) What is $f_{\text{PWM}}$? (b) What does `OCnx` do on compare match while up-counting versus while down-counting?

- A) (a) $488.28\ \text{Hz}$. (b) LOW on up-counting match, HIGH on down-counting match.
- B) (a) $490.20\ \text{Hz}$. (b) HIGH on up-counting match, LOW on down-counting match.
- C) (a) $490.20\ \text{Hz}$. (b) LOW on up-counting match, HIGH on down-counting match.
- D) (a) $976.56\ \text{Hz}$. (b) LOW on up-counting match, HIGH on down-counting match.

> [!success]- Answer
> **C.** (a) Phase Correct PWM uses $f_{\text{PWM}} = f_{\text{clk}} / (2 \times N \times \text{TOP}) = 16\,000\,000 / (2 \times 64 \times 255) = 490.20\ \text{Hz}$ (510 ticks per cycle, no `+ 1`).
> (b) In non-inverting Phase Correct PWM, `OCnx` is cleared **LOW** on compare match while up-counting and set **HIGH** on compare match while down-counting.
> - A: Uses `2 * 256 = 512` ticks ($488.28\ \text{Hz}$) instead of `2 * 255 = 510` ticks.
> - B: (a) is right, but (b) describes **inverting** mode, not non-inverting mode.
> - D: $976.56\ \text{Hz}$ is the **Fast PWM** frequency (missing the factor of 2 for dual-slope counting).

### Q11 (slide 14)

![[cmpe453_lecture_10_lecture10_p014.jpg]]

How does **Phase and Frequency Correct PWM** differ from **Phase Correct PWM**?

- A) They differ only when `TOP` is changed during operation: Phase & Frequency Correct updates at **BOTTOM**, whereas Phase Correct updates at **TOP**.
- B) Phase & Frequency Correct runs at twice the frequency of Phase Correct PWM.
- C) Phase & Frequency Correct counts only upward (sawtooth), whereas Phase Correct counts up and down (triangle).
- D) They differ only when `TOP` is changed during operation: Phase & Frequency Correct updates at **TOP**, whereas Phase Correct updates at **BOTTOM**.

> [!success]- Answer
> **A.** When `TOP` stays fixed, both modes work identically with $f = f_{\text{clk}} / (2 \times N \times \text{TOP})$. When `TOP` is modified dynamically, Phase & Frequency Correct updates at **BOTTOM** (`0`) so every cycle stays symmetric, whereas Phase Correct updates at **TOP**.
> - B: Both are dual-slope modes with the exact same frequency formula.
> - C: Counting only upward describes Fast PWM; both Phase Correct modes are dual-slope (triangle).
> - D: Swaps the update points of the two modes.

## 7. Timer0 8-bit PWM architecture and modes (slides 15-16)

### Q12 (slides 15-16)

![[cmpe453_lecture_10_lecture10_p016.jpg]]

You configure Timer0 in **Mode 7** (Fast PWM with variable `TOP = OCR0A`) so you can set an exact custom PWM frequency. Which output pin must you use to vary the duty cycle from 10% to 90%, and why?

- A) `OC0A` (`PD6`), because `OCR0A` controls both frequency and duty cycle independently.
- B) `OC0B` (`PD5`), because `OCR0A` is occupied defining `TOP` (the period/frequency), leaving `OCR0B` free for duty cycle.
- C) Either `OC0A` or `OC0B`, because both pins have separate `TOP` registers.
- D) Neither pin can vary duty cycle in Mode 7; variable duty cycle is only possible when `TOP = 0xFF`.

> [!success]- Answer
> **B.** In variable-TOP modes (Mode 5 and Mode 7), `OCR0A` defines `TOP` (which sets the PWM period/frequency). Consequently `OC0A` cannot produce arbitrary duty cycles; you control the variable duty cycle on `OC0B` (`PD5`) by writing `0` to `OCR0A` into `OCR0B`.
> - A: A single register `OCR0A` cannot hold two different values at once (both `TOP` and an arbitrary compare threshold).
> - C: Timer0 has only one counter (`TCNT0`) and one `TOP` value shared by both channels.
> - D: `OC0B` still produces full variable-duty PWM in Mode 5 and Mode 7 using `OCR0B`.

## 8. Timer0 control and flag registers on ATmega328P (slides 17-19)

### Q13 (slide 17)

![[cmpe453_lecture_10_lecture10_p017.jpg]]

Using the ATmega328P `TCCR0A` layout (`COM0A1 COM0A0 COM0B1 COM0B0 - - WGM01 WGM00`), what hex value configures **Fast PWM (`TOP = 0xFF`)** with `OC0A` in **non-inverting** mode and `OC0B` in **inverting** mode?

- A) `0xA3` (`0b10100011`)
- B) `0xB1` (`0b10110001`)
- C) `0xE3` (`0b11100011`)
- D) `0xB3` (`0b10110011`)

> [!success]- Answer
> **D.** `COM0A1:0 = 10` (non-inverting, bits 7:6), `COM0B1:0 = 11` (inverting, bits 5:4), bits 3:2 = `00`, and Fast PWM Mode 3 needs `WGM01:0 = 11` (bits 1:0). Combined: `0b10110011 = 0xB3`.
> - A: `0xA3` (`0b10100011`) sets both `OC0A` and `OC0B` to non-inverting (`10`, `10`).
> - B: `0xB1` (`0b10110001`) sets `WGM01:0 = 01`, which is Phase Correct PWM (Mode 1), not Fast PWM.
> - C: `0xE3` (`0b11100011`) swaps the channels: `OC0A` inverting (`11`) and `OC0B` non-inverting (`10`).

### Q14 (slide 18)

![[cmpe453_lecture_10_lecture10_p018.jpg]]

Using the `TCCR0B` register (`FOC0A FOC0B - - WGM02 CS02 CS01 CS00`, with `FOC0A = FOC0B = 0`): (a) What hex value selects **Mode 7 (Fast PWM, `TOP = OCR0A`)** with prescaler **`clk / 64`**? (b) What is the true mode name for Mode 5 (`WGM02:0 = 101`), correcting the typo on slide 18?

- A) (a) `0x0B`. (b) PWM, Phase Correct (`TOP = OCR0A`).
- B) (a) `0x03`. (b) PWM, Phase Correct (`TOP = OCR0A`).
- C) (a) `0x0B`. (b) Fast PWM, Phase Corrected (`TOP = OCR0A`).
- D) (a) `0x0C`. (b) CTC (`TOP = OCR0A`).

> [!success]- Answer
> **A.** (a) Mode 7 sets `WGM02 = 1` (bit 3) and prescaler `clk / 64` sets `CS02:00 = 011` (bits 2:0), giving `0b00001011 = 0x0B`.
> (b) Mode 5 (`WGM02:0 = 101`) is **PWM, Phase Correct** with `TOP = OCR0A` (slide 18 accidentally wrote *"Fast PWM, Phase Corrected"*).
> - B: `0x03` leaves `WGM02 = 0`, which gives Mode 3 (`TOP = 0xFF`) instead of Mode 7 (`TOP = OCR0A`).
> - C: Repeats the slide 18 naming error; there is no "Fast PWM, Phase Corrected" mode.
> - D: `0x0C` (`0b00001100`) selects prescaler `/256`, and CTC is Mode 2 (`010`), not Mode 5 (`101`).

### Q15 (slide 19)

![[cmpe453_lecture_10_lecture10_p019.jpg]]

Look at `TIFR0` on the ATmega328P. What are the hex masks of `TOV0`, `OCF0A`, and `OCF0B`, and how does this differ from `TIFR` on the ATmega32 (Lecture 9)?

- A) `TOV0 = 0x04`, `OCF0A = 0x02`, `OCF0B = 0x01`; ATmega328P shares `TIFR0` across all three timers.
- B) `TOV0 = 0x01`, `OCF0A = 0x02`, `OCF0B = 0x04`; ATmega328P gives Timer0 its own `TIFR0` register with two compare flags (`A` and `B`).
- C) `TOV0 = 0x01`, `OCF0A = 0x02`, `OCF0B = 0x04`; ATmega32 also had `TIFR0` and `OCF0B`.
- D) `TOV0 = 0x01`, `OCF0A = 0x04`, `OCF0B = 0x02`; ATmega328P gives Timer0 its own `TIFR0` register.

> [!success]- Answer
> **B.** In `TIFR0`, bit 0 is `TOV0` (`0x01`), bit 1 is `OCF0A` (`0x02`), and bit 2 is `OCF0B` (`0x04`). Unlike the ATmega32 (which combined all timers into one `TIFR` register with a single `OCF0`), the ATmega328P gives Timer0 its own `TIFR0` register and two compare channels (`A` and `B`).
> - A: Bit order is reversed, and `TIFR0` belongs only to Timer0 (Timer1 uses `TIFR1`, Timer2 uses `TIFR2`).
> - C: ATmega32 had a single shared `TIFR` and only one Timer0 channel (`OCF0`).
> - D: Swaps bit 1 (`OCF0A = 0x02`) and bit 2 (`OCF0B = 0x04`).

## 9. Worked Fast PWM program on Timer0 (slide 20)

### Q16 (slide 20)

![[cmpe453_lecture_10_lecture10_p020.jpg]]

In the C program on slide 20 (`16 MHz`, Mode 3 Fast PWM with `TOP = 0xFF`, prescaler `/8`, `OCR0A = 128`), what is the **exact** PWM frequency, and what happens if you add `OCR0A++;` inside `{ ... }` without removing the semicolon from `while (1);`?

- A) Exact $8000\ \text{Hz}$; `OCR0A++` runs repeatedly to fade the LED.
- B) $7812.5\ \text{Hz}$; `OCR0A++` runs repeatedly to fade the LED.
- C) $7812.5\ \text{Hz}$; `OCR0A++` never runs because `while (1);` loops forever on an empty body.
- D) $3921.6\ \text{Hz}$; `OCR0A++` never runs because `while (1);` loops forever on an empty body.

> [!success]- Answer
> **C.** Fast PWM with `TOP = 255` and prescaler 8 gives $f_{\text{PWM}} = 16\,000\,000 / (8 \times 256) = 7812.5\ \text{Hz}$ (the slide comment "8kHz" is rounded). The semicolon after `while (1);` ends the loop statement, so the CPU spins forever before reaching `{ ... }` and `OCR0A++` never runs.
> - A: Takes the rounded comment "8kHz" as exact and misses the stray semicolon bug.
> - B: Frequency is right, but misses the stray semicolon on `while (1);`.
> - D: $3921.6\ \text{Hz}$ ($16\text{ MHz} / (2 \times 8 \times 255)$) is the Phase Correct frequency, not Fast PWM.

### Q17 (slide 20)

You modify the slide 20 program ($16\ \text{MHz}$) to output **inverting Fast PWM (`TOP = 0xFF`)** on **`OC0B` (`PD5`)** with prescaler **`64`** and an exact **25% HIGH duty cycle**. Which values for `OCR0B`, `TCCR0A`, and `TCCR0B` are correct?

- A) `OCR0B = 63`, `TCCR0A = 0x33`, `TCCR0B = 0x03`.
- B) `OCR0B = 191`, `TCCR0A = 0x33`, `TCCR0B = 0x03`.
- C) `OCR0B = 191`, `TCCR0A = 0x23`, `TCCR0B = 0x03`.
- D) `OCR0B = 191`, `TCCR0A = 0x33`, `TCCR0B = 0x04`.

> [!success]- Answer
> **B.** In **inverting** Fast PWM, `OC0B` is LOW for `OCR0B + 1` ticks and HIGH for `255 - OCR0B` ticks. For 25% HIGH ($64 / 256$): `255 - OCR0B = 64` $\implies$ `OCR0B = 191`. `TCCR0A` needs `COM0B1:0 = 11` and `WGM01:0 = 11` (`0b00110011 = 0x33`). `TCCR0B` needs prescaler `/64` (`CS02:00 = 011` = `0x03`).
> - A: `OCR0B = 63` gives 25% in **non-inverting** mode, which in inverting mode gives **75% HIGH** (`(255 - 63) / 256 = 192 / 256`).
> - C: `TCCR0A = 0x23` (`COM0B1:0 = 10`) selects **non-inverting** mode instead of inverting mode.
> - D: `TCCR0B = 0x04` (`CS02:00 = 100`) selects prescaler `/256` instead of `/64`.

## 10. Timing diagrams: Fast PWM vs Phase Correct PWM (slide 21, L10.1)

### Q18 (slide 21, Fast PWM)

![[cmpe453_lecture_10_lecture10_1_timing_p021.jpg]]

Look at **Figure 18-6 (Fast PWM Mode, Timing Diagram)** on slide 21. When are the double-buffered `OCRnx` register updated and the `TOVn` flag set, and how does `COMnx1:0 = 3` compare with `COMnx1:0 = 2`?

- A) Both occur at the `TOP`/overflow wrap to `BOTTOM`; `COMnx1:0 = 3` is the exact logical complement of `COMnx1:0 = 2`.
- B) `OCRnx` updates at compare match and `TOVn` sets at `BOTTOM`; `COMnx1:0 = 3` is shifted by half a period.
- C) Both occur at compare match; `COMnx1:0 = 3` runs at half the frequency of `COMnx1:0 = 2`.
- D) `OCRnx` updates at `BOTTOM` and `TOVn` sets at compare match; `COMnx1:0 = 3` is identical to `COMnx1:0 = 2`.

> [!success]- Answer
> **A.** Figure 18-6 shows the label *"OCRnx Update and TOVn Interrupt Flag Set"* pointing to the `TOP`/overflow transition at the end of every sawtooth ramp. The two output traces `OCnx` (`COMnx1:0 = 2`, non-inverting) and $\overline{\text{OCnx}}$ (`COMnx1:0 = 3`, inverting) are exact complements.
> - B: Updating `OCRnx` immediately at compare match could cause glitch pulses; double buffering waits until the end of the cycle.
> - C: Compare match sets `OCFnx`, not `TOVn`, and inverting mode keeps the same frequency.
> - D: `TOVn` is the overflow flag (not compare match), and `COM = 3` inverts the output rather than duplicating `COM = 2`.

### Q19 (slide 21, Phase Correct PWM)

![[cmpe453_lecture_10_lecture10_1_timing_p021.jpg]]

Look at **Figure 14-7 (Phase Correct PWM Mode, Timing Diagram)** on slide 21. Where on the triangle wave is `OCRnx` updated, where is `TOVn` set, and why do the pulses stay center-aligned when duty cycle changes?

- A) `OCRnx` updates at `BOTTOM` and `TOVn` sets at `TOP`; pulses stay center-aligned because `TCNTn` resets abruptly at `TOP`.
- B) `OCRnx` updates at `TOP` and `TOVn` sets at `BOTTOM`; pulses stay center-aligned because compare matches occur symmetrically on both the up-slope and the down-slope.
- C) Both `OCRnx` update and `TOVn` occur at `TOP`; pulses stay center-aligned because the prescaler doubles automatically.
- D) Both `OCRnx` update and `TOVn` occur at `BOTTOM`; pulses stay center-aligned because `OCFnx` fires only once per period.

> [!success]- Answer
> **B.** Follow the arrows in Figure 14-7: `OCRnx Update` points to the peaks (**`TOP`**), while `TOVn Interrupt Flag Set` points to the valleys (**`BOTTOM`**, `0`). Because `TCNTn` ramps up and down at the same rate, `TCNTn == OCRnx` triggers twice per cycle at symmetric points before and after the peak/valley, keeping every pulse centered.
> - A: Reverses `TOP` and `BOTTOM`, and abrupt reset at `TOP` is Fast PWM (sawtooth), not Phase Correct PWM.
> - C: `TOVn` sets at `BOTTOM` (not `TOP`), and the prescaler does not change automatically.
> - D: `OCRnx` updates at `TOP` in Phase Correct mode (updating at `BOTTOM` is Phase & Frequency Correct mode), and `OCFnx` fires twice per cycle.
