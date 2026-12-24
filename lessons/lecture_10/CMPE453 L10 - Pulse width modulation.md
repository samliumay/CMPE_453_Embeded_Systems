---
course: CMPE 453 Embedded Systems
lecture: 10
title: "Pulse width modulation: software PWM and ATmega328P Timer0 PWM"
tags: [cmpe453, lecture]
slides: lectures/lecture_10/Lecture10.pdf
---
# CMPE 453 · Lecture 10 · Pulse width modulation

> [!summary] In short
> - Digital AVR pins only output logic LOW (`0 V`) or logic HIGH (`5 V`). **PWM (Pulse Width Modulation)** toggles a pin rapidly so the load sees an average voltage proportional to the **duty cycle**: $D = T_{\text{on}} / (T_{\text{on}} + T_{\text{off}})$ and $V_{\text{out}} = D \times V_{\text{in}}$.
> - Higher **PWM frequency** ($f_{\text{PWM}} = 1 / T_{\text{total}}$) shrinks the ripple period and produces a smoother averaged output.
> - **Software PWM** (a `for` loop with `_delay_us()`) works on any pin, but blocks the CPU and loses accuracy to loop overhead. **Hardware PWM** uses the AVR's timers to drive pins automatically with zero CPU involvement.
> - Unlike Lecture 9 (which showed ATmega32 registers), Lecture 10 uses the **ATmega328P** (Arduino Uno), which has **6 hardware PWM outputs** (two per timer: `OC0A`/`OC0B`, `OC1A`/`OC1B`, `OC2A`/`OC2B`). Two channels on the same timer share one counter (`TCNTn`) and **frequency**, while having **independent duty cycles** (`OCRnA`, `OCRnB`).
> - **Fast PWM** (single-slope sawtooth, `0` to `TOP`): $f_{\text{PWM}} = f_{\text{clk}} / [N \times (1 + \text{TOP})]$. Highest frequency; ideal for LED fading, DACs, and power regulation.
> - **Phase Correct PWM** (dual-slope triangle, `0` to `TOP` to `0`): $f_{\text{PWM}} = f_{\text{clk}} / (2 \times N \times \text{TOP})$. Half the frequency, symmetric center-aligned pulses; ideal for motor control.
> - **Phase and Frequency Correct PWM** (Timer1) updates `TOP`/`OCR` at **BOTTOM** instead of **TOP**, preserving symmetry even when frequency changes dynamically.
> - Timer0 uses **`TCCR0A`** (`COM0A1:0`, `COM0B1:0`, `WGM01:0`), **`TCCR0B`** (`WGM02`, `CS02:00`), **`OCR0A`/`OCR0B`**, and **`TIFR0`**. This note also includes the extra timing-diagram slide (slide 21) from `Lecture10.1_With_TimingDiags.pdf`.

## 1. Motivation and theory of PWM (slides 2-4)
![[cmpe453_lecture_10_lecture10_p002.jpg]]
![[cmpe453_lecture_10_lecture10_p003.jpg]]
![[cmpe453_lecture_10_lecture10_p004.jpg]]

**Notes.** Standard AVR digital I/O pins are strictly binary: either logic `LOW` (0 V) or logic `HIGH` (5 V on the Arduino Uno). Yet many real-world tasks need continuous intermediate levels (slide 2):
- **Fading an LED** smoothly instead of blinking it full on/off.
- **Running a DC motor at half speed** instead of only stopped or full speed.
- **Volume control** or generating analog waveforms (simple DAC).

**How PWM works (slide 3).** Pulse Width Modulation switches a digital output pin between HIGH and LOW so quickly that the attached device cannot follow each individual switch (the human eye integrates LED flashes above ~60 Hz; a motor's inertia averages torque; an RC filter averages voltage). As a result, the load responds to the **time-averaged voltage**.

Two core formulas (slides 3-4):

$$D = \frac{T_{\text{on}}}{T_{\text{on}} + T_{\text{off}}} = \frac{T_{\text{on}}}{T_{\text{total}}}, \qquad \text{Duty Cycle (\%)} = D \times 100\%$$

$$V_{\text{out}} = D \times V_{\text{in}} = \frac{T_{\text{on}}}{T_{\text{total}}} \times V_{\text{in}}$$

Look at the three waveforms on slide 4: all three have the **same period** $T_{\text{total}}$ (same frequency), and only the pulse width $T_{\text{on}}$ changes:
- **50% duty cycle:** HIGH for half the period ($V_{\text{out}} = 2.5\ \text{V}$ on a 5 V pin).
- **75% duty cycle:** HIGH for three-quarters of the period ($V_{\text{out}} = 3.75\ \text{V}$).
- **25% duty cycle:** HIGH for one-quarter of the period ($V_{\text{out}} = 1.25\ \text{V}$).

> [!warning] Watch out
> Slide 3 writes `Duty_Cycle = [ON_time / (ON_time + OFF_time)] * 100` (giving a **percentage**, e.g. `40`), and right below writes `Output_Voltage = Duty_Cycle * Input_Voltage`. Do not multiply `40 * 5 V = 200 V`! In the voltage formula, always use the **fractional** duty cycle $D \in [0, 1]$ (e.g. `0.40 * 5 V = 2.0 V`), as slide 4 shows with $D = T_{\text{on}} / T_{\text{total}}$ and $V_{\text{out}} = D \times V_{\text{in}}$.

> [!question]- Check (slides 2-3): A 5 V AVR pin outputs a PWM signal that stays HIGH for $3\ \text{ms}$ and LOW for $7\ \text{ms}$ every cycle. Find (a) the total period $T_{\text{total}}$ and PWM frequency $f$, (b) the duty cycle as a fraction and as a percentage, and (c) the average output voltage $V_{\text{out}}$.
> (a) $T_{\text{total}} = T_{\text{on}} + T_{\text{off}} = 3\ \text{ms} + 7\ \text{ms} = \mathbf{10\ \text{ms}}$. Frequency $f = 1 / (10 \times 10^{-3}\ \text{s}) = \mathbf{100\ \text{Hz}}$.
> (b) $D = 3\ \text{ms} / 10\ \text{ms} = \mathbf{0.30} = \mathbf{30\%}$.
> (c) $V_{\text{out}} = D \times V_{\text{in}} = 0.30 \times 5\ \text{V} = \mathbf{1.5\ \text{V}}$.

> [!question]- Check (slide 4): A 5 V PWM signal has a fixed period $T_{\text{total}} = 200\ \mu\text{s}$. Using the three cases on slide 4 (25%, 50%, and 75% duty cycle), find $T_{\text{on}}$, $T_{\text{off}}$, and $V_{\text{out}}$ for each case.
> - **25%:** $T_{\text{on}} = 0.25 \times 200 = \mathbf{50\ \mu\text{s}}$, $T_{\text{off}} = \mathbf{150\ \mu\text{s}}$, $V_{\text{out}} = 0.25 \times 5 = \mathbf{1.25\ \text{V}}$.
> - **50%:** $T_{\text{on}} = 0.50 \times 200 = \mathbf{100\ \mu\text{s}}$, $T_{\text{off}} = \mathbf{100\ \mu\text{s}}$, $V_{\text{out}} = 0.50 \times 5 = \mathbf{2.50\ \text{V}}$.
> - **75%:** $T_{\text{on}} = 0.75 \times 200 = \mathbf{150\ \mu\text{s}}$, $T_{\text{off}} = \mathbf{50\ \mu\text{s}}$, $V_{\text{out}} = 0.75 \times 5 = \mathbf{3.75\ \text{V}}$.

## 2. PWM frequency and output smoothness (slides 5-6)
![[cmpe453_lecture_10_lecture10_p005.jpg]]
![[cmpe453_lecture_10_lecture10_p006.jpg]]

**Notes.** A PWM waveform has two independent parameters:
1. **Duty cycle ($D$):** sets the **average voltage** level.
2. **PWM frequency ($f_{\text{PWM}} = 1 / T_{\text{total}}$):** how many full pulses (ripples) occur per second.

Slide 5 shows a 5 V PWM signal with period $T = 100\ \mu\text{s}$ ($f = 1 / 100\ \mu\text{s} = 10\ \text{kHz}$) and `Duty = 40%`:
- $T_{\text{on}} = 40\ \mu\text{s}$, $T_{\text{off}} = 60\ \mu\text{s}$.
- Mean output voltage $= 0.40 \times 5\ \text{V} = 2\ \text{V}$ (blue line).

**Why higher PWM frequency matters (slides 5-6).** Look at Figure 10-1 on slide 6:
- The **top trace** is the raw digital PWM signal whose duty cycle is varied slowly over time (narrow pulses on the left/right troughs, wide pulses in the middle peak).
- The **bottom trace** is the same signal after passing through a low-pass filter (RC filter). It reconstructs a smooth analog sine wave, except for tiny sawtooth-like **ripples** riding on top of it at the PWM frequency.
- Because the ripple period is $T_{\text{ripple}} = 1 / f_{\text{PWM}}$, **PWM frequency is inversely proportional to ripple time**. Increasing $f_{\text{PWM}}$ makes each ripple shorter and smaller after filtering, so the output signal becomes smoother.

> [!info] Choosing a PWM frequency in practice (beyond the slides)
> - **LED dimming:** above ~100 to 200 Hz avoids visible flicker to the human eye (above ~1 kHz avoids flicker on cameras).
> - **DC motors / audio:** keep $f_{\text{PWM}}$ above the audible range (~20 kHz) so the motor windings do not emit an annoying high-pitched whine.
> - **RC low-pass filter DAC:** pick $f_{\text{PWM}}$ much higher than the filter's cutoff frequency $f_c = 1 / (2\pi RC)$ so the switching ripple is heavily attenuated while the slow control signal passes through.

> [!question]- Check (slide 5): A 5 V PWM signal runs at $f_{\text{PWM}} = 25\ \text{kHz}$ with an ON time of $T_{\text{on}} = 12\ \mu\text{s}$. Find (a) the period $T$, (b) the duty cycle, (c) the mean output voltage, and (d) how doubling the frequency to $50\ \text{kHz}$ (at the same duty cycle) affects the output smoothness.
> (a) $T = 1 / (25\,000\ \text{Hz}) = \mathbf{40\ \mu\text{s}}$.
> (b) $D = 12\ \mu\text{s} / 40\ \mu\text{s} = \mathbf{0.30} = \mathbf{30\%}$.
> (c) $V_{\text{mean}} = 0.30 \times 5\ \text{V} = \mathbf{1.5\ \text{V}}$.
> (d) The mean voltage stays **$1.5\ \text{V}$**, while the ripple period drops in half ($20\ \mu\text{s}$), making the filtered output **smoother**.

> [!question]- Check (slide 6): Examine Figure 10-1 on slide 6. (a) Where along the filtered sine wave (bottom trace) are the PWM pulses (top trace) widest, and where are they narrowest? (b) If you quadruple the PWM frequency, what happens to the time between ripples?
> (a) The PWM pulses are **widest** (highest duty cycle) at the **peak** of the sine wave, and **narrowest** (lowest duty cycle) at the **trough** (minimum) of the sine wave.
> (b) Because PWM frequency is inversely proportional to ripple time ($T = 1 / f_{\text{PWM}}$), quadrupling $f_{\text{PWM}}$ cuts the ripple time to **one-quarter** of its original value.

## 3. Software PWM: LED brightening and dimming (slides 7-8)
![[cmpe453_lecture_10_lecture10_p007.jpg]]
![[cmpe453_lecture_10_lecture10_p008.jpg]]

**Notes.** Slide 7 implements **software PWM** (bit-banging) to smoothly brighten and dim all 8 LEDs on `LED_PORT`:

```c
#include <avr/io.h>
#include <util/delay.h>
#include "pinDefines.h"

#define LED_DELAY 20                      /* microseconds */

void pwmAllPins(uint8_t brightness) {
  uint8_t i;
  LED_PORT = 0xff;                        /* turn all LEDs ON */
  for (i = 0; i < 255; i++) {
    if (i >= brightness) {
      LED_PORT = 0;                       /* turn OFF once ON time is done */
    }
    _delay_us(LED_DELAY);
  }
}

int main(void) {
  uint8_t brightness = 0;
  int8_t direction = 1;
  LED_DDR = 0xff;

  while (1) {
    if (brightness == 0)   { direction = 1; }
    if (brightness == 255) { direction = -1; }
    brightness += direction;
    pwmAllPins(brightness);
  }
  return 0;
}
```

**How one PWM period works (slide 8).** Each call to `pwmAllPins(brightness)` runs `N = 255` loop iterations (`i = 0` to `254`), each taking roughly `LED_DELAY = 20 us`:
- `brightness = 64`: ON for 64 iterations, OFF for 191 iterations ($64 / 255 = 25.1\%$ duty cycle).
- `brightness = 128`: ON for 128 iterations, OFF for 127 iterations ($128 / 255 = 50.2\%$ duty cycle).
- `brightness = 192`: ON for 192 iterations, OFF for 63 iterations ($192 / 255 = 75.3\%$ duty cycle).

Approximate period and frequency:

$$T \approx N \times \text{delay} = 255 \times 20\ \mu\text{s} = 5.1\ \text{ms}$$

$$f_{\text{PWM}} \approx \frac{1}{\text{delay} \times N} = \frac{1}{5.1\ \text{ms}} \approx 196\ \text{Hz}$$

The **actual** frequency is slightly lower than 196 Hz because every iteration also spends CPU cycles executing `i++`, `i >= brightness`, `LED_PORT = 0`, and loop branching.

**Limitations of software PWM (slide 7).**
- `pwmAllPins()` **blocks** the CPU for the entire 5.1 ms period: the processor cannot read sensors, answer serial traffic, or run other code while generating the waveform.
- Any interrupt firing during `pwmAllPins()` stretches the delay and causes visible flicker.
- Hardware PWM using an AVR timer generates the exact same waveform automatically in hardware, freeing the CPU completely.

> [!warning] Slide typo
> Slide 7 writes `delay: m sec. per step` on the right margin, whereas the code on the same slide uses `_delay_us(LED_DELAY)` with `#define LED_DELAY 20 /* microseconds */` (20 $\mu\text{s}$, confirmed by slide 8's $T = 255 \times 20\ \mu\text{s} = 5.1\ \text{ms}$). Always check the unit: if it were 20 ms per step, one PWM cycle would take 5.1 seconds!

> [!info] Tiny glitch at `brightness == 0` (beyond the slides)
> Look closely at `pwmAllPins(0)`: the line `LED_PORT = 0xff;` executes **before** the `for` loop, and `if (0 >= 0) LED_PORT = 0;` turns the LEDs off a few clock cycles later. That creates a sub-microsecond dim flash at `brightness == 0`. Wrapping `LED_PORT = 0xff;` in `if (brightness > 0)` removes it cleanly. (Notice `main()` also increments `brightness` to `1` before the very first call, and calls `pwmAllPins(0)` only after ramping back down.)

> [!question]- Check (slide 7): Look at `pwmAllPins()` on slide 7. (a) Why is hardware PWM on an AVR timer much better than `pwmAllPins()` for a real embedded system? (b) What happens inside `pwmAllPins()` when `brightness == 255`?
> (a) `pwmAllPins()` keeps the CPU trapped in a blocking `_delay_us()` loop for every ON/OFF transition of every PWM period, so the CPU cannot do other tasks and any interrupt distorts the timing. A hardware timer generates the waveform independently in silicon with zero CPU overhead.
> (b) Since `i` runs from `0` to `254`, `i >= 255` is **never true**. `LED_PORT` stays `0xff` for all 255 iterations (100% duty cycle).

> [!question]- Check (slide 8): Suppose you change `#define LED_DELAY` from `20` to `10` ($\mu\text{s}$), keeping 255 iterations per cycle, and call `pwmAllPins(51)`. Find (a) the approximate period $T$, (b) the approximate PWM frequency $f_{\text{PWM}}$, (c) the duty cycle, and (d) whether the real frequency measured on a scope is slightly higher or slightly lower than your answer in (b).
> (a) $T \approx 255 \times 10\ \mu\text{s} = 2550\ \mu\text{s} = \mathbf{2.55\ \text{ms}}$.
> (b) $f_{\text{PWM}} \approx 1 / (2.55 \times 10^{-3}\ \text{s}) \approx \mathbf{392.2\ \text{Hz}}$.
> (c) Duty cycle $= 51 / 255 = \mathbf{20.0\%}$ (51 iterations ON, 204 iterations OFF).
> (d) **Slightly lower**, because instruction execution overhead (loop increment, comparison, branching) adds extra time to each iteration, making the true period slightly longer than $2.55\ \text{ms}$.

## 4. Hardware PWM on the ATmega328P (slides 9-11)
![[cmpe453_lecture_10_lecture10_p009.jpg]]
![[cmpe453_lecture_10_lecture10_p010.jpg]]
![[cmpe453_lecture_10_lecture10_p011.jpg]]

**Notes.** Starting on slide 9, the slides switch from the ATmega32 (used in [[CMPE453 L09 - Timers and counters]]) to the **ATmega328 / ATmega328P** (the exact MCU on your Arduino Uno).

The ATmega328P has **6 hardware PWM outputs**, two per Timer/Counter (slide 9):

| Timer | Width | Output Compare channels | ATmega328P pins | Arduino Uno pins |
|---|---|---|---|---|
| **Timer0** | 8-bit | `OC0A`, `OC0B` | `PD6`, `PD5` | D6, D5 |
| **Timer1** | 16-bit | `OC1A`, `OC1B` | `PB1`, `PB2` | D9, D10 |
| **Timer2** | 8-bit | `OC2A`, `OC2B` | `PB3`, `PD3` | D11, D3 |

**Three hardware PWM modes (slide 10):**
1. **Fast PWM** (all three timers)
2. **Phase Correct PWM** (all three timers)
3. **Phase and Frequency Correct PWM** (16-bit Timer1 only on ATmega328P)

**Why two output channels per timer? (slides 10-11).** Having two compare units (`OCRnA` and `OCRnB`) attached to **one** counter (`TCNTn`) lets a single timer drive **two independent duty cycles** at the **same shared frequency**:

| Feature | Channel A (Timer2 example) | Channel B (Timer2 example) |
|---|---|---|
| Counter | `TCNT2` (shared) | `TCNT2` (shared) |
| Compare register | `OCR2A` | `OCR2B` |
| Output pin | `OC2A` (`PB3`) | `OC2B` (`PD3`) |
| Duty cycle | **Independent** | **Independent** |
| Frequency | **Shared** | **Shared** |

Slide 11 traces `TCNT2` counting from `0` to `255` with `OCR2A = 100` and `OCR2B = 200`:
- At `TCNT2 = 50`: neither channel matches.
- At `TCNT2 = 100`: **Compare A matches** (`OC2A` changes state), Compare B does not.
- At `TCNT2 = 150`: neither matches.
- At `TCNT2 = 200`: **Compare B matches** (`OC2B` changes state), Compare A does not.
- At `TCNT2 = 255`: both reach end of counting and reset together at the same frequency.

> [!info] ATmega32 (Lecture 9) vs ATmega328P (Lecture 10) (beyond the slides)
> On the ATmega32 (Lecture 9), Timer0 and Timer2 each had only **one** output compare channel (`OCR0` on `PB3`, `OCR2` on `PD7`) and a single control register (`TCCR0`, `TCCR2`), giving 4 hardware PWM pins total (`OC0`, `OC1A`, `OC1B`, `OC2`). On the ATmega328P (Arduino Uno, Lecture 10), Timer0 and Timer2 each have **two** channels (`A` and `B`) and split control into two registers (`TCCR0A`/`TCCR0B`, `TCCR2A`/`TCCR2B`), giving **6** PWM pins total (the 6 pins marked with `~` on the Arduino Uno board: D3, D5, D6, D9, D10, D11).

> [!question]- Check (slide 9): On the ATmega328P (Arduino Uno): (a) How many hardware PWM outputs exist in total, and how are they distributed across Timer0, Timer1, and Timer2? (b) Which AVR port pins correspond to `OC0A`, `OC0B`, `OC1A`, and `OC1B`?
> (a) **6 hardware PWM outputs** in total: **2 per timer** (`OC0A`/`OC0B` on 8-bit Timer0, `OC1A`/`OC1B` on 16-bit Timer1, `OC2A`/`OC2B` on 8-bit Timer2).
> (b) `OC0A` = **`PD6`** (Uno D6), `OC0B` = **`PD5`** (Uno D5), `OC1A` = **`PB1`** (Uno D9), `OC1B` = **`PB2`** (Uno D10).

> [!question]- Check (slides 10-11): Timer2 runs in non-inverting Fast PWM (`TOP = 255`) with `OCR2A = 100` and `OCR2B = 200`, as traced on slide 11. (a) Can `OC2A` and `OC2B` run at two different PWM frequencies? Why or why not? (b) Approximately what duty cycles do `OC2A` and `OC2B` produce?
> (a) **No.** Both channels compare against the **same shared counter `TCNT2`**, so they always share the same period and frequency (and are synchronized). Only their **duty cycles** are independent.
> (b) With 256 counts (`0` to `255`), `OC2A` matches at 100 giving $(100 + 1) / 256 \approx \mathbf{39.5\%}$ (approx. $100 / 256 \approx 39.1\%$), and `OC2B` matches at 200 giving $(200 + 1) / 256 \approx \mathbf{78.5\%}$ (approx. $200 / 256 \approx 78.1\%$).

## 5. Fast PWM mode (slide 12)
![[cmpe453_lecture_10_lecture10_p012.jpg]]

**Notes.** **Fast PWM** is a **single-slope** (sawtooth) mode that counts just like a Normal/CTC counter:
1. The clock (through the prescaler $N$) increments `TCNTn` from `BOTTOM` (`0`) upward toward `TOP` (`0xFF` or `OCRnA`).
2. When `TCNTn == OCRnx`, the comparator sets `OCFnx` and tells the Waveform Generator to change the `OCnx` pin:
   - **Non-inverting mode (`COMnx1:0 = 10`):** pin is set **HIGH** at `BOTTOM`, cleared **LOW** on compare match.
   - **Inverting mode (`COMnx1:0 = 11`):** pin is cleared **LOW** at `BOTTOM`, set **HIGH** on compare match.
3. When `TCNTn` passes `TOP`, it immediately overflows back to `0` (`BOTTOM`) and sets the overflow flag **`TOVn`** (which can trigger an interrupt; cleared automatically on ISR entry or by writing `1` in software).

**Fast PWM frequency formula:**

$$f_{\text{PWM, Fast}} = \frac{f_{\text{clk}}}{N \times (1 + \text{TOP})}$$

Why `1 + TOP`? Because `TCNTn` visits `0, 1, 2, ..., TOP` and takes one more clock to wrap from `TOP` back to `0` (just like CTC mode in [[CMPE453 L09 - Timers and counters]]). For fixed 8-bit `TOP = 0xFF = 255`, $1 + \text{TOP} = 256$.

**Best applications (slide 12).** Because Fast PWM runs at roughly **twice** the frequency of Phase Correct PWM for the same prescaler and `TOP`, it is preferred for **DACs** (easier RC filtering), **fading LEDs**, and **power regulation** (switching regulators).

> [!info] Exact Fast PWM duty cycle and the 1-tick edge case (beyond the slides)
> In non-inverting Fast PWM, `OCnx` is HIGH during counts `0, 1, ..., OCRnx` (it clears on the next clock after matching `OCRnx`), so:
> $$D_{\text{Fast, non-inv}} = \frac{\text{OCRnx} + 1}{\text{TOP} + 1}, \qquad D_{\text{Fast, inv}} = \frac{\text{TOP} - \text{OCRnx}}{\text{TOP} + 1}$$
> A subtle consequence: setting `OCRnx = 0` in non-inverting Fast PWM still outputs a **1-tick narrow spike** ($D = 1 / 256 \approx 0.39\%$), never true 0%, whereas `OCRnx = 255` gives true $256 / 256 = 100\%$. (For quick estimates, people often approximate $D \approx \text{OCRnx} / 256$, which is within $0.4\%$.)

> [!question]- Check (slide 12): An ATmega328P runs at $f_{\text{clk}} = 16\ \text{MHz}$ with Timer0 in Fast PWM mode and prescaler $N = 64$. (a) Find $f_{\text{PWM}}$ with fixed `TOP = 0xFF` (`255`). (b) Find $f_{\text{PWM}}$ if variable `TOP = 249` is used instead. (c) Name two applications where Fast PWM is preferred over Phase Correct PWM.
> (a) $f_{\text{PWM}} = \frac{16\,000\,000}{64 \times (1 + 255)} = \frac{16\,000\,000}{64 \times 256} = \frac{16\,000\,000}{16\,384} = \mathbf{976.56\ \text{Hz}}$.
> (b) $f_{\text{PWM}} = \frac{16\,000\,000}{64 \times (1 + 249)} = \frac{16\,000\,000}{16\,000} = \mathbf{1000\ \text{Hz}}$ (exact $1\ \text{kHz}$).
> (c) Any two of: **DAC**, **fading LEDs**, and **power regulation** (all benefit from Fast PWM's higher frequency).

## 6. Phase Correct and Phase and Frequency Correct PWM (slides 13-14)
![[cmpe453_lecture_10_lecture10_p013.jpg]]
![[cmpe453_lecture_10_lecture10_p014.jpg]]

**Notes.** **Phase Correct PWM (slide 13)** uses **dual-slope** (triangle) counting: `TCNTn` counts **up** from `BOTTOM` (`0`) to `TOP` (fixed `0xFF`, `OCRnA`, or `ICR1` on Timer1), then turns around and counts **down** from `TOP` back to `BOTTOM` (`0`).

Pin transitions on compare match (`TCNTn == OCRnx`):

| Output mode | Compare match while **up-counting** | Compare match while **down-counting** |
|---|---|---|
| **Non-inverting** (`COMnx1:0 = 10`) | Clear `OCnx` **LOW** (`GND`) | Set `OCnx` **HIGH** (`VCC`) |
| **Inverting** (`COMnx1:0 = 11`) | Set `OCnx` **HIGH** (`VCC`) | Clear `OCnx` **LOW** (`GND`) |

Because `TCNTn` crosses `OCRnx` symmetrically on the way up and on the way down, every pulse is **center-aligned** (symmetric around `BOTTOM` and `TOP`). This reduces harmonic distortion and torque spikes, which is why Phase Correct PWM is **recommended for motor control** (avoiding sudden jerks/stops when changing speed).

**Phase Correct PWM frequency formula:**

$$f_{\text{PWM, Phase Correct}} = \frac{f_{\text{clk}}}{2 \times N \times \text{TOP}}$$

Notice **two differences** from Fast PWM:
1. A factor of **$2$** in the denominator (counting both up and down cuts the frequency roughly in half).
2. **No `+ 1`** on `TOP`! Counting `0 -> 1 -> ... -> TOP -> TOP-1 -> ... -> 1` (and back to `0`, which begins the next cycle) visits `BOTTOM` (`0`) and `TOP` only once each, taking exactly $2 \times \text{TOP}$ ticks. For `TOP = 255`, one full cycle is $2 \times 255 = \mathbf{510}$ ticks (not 512).

Duty cycle in Phase Correct PWM is clean with **no 1-tick spike**:
$$D_{\text{PC, non-inv}} = \frac{\text{OCRnx}}{\text{TOP}}, \qquad D_{\text{PC, inv}} = 1 - \frac{\text{OCRnx}}{\text{TOP}}$$
So `OCRnx = 0` produces true 0% (constantly LOW in non-inverting) and `OCRnx = TOP` produces true 100% (constantly HIGH).

**What is `ICR`? (slide 13).** `ICR1` (Input Capture Register on 16-bit Timer1) has a primary purpose of capturing `TCNT1`'s timestamp whenever an external edge arrives at pin `ICP1` (`PB0`, Arduino D8). When Input Capture is not needed, Timer1 lets you repurpose `ICR1` as a fixed/software-written `TOP` register for PWM, freeing **both** `OCR1A` and `OCR1B` to control duty cycles!

**Phase and Frequency Correct PWM (slide 14).**
- If `TOP` stays **constant** after PWM starts, Phase Correct and Phase and Frequency Correct behave **identically** and use the exact same frequency formula $f_{\text{PWM}} = f_{\text{clk}} / (2 \times N \times \text{TOP})$.
- **The difference when changing `TOP` on the fly:**
  - **Phase Correct** updates its double-buffered `OCRnx` register at **TOP**. If `TOP` changes mid-cycle, the rising and falling half-periods become unequal (asymmetric) for that cycle.
  - **Phase and Frequency Correct** updates its `TOP`/`OCRnx` register at **BOTTOM (`0`)**, so every single period remains symmetric even while changing frequency dynamically.
- On the ATmega328P, Phase and Frequency Correct PWM is available on **16-bit Timer1** (not on 8-bit Timer0 or Timer2).

> [!warning] Slide error
> Slide 13 has two technical errors to watch out for:
> 1. Bullet 1 appends *"An external signal arrives at the ICP1 pin (PB0, Arduino D8)"* right after the up/down counting sentence. That sentence belongs to the **ICR (Input Capture)** explanation below it; Phase Correct PWM does **not** need an external signal on `ICP1` to count down!
> 2. Bullet 4 says *"When the TCNTn register hits the TOP value (FIXED, OCRnA or ICRn) the OCFnx flag is set."* In reality, `OCFnx` is set on compare match with `OCRnx` (not at fixed `0xFF`), and the overflow flag **`TOVn`** in Phase Correct PWM is set when `TCNTn` reaches **BOTTOM (`0`)**, as shown accurately in Figure 14-7 on slide 21.
> (Also minor spelling slips: `none-inverting` on slide 13 and `Prescaller_value` on slide 14.)

> [!question]- Check (slide 13): An ATmega328P runs at $f_{\text{clk}} = 16\ \text{MHz}$ with prescaler $N = 64$ in **Phase Correct PWM** mode (`TOP = 0xFF = 255`), non-inverting. (a) Calculate $f_{\text{PWM}}$ and explain why the denominator uses `2 * 255 = 510` instead of `512`. (b) What happens to `OCnx` on compare match while up-counting versus while down-counting?
> (a) $f_{\text{PWM}} = \frac{16\,000\,000}{2 \times 64 \times 255} = \frac{16\,000\,000}{32\,640} \approx \mathbf{490.20\ \text{Hz}}$. It uses $2 \times 255 = 510$ ticks because `0` (`BOTTOM`) and `255` (`TOP`) are each visited only **once** per up-and-down cycle (`0..255` is 255 up-steps and `255..0` is 255 down-steps).
> (b) In non-inverting mode, `OCnx` is cleared **LOW** on compare match while **up-counting**, and set **HIGH** on compare match while **down-counting**.

> [!question]- Check (slide 14): Compare **Phase Correct PWM** and **Phase and Frequency Correct PWM**. (a) When do they behave identically? (b) When you change `TOP` during operation to vary the PWM frequency, at what point in the triangle wave does each mode update?
> (a) They behave identically whenever **`TOP` is not changed** after PWM starts.
> (b) **Phase Correct** updates at **TOP**, whereas **Phase and Frequency Correct** updates at **BOTTOM (`0`)**, which guarantees symmetric half-periods even when `TOP` changes.

## 7. Timer0 8-bit PWM architecture and modes (slides 15-16)
![[cmpe453_lecture_10_lecture10_p015.jpg]]
![[cmpe453_lecture_10_lecture10_p016.jpg]]

**Notes.** Slide 15 shows the internal block diagram of an 8-bit Timer/Counter's output compare stage (`Timer0`):
- Both `OCRnx` and `TCNTn` connect to the internal **Data Bus** and feed an **8-bit Comparator (`=`)**.
- Whenever `TCNTn == OCRnx`, the comparator signals `OCFnx (Int.Req.)` and triggers the **Waveform Generator**.
- The **Waveform Generator** combines that match with `top`, `bottom`, `FOCn` (Force Output Compare), `WGM` (mode), and `COMnx1:0` (output behavior) to drive the physical `OCnx` pin.
- Because `OC0A` (`PD6`) and `OC0B` (`PD5`) both run off the same counter `TCNT0`, their waveforms are **synchronized**.

**Timer0's four PWM modes (slide 16):**
1. **Fast PWM** with fixed `TOP = 0xFF` (Mode 3)
2. **Fast PWM** with variable `TOP = OCR0A` (Mode 7)
3. **Phase Correct PWM** with fixed `TOP = 0xFF` (Mode 1)
4. **Phase Correct PWM** with variable `TOP = OCR0A` (Mode 5)

Each of these four modes supports both **non-inverting** and **inverting** output polarity.

> [!warning] Watch out
> When you choose a **variable-TOP** mode on Timer0 (Mode 5 or Mode 7, where `TOP = OCR0A`), `OCR0A` is now busy controlling the **PWM frequency**. That means `OC0A` (`PD6`) can **no longer** generate a variable-duty-cycle PWM signal (it can only be disconnected or toggled at 50% duty). You must output your variable-duty PWM on **`OC0B` (`PD5`)** using `OCR0B` (with `OCR0B <= OCR0A`).

> [!question]- Check (slides 15-16): (a) Why are `OC0A` and `OC0B` guaranteed to be synchronized? (b) You configure Timer0 in Mode 7 (Fast PWM with variable `TOP = OCR0A`) so you can get an exact $10\ \text{kHz}$ frequency. Which pin (`OC0A` or `OC0B`) must you use to vary the duty cycle from 10% to 90%, and why?
> (a) Both `OC0A` and `OC0B` are driven by comparators watching the **same `TCNT0` counter**, so their cycles start and end at the exact same instants.
> (b) You must use **`OC0B` (`PD5`)** with `OCR0B`. Because `OCR0A` is being used as `TOP` to set the period/frequency, `OC0A` cannot independently vary its duty cycle.

## 8. Timer0 control and flag registers on ATmega328P (slides 17-19)
![[cmpe453_lecture_10_lecture10_p017.jpg]]
![[cmpe453_lecture_10_lecture10_p018.jpg]]
![[cmpe453_lecture_10_lecture10_p019.jpg]]

**Notes.** Unlike ATmega32's single `TCCR0`, ATmega328P splits Timer0 control into **`TCCR0A`** and **`TCCR0B`**.

**`TCCR0A` (Timer/Counter Control Register 0 A, slide 17):**

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Name | `COM0A1` | `COM0A0` | `COM0B1` | `COM0B0` | `-` | `-` | `WGM01` | `WGM00` |

Compare Output Mode bits (`COM0A1:0` for `OC0A`, `COM0B1:0` for `OC0B`, in PWM modes):

| `COM0x1` | `COM0x0` | `OC0A` behavior | `OC0B` behavior |
|---|---|---|---|
| 0 | 0 | Normal port pin, `OC0A` disabled | Normal port pin, `OC0B` disabled |
| 0 | 1 | `WGM02=0`: disconnected; `WGM02=1`: toggle `OC0A` on match | Reserved |
| 1 | 0 | **Non-inverting** (Fast: HIGH at BOTTOM, LOW on match) | **Non-inverting** (Fast: HIGH at BOTTOM, LOW on match) |
| 1 | 1 | **Inverting** (Fast: LOW at BOTTOM, HIGH on match) | **Inverting** (Fast: LOW at BOTTOM, HIGH on match) |

**`TCCR0B` (Timer/Counter Control Register 0 B, slide 18):**

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| Name | `FOC0A` | `FOC0B` | `-` | `-` | `WGM02` | `CS02` | `CS01` | `CS00` |

- **`CS02:00` (bits 2:0)** select the prescaler: `000` disabled, `001` `/1`, `010` `/8`, `011` `/64`, `100` `/256`, `101` `/1024` (plus `110`/`111` external clock on `T0`, covered in Lecture 9).
- **`WGM02` (bit 3 of `TCCR0B`)** combines with **`WGM01:0` (bits 1:0 of `TCCR0A`)** to choose the mode:

| Mode | `WGM02` (`TCCR0B`) | `WGM01` (`TCCR0A`) | `WGM00` (`TCCR0A`) | `TOP` | Operating Mode |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | `0xFF` | Normal |
| 1 | 0 | 0 | 1 | `0xFF` | **PWM, Phase Correct** |
| 2 | 0 | 1 | 0 | `OCR0A` | CTC |
| 3 | 0 | 1 | 1 | `0xFF` | **Fast PWM** |
| 4 | 1 | 0 | 0 | `-` | Reserved |
| 5 | 1 | 0 | 1 | `OCR0A` | **PWM, Phase Correct** |
| 6 | 1 | 1 | 0 | `-` | Reserved |
| 7 | 1 | 1 | 1 | `OCR0A` | **Fast PWM** |

**Other Timer0 registers (slide 19):**
- **`TIFR0`**: bit 2 = `OCF0B` (mask `0x04`), bit 1 = `OCF0A` (mask `0x02`), bit 0 = `TOV0` (mask `0x01`). Clear any flag by writing `1` to it.
- **`TCNT0`**: 8-bit running counter register (`0` to `255`).
- **`OCR0A`**, **`OCR0B`**: 8-bit compare registers for Channel A and Channel B.

> [!warning] Slide typo
> On slide 18, the mode table labels **Mode 5** (`WGM02=1, WGM01=0, WGM00=1`) as *"Fast PWM, Phase Corrected"*, which accidentally fuses two different mode names. According to the ATmega328P datasheet, Mode 5 is **PWM, Phase Correct** with variable `TOP = OCR0A` (not Fast PWM). Also note `WGM02` lives in **`TCCR0B`** while `WGM01` and `WGM00` live in **`TCCR0A`**!

> [!question]- Check (slide 17): Compute the binary and hex value of `TCCR0A` to run Timer0 in **Fast PWM (`TOP = 0xFF`)** with `OC0A` in **non-inverting** mode and `OC0B` in **inverting** mode.
> - `COM0A1:0 = 10` (bits 7:6, non-inverting)
> - `COM0B1:0 = 11` (bits 5:4, inverting)
> - Unused bits 3:2 = `00`
> - Fast PWM Mode 3 needs `WGM01:0 = 11` (bits 1:0, with `WGM02 = 0` in `TCCR0B`)
> Putting bits 7 down to 0 together: `0b10110011` = **`0xB3`**.

> [!question]- Check (slide 18): (a) Assuming `FOC0A = FOC0B = 0`, find the binary and hex value of `TCCR0B` for **Mode 7 (Fast PWM, `TOP = OCR0A`)** with prescaler **`clk / 64`**. (b) What is wrong with the Mode 5 description in the table on slide 18?
> (a) Mode 7 requires `WGM02 = 1` (bit 3). Prescaler `clk / 64` requires `CS02:00 = 011` (bits 2:0). Together: `0b00001011` = **`0x0B`**.
> (b) Slide 18 calls Mode 5 *"Fast PWM, Phase Corrected"*. Mode 5 (`WGM02:0 = 101`) is **PWM, Phase Correct** with `TOP = OCR0A` (not Fast PWM).

> [!question]- Check (slide 19): Look at `TIFR0` on slide 19. (a) What are the bit positions and hex masks of `TOV0`, `OCF0A`, and `OCF0B`? (b) How does `TIFR0` on the ATmega328P differ from `TIFR` on the ATmega32 (Lecture 9)?
> (a) `TOV0` = bit 0 (`0x01`), `OCF0A` = bit 1 (`0x02`), `OCF0B` = bit 2 (`0x04`).
> (b) On the ATmega32, all three timers shared one `TIFR` register and Timer0 had only one compare flag (`OCF0`). On the ATmega328P, Timer0 has its **own** dedicated flag register `TIFR0` with **two** compare flags (`OCF0A` and `OCF0B`).

## 9. Worked Fast PWM program on Timer0 (slide 20)
![[cmpe453_lecture_10_lecture10_p020.jpg]]

**Notes.** Slide 20 gives a complete bare-metal C program to generate Fast PWM on `OC0A` (`PD6`, Arduino Uno D6) at $16\ \text{MHz}$:

```c
// Sets up Timer0 for ~7.81 kHz Fast PWM (~50% duty) on PD6 (OC0A) @ 16 MHz
#include <avr/io.h>

int main(void) {
  DDRD   |= (1 << DDD6);                 // PD6 (OC0A) is now an output
  OCR0A   = 128;                         // ~50% duty cycle (exact: 129/256 = 50.39%)
  TCCR0A |= (1 << COM0A1);               // non-inverting mode (COM0A1:0 = 10)
  TCCR0A |= (1 << WGM01) | (1 << WGM00); // Fast PWM, Mode 3 (TOP = 0xFF)
  TCCR0B |= (1 << CS01);                 // prescaler = 8, starts Timer0

  while (1) {
    // hardware Timer0 keeps generating PWM on PD6 with 0% CPU load
  }
}
```

Remember the three bit-group rule from the box on slide 20:
- **`WGM`** (`WGM02:0`): **How** does the timer count? (Normal, CTC, Fast PWM, Phase Correct)
- **`COM`** (`COM0A1:0`, `COM0B1:0`): **What** happens to the output pins? (disconnected, non-inverting, inverting)
- **`CS`** (`CS02:00`): **How fast** does the timer count? (clock source and prescaler)

Also never forget `DDRD |= (1 << DDD6);`: even when Timer0 drives `OC0A`, the AVR data direction register must still configure `PD6` as an **output** or nothing appears on the physical pin!

> [!warning] Slide error
> The listing on slide 20 has three important details to catch:
> 1. **Actual frequency is $7812.5\ \text{Hz}$ ($\approx 7.81\ \text{kHz}$), not exact $8\ \text{kHz}$.** Check the Fast PWM formula:
>    $$f_{\text{PWM}} = \frac{16\ \text{MHz}}{8 \times (1 + 255)} = \frac{16\,000\,000}{8 \times 256} = 7812.5\ \text{Hz}$$
>    The comment rounds $7.81\ \text{kHz}$ to "8kHz". (To get **exact** $8\ \text{kHz}$ at $16\ \text{MHz}$ with prescaler 8, you would need Mode 7 with `OCR0A = 249` as `TOP` and output on `OC0B`, since $16\ \text{MHz} / (8 \times 250) = 8000\ \text{Hz}$.)
> 2. **Stray semicolon in `while (1);`** right before `{ // we have a working Fast PWM }`. Because the block is empty, the program still works as written, but if you later add code inside `{ ... }` (for instance, changing `OCR0A` to fade an LED), that block will **never execute**.
> 3. **Exact duty cycle:** with `OCR0A = 128` in non-inverting Fast PWM (`TOP = 255`), the exact duty cycle is $(128 + 1) / 256 = 129 / 256 = 50.39\%$. Writing `OCR0A = 127` gives exact $128 / 256 = 50.00\%$.

> [!question]- Check (slide 20, analysis): Inspect the C code on slide 20 (`16 MHz`, `OCR0A = 128`, `COM0A1 = 1`, `WGM01 = WGM00 = 1`, `CS01 = 1`). (a) Compute the **exact** PWM frequency and explain why the comment "8kHz" is only approximate. (b) What happens if you put `OCR0A++;` inside `{ ... }` while leaving the semicolon on `while (1);`?
> (a) Mode 3 has `TOP = 255` and `CS01 = 1` selects prescaler $N = 8$:
> $$f_{\text{PWM}} = \frac{16\,000\,000}{8 \times (1 + 255)} = \frac{16\,000\,000}{2048} = \mathbf{7812.5\ \text{Hz}}$$
> The comment "8kHz" rounds $7.8125\ \text{kHz}$ up; exact 8 kHz is impossible with fixed `TOP = 255` at $16\ \text{MHz}$.
> (b) The semicolon terminates the `while (1);` loop with an empty body, so the CPU spins there forever and `OCR0A++;` inside `{ ... }` is **unreachable and never executes**.

> [!question]- Check (slide 20, redesign): Modify the register setup on slide 20 (`16 MHz`) to generate **inverting Fast PWM (`TOP = 0xFF`)** on **`OC0B` (`PD5`)** with prescaler **`64`** and an exact **25% HIGH duty cycle**. Give the required values/lines for `DDRD`, `OCR0B`, `TCCR0A`, and `TCCR0B`, plus the resulting PWM frequency.
> - Pin direction: `DDRD |= (1 << DDD5);` (`PD5` = `OC0B`).
> - Duty cycle: In **inverting** Fast PWM, `OC0B` is LOW for `OCR0B + 1` clocks and HIGH for `255 - OCR0B` clocks. For 25% HIGH ($64 / 256$): $255 - \text{OCR0B} = 64 \implies \mathbf{\text{OCR0B} = 191}$.
> - `TCCR0A`: inverting `OC0B` (`COM0B1:0 = 11`) + Fast PWM (`WGM01:0 = 11`): `TCCR0A = (1 << COM0B1) | (1 << COM0B0) | (1 << WGM01) | (1 << WGM00);` (`0x33`).
> - `TCCR0B`: prescaler `/64` (`CS01 = 1, CS00 = 1`): `TCCR0B = (1 << CS01) | (1 << CS00);` (`0x03`).
> - Frequency: $f_{\text{PWM}} = 16\ \text{MHz} / (64 \times 256) = \mathbf{976.56\ \text{Hz}}$.

## 10. Timing diagrams: Fast PWM vs Phase Correct PWM (slide 21, L10.1)
![[cmpe453_lecture_10_lecture10_1_timing_p021.jpg]]

**Notes.** `Lecture10.1_With_TimingDiags.pdf` adds slide 21 with the two official AVR datasheet timing diagrams side by side:

**Figure 18-6: Fast PWM Mode (top left).**
- `TCNTn` traces a **sawtooth** ramp from `0` up to `TOP`, then drops immediately back to `0`.
- Look at the downward arrows at the top:
  - **`OCRnx` Interrupt Flag (`OCFnx`)** is set on each compare match (`TCNTn == OCRnx`).
  - **`OCRnx` buffer update and `TOVn` Interrupt Flag** happen together when `TCNTn` hits `TOP`/wraps to `0` (end of each period). Because `OCRnx` is double-buffered and only latched at the boundary, changing duty cycle mid-cycle never produces a glitch pulse.
- Look at periods 1 to 7:
  - `OCnx` (`COMnx1:0 = 2`, non-inverting) and $\overline{\text{OCnx}}$ (`COMnx1:0 = 3`, inverting) are **exact complements**.
  - When `OCRnx` changes from period 3 to 4 to 5 to 6, the **leading edge stays fixed** at the start of every period while only the trailing compare-match edge moves (asymmetric / edge-aligned PWM).

**Figure 14-7: Phase Correct PWM Mode (bottom right).**
- `TCNTn` traces a **triangle** wave (counts up `0 -> TOP`, then down `TOP -> 0`), so each period spans roughly **twice** as long as Fast PWM.
- Look at the three flag/update lines at the top:
  - **`OCFnx` (Interrupt Flag)** fires **twice** per period (once on the up-slope match, once on the down-slope match).
  - **`OCRnx` buffer update** happens at **`TOP`** (peak of the triangle).
  - **`TOVn` Interrupt Flag** is set at **`BOTTOM`** (valley `0` of the triangle, correcting slide 13!).
- Look at periods 1, 2, 3: when `OCRnx` changes, **both** the rising and falling edges move inward or outward by equal amounts, keeping the **center of every pulse fixed** (symmetric / center-aligned PWM).

Summary bullets on slide 21:
- `TCNT` counting up to `255` (or `TOP`) determines the **frequency**.
- `OCR` determines the **duty cycle**.
- Phase Correct produces a **symmetric** waveform (selected via `WGM`, Waveform Generation Mode).
- Phase and Frequency Correct updates frequency (`TOP`) when the count hits **BOTTOM**.
- `COM` (written `CM` on slide 21) selects non-inverting (`2`) vs inverting (`3`) waveform polarity.

> [!question]- Check (slide 21, Fast PWM diagram): Look at Figure 18-6 on slide 21. (a) At what point in the sawtooth cycle are the `OCRnx` register updated and the `TOVn` flag set? (b) How do the two output traces `COMnx1:0 = 2` and `COMnx1:0 = 3` relate to each other, and why is Fast PWM called "edge-aligned"?
> (a) Both the double-buffered `OCRnx` update and the `TOVn` interrupt flag occur at the **overflow boundary (`TOP` wrapping to `BOTTOM`)** at the end of each sawtooth ramp.
> (b) `COMnx1:0 = 2` (non-inverting) and `COMnx1:0 = 3` (inverting) are **exact logical inverses** of each other. Fast PWM is edge-aligned because one edge of every pulse is locked to `BOTTOM` while only the compare-match edge shifts when `OCRnx` changes.

> [!question]- Check (slide 21, Phase Correct diagram): Look at Figure 14-7 on slide 21. (a) Where on the triangle wave is `OCRnx` updated, and where is the `TOVn` flag set? (b) How many times per period does the compare match fire, and why does that keep every pulse symmetric?
> (a) **`OCRnx` updates at `TOP`** (peak of the triangle), while **`TOVn` is set at `BOTTOM` (`0`)** (valley of the triangle).
> (b) The compare match fires **twice** per period (once on the up-slope and once on the down-slope at the same count value), so the rising and falling edges sit equidistant from the peak/valley, keeping the pulse **center-aligned (symmetric)** even when duty cycle changes.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Duty cycle ($D$) | $D = \dfrac{T_{\text{on}}}{T_{\text{on}} + T_{\text{off}}} = \dfrac{T_{\text{on}}}{T_{\text{total}}}$, percentage $= D \times 100\%$ |
| Average output voltage | $V_{\text{out}} = D \times V_{\text{in}}$ (use fractional $D \in [0, 1]$, not percentage) |
| PWM frequency & ripple | $f_{\text{PWM}} = 1 / T_{\text{total}}$; higher $f_{\text{PWM}}$ $\implies$ shorter ripple time $\implies$ smoother filtered output |
| Software PWM frequency | $f_{\text{PWM}} \approx \dfrac{1}{N \times \text{delay}}$ (blocks CPU; real frequency is slightly lower due to instruction overhead) |
| ATmega328P PWM pins | 6 total: Timer0 `OC0A`/`OC0B` (`PD6`/D6, `PD5`/D5), Timer1 `OC1A`/`OC1B` (`PB1`/D9, `PB2`/D10), Timer2 `OC2A`/`OC2B` (`PB3`/D11, `PD3`/D3) |
| Two channels per timer | Share one `TCNTn` (same frequency, synchronized); independent `OCRnA`/`OCRnB` (independent duty cycles) |
| Fast PWM frequency | $f_{\text{PWM}} = \dfrac{f_{\text{clk}}}{N \times (1 + \text{TOP})}$ (single-slope sawtooth; `TOP = 255` $\implies 256$ ticks) |
| Fast PWM duty cycle | Non-inverting: $D = \dfrac{\text{OCRnx} + 1}{\text{TOP} + 1}$ (approx. $\text{OCRnx} / 256$); inverting: $D = \dfrac{\text{TOP} - \text{OCRnx}}{\text{TOP} + 1}$ |
| Phase Correct PWM frequency | $f_{\text{PWM}} = \dfrac{f_{\text{clk}}}{2 \times N \times \text{TOP}}$ (dual-slope triangle; `TOP = 255` $\implies 510$ ticks, no `+ 1`) |
| Phase Correct duty cycle | Non-inverting: $D = \dfrac{\text{OCRnx}}{\text{TOP}}$ (true 0% and 100%); inverting: $D = 1 - \dfrac{\text{OCRnx}}{\text{TOP}}$ |
| Phase Correct vs Phase & Freq Correct | Same if `TOP` is fixed; when `TOP` changes dynamically, Phase Correct updates at `TOP` while Phase & Freq Correct updates at `BOTTOM` |
| `TCCR0A` (ATmega328P) | `COM0A1 COM0A0 COM0B1 COM0B0 - - WGM01 WGM00` (`COM = 10` non-inverting, `11` inverting) |
| `TCCR0B` (ATmega328P) | `FOC0A FOC0B - - WGM02 CS02 CS01 CS00` (Mode 1/5 Phase Correct, Mode 3/7 Fast PWM) |
| `TIFR0` (ATmega328P) | Bit 2 `OCF0B` (`0x04`), bit 1 `OCF0A` (`0x02`), bit 0 `TOV0` (`0x01`); write 1 to clear |
| Fast vs Phase Correct timing | Fast: `OCR` update & `TOV` at TOP/wrap, edge-aligned. Phase Correct: `OCR` update at TOP, `TOV` at BOTTOM, center-aligned |

## Check yourself
> [!question]- 1. Your Arduino Uno ($f_{\text{clk}} = 16\ \text{MHz}$) runs Timer0 with prescaler $N = 256$ and fixed `TOP = 0xFF` (`255`). Compute the exact PWM frequency in (a) Fast PWM mode and (b) Phase Correct PWM mode. Why is the ratio $510 / 256$ rather than exactly $2$?
> (a) Fast PWM: $f = \frac{16\,000\,000}{256 \times 256} = \frac{16\,000\,000}{65\,536} \approx \mathbf{244.14\ \text{Hz}}$.
> (b) Phase Correct PWM: $f = \frac{16\,000\,000}{2 \times 256 \times 255} = \frac{16\,000\,000}{130\,560} \approx \mathbf{122.55\ \text{Hz}}$.
> Fast PWM takes $255 + 1 = 256$ ticks per cycle, while Phase Correct takes $2 \times 255 = 510$ ticks (not 512) because `0` and `255` are each visited once per up-down cycle.

> [!question]- 2. You want an **exact $10\ \text{kHz}$** non-inverting Fast PWM signal with **30% duty cycle** from Timer0 on an ATmega328P ($16\ \text{MHz}$) using prescaler **`8`**. (a) Which Timer0 mode (`0` to `7`) do you need? (b) What value goes into `OCR0A` (`TOP`)? (c) Which pin outputs the PWM signal, and what value goes into `OCR0B`?
> (a) Fixed `TOP = 255` gives $7812.5\ \text{Hz}$, not $10\ \text{kHz}$, so you need **Mode 7** (Fast PWM with variable `TOP = OCR0A`: `WGM02:0 = 111`).
> (b) From $f = f_{\text{clk}} / [N \times (1 + \text{TOP})]$: $1 + \text{TOP} = 16\,000\,000 / (8 \times 10\,000) = 200 \implies \mathbf{\text{OCR0A} = 199}$.
> (c) Output must be on **`OC0B` (`PD5`)** because `OCR0A` is occupied as `TOP`. For 30% duty cycle of 200 ticks ($0.30 \times 200 = 60$ HIGH ticks): $\text{OCR0B} + 1 = 60 \implies \mathbf{\text{OCR0B} = 59}$.

> [!question]- 3. A student configures Timer0 in non-inverting Fast PWM (Mode 3) with `OCR0A = 0`, expecting a completely dark LED (`0 V`), but notices the LED still glows very dimly in a dark room. Why does this happen, and which PWM mode fixes it without disconnecting the pin?
> In non-inverting Fast PWM, `OC0A` is set HIGH at `BOTTOM` and cleared on the next clock after `TCNT0 == 0`, producing a **1-tick glitch pulse** ($D = 1 / 256 \approx 0.39\%$, average $\approx 19.5\ \text{mV}$). Switching to **Phase Correct PWM** fixes it cleanly because $D = \text{OCR0A} / 255 = 0 / 255 = 0\%$ with no glitch pulse (or in Fast PWM, disable `COM0A1:0 = 00` when duty is 0).

> [!question]- 4. You need to drive **two** servo/LED channels from Timer0 simultaneously: Channel A at $20\%$ duty and Channel B at $80\%$ duty, both at $\approx 977\ \text{Hz}$ ($16\ \text{MHz}$, non-inverting Fast PWM, `TOP = 0xFF`). Write the exact register values for `DDRD` bits, `TCCR0A`, `TCCR0B`, `OCR0A`, and `OCR0B`.
> - `DDRD |= (1 << DDD6) | (1 << DDD5);` (`OC0A` and `OC0B` as outputs).
> - Prescaler for $\approx 977\ \text{Hz}$: $N = 64$ ($16\ \text{MHz} / (64 \times 256) = 976.56\ \text{Hz}$) $\implies$ `TCCR0B = 0x03;` (`CS01 = 1, CS00 = 1`).
> - `TCCR0A`: both channels non-inverting (`COM0A1 = 1`, `COM0B1 = 1`) + Fast PWM (`WGM01 = 1, WGM00 = 1`) $\implies$ `0b10100011` = **`0xA3`**.
> - `OCR0A` for 20%: $0.20 \times 256 - 1 \approx \mathbf{50}$ (`51 / 256 = 19.92%`).
> - `OCR0B` for 80%: $0.80 \times 256 - 1 \approx \mathbf{204}$ (`205 / 256 = 80.08%`).

> [!question]- 5. A student writes the code from slide 20 on an Arduino Uno, forgets `DDRD |= (1 << DDD6);`, and measures `PD6` with an oscilloscope. What appears on the pin, even though `TCCR0A`, `TCCR0B`, and `OCR0A` are all set correctly?
> **No PWM output appears** (the pin stays floating / high-impedance input, because `DDRD` defaults to `0` after reset). On the AVR, enabling `COM0A1:0` connects the Waveform Generator to the port output driver, but the pin's `DDR` bit must still be set to `1` to enable the output buffer.

> [!question]- 6. Why do motor-control engineers prefer Phase Correct (or Phase and Frequency Correct) PWM over Fast PWM, while LED-dimming and switching-regulator circuits typically prefer Fast PWM?
> - **Motors:** Phase Correct PWM keeps every pulse **center-aligned (symmetric)** as duty cycle changes, reducing current ripple, harmonic distortion, and sudden torque jerks (and Phase & Frequency Correct keeps symmetry even if frequency changes).
> - **LEDs / DACs / power regulators:** Fast PWM runs at roughly **twice the frequency** for the same prescaler and resolution, making switching ripple smaller and easier to filter out.

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L09 - Timers and counters]]
- Next: [[CMPE453 L11 - ARM Cortex and STM32F4]]
- Bitwise operations (`|=`, `1 << n`): [[CMPE453 L03.2 - Bitwise operations]]
- Interrupts (`TOVn`, `OCFnx`): [[CMPE453 L08 - Interrupt handling]]
- Original slides (PDF): [Lecture10.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_10/Lecture10.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_10/Lecture10.pdf`
- Slides with timing diagrams (PDF): [Lecture10.1_With_TimingDiags.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_10/Lecture10.1_With_TimingDiags.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_10/Lecture10.1_With_TimingDiags.pdf`
- Quiz: [[CMPE453 L10 - Pulse width modulation - quiz]]

Slides not embedded: 1 (title).
