---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L10 - Pulse width modulation
type: quiz
questions: 19
---

# CMPE453 L10 - Pulse width modulation - quiz

Lesson note: [[CMPE453 L10 - Pulse width modulation]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. Motivation and theory of PWM (slides 2-4)

### Q1 (slides 2-3)

A 5 V AVR pin outputs a PWM signal that stays HIGH for $3\ \text{ms}$ and LOW for $7\ \text{ms}$ each cycle. Compute (a) total period $T_{\text{total}}$, (b) PWM frequency $f_{\text{PWM}}$, (c) fractional duty cycle $D$, and (d) average output voltage $V_{\text{out}}$.

> [!success]- Answer
> - **(a)–(b) Period & frequency:** $T_{\text{total}} = T_{\text{on}} + T_{\text{off}} = 3\ \text{ms} + 7\ \text{ms} = \mathbf{10\ \text{ms}} \implies f_{\text{PWM}} = 1 / 0.010\ \text{s} = \mathbf{100\ \text{Hz}}$.
> - **(c) Fractional duty cycle:** $D = T_{\text{on}} / T_{\text{total}} = 3 / 10 = \mathbf{0.30}$ ($30\%$, never $T_{\text{on}} / T_{\text{off}}$).
> - **(d) Average voltage:** $V_{\text{out}} = D \times V_{\text{in}} = 0.30 \times 5\ \text{V} = \mathbf{1.5\ \text{V}}$ (plug fractional $D$, never percentage `30`).

### Q2 (slide 4)

![[cmpe453_lecture_10_lecture10_p004.jpg]]

A 5 V PWM waveform has a fixed period $T_{\text{total}} = 200\ \mu\text{s}$. Fill in the blanks for $(T_{\text{on}}, T_{\text{off}}, V_{\text{out}})$ at (a) 25% duty cycle: `(___, ___, ___)` and (b) 75% duty cycle: `(___, ___, ___)`.

> [!success]- Answer
> - **(a) 25% duty ($D = 0.25$):** $T_{\text{on}} = 0.25 \times 200 = \mathbf{50\ \mu\text{s}}$, $T_{\text{off}} = 200 - 50 = \mathbf{150\ \mu\text{s}}$, $V_{\text{out}} = 0.25 \times 5\ \text{V} = \mathbf{1.25\ \text{V}}$.
> - **(b) 75% duty ($D = 0.75$):** $T_{\text{on}} = 0.75 \times 200 = \mathbf{150\ \mu\text{s}}$, $T_{\text{off}} = 200 - 150 = \mathbf{50\ \mu\text{s}}$, $V_{\text{out}} = 0.75 \times 5\ \text{V} = \mathbf{3.75\ \text{V}}$.

## 2. PWM frequency and output smoothness (slides 5-6)

### Q3 (slide 5)

![[cmpe453_lecture_10_lecture10_p005.jpg]]

A 5 V PWM signal runs at $f_{\text{PWM}} = 25\ \text{kHz}$ with $T_{\text{on}} = 12\ \mu\text{s}$. (a) Compute $T_{\text{total}}$, duty cycle $D$, and mean output voltage $V_{\text{mean}}$. (b) State what happens to $V_{\text{mean}}$ and output smoothness if $f_{\text{PWM}}$ doubles to $50\ \text{kHz}$ at the same $D$.

> [!success]- Answer
> - **(a) Period, duty & mean:** $T_{\text{total}} = 1 / 25\,000\ \text{Hz} = \mathbf{40\ \mu\text{s}}$; $D = 12 / 40 = \mathbf{0.30}$ ($30\%$); $V_{\text{mean}} = 0.30 \times 5\ \text{V} = \mathbf{1.5\ \text{V}}$.
> - **(b) Doubling $f_{\text{PWM}}$ to $50\ \text{kHz}$:** $V_{\text{mean}}$ stays unchanged at **$1.5\ \text{V}$**, while the ripple period halves ($40\ \mu\text{s} \to \mathbf{20\ \mu\text{s}}$), **increasing** filtered output smoothness.

### Q4 (slide 6)

![[cmpe453_lecture_10_lecture10_p006.jpg]]

Using Figure 10-1 (filtered PWM sine wave), fill in the blanks: the PWM pulses are widest at the sine wave's `_____` and narrowest at its `_____`; if $f_{\text{PWM}}$ is quadrupled ($4\times$), the ripple period becomes `_____` as long.

> [!success]- Answer
> - **Pulse width vs amplitude:** Pulses are widest (highest $D$) at the sine wave **peak** and narrowest (lowest $D$) at the **trough**.
> - **Ripple period scaling:** Because $T_{\text{ripple}} = 1 / f_{\text{PWM}}$, quadrupling $f_{\text{PWM}}$ cuts $T_{\text{ripple}}$ to **$1/4$** as long, shrinking filtered ripple amplitude.

## 3. Software PWM: LED brightening and dimming (slides 7-8)

### Q5 (slide 7)

![[cmpe453_lecture_10_lecture10_p007.jpg]]

Examine `pwmAllPins(uint8_t brightness)` on slide 7. (a) Trace `pwmAllPins(255)` to find how many iterations stay HIGH. (b) State the main architectural drawback of software PWM compared with hardware timer PWM.

> [!success]- Answer
> - **(a) Trace `pwmAllPins(255)`:** Loop index `i` spans `0..254`, so `if (i >= 255)` is **never true** — `LED_PORT` stays `0xff` for all **255 iterations** (**100% duty cycle**).
> - **(b) Architectural drawback:** Busy-waiting in `_delay_us()` pins the CPU at 100% during every PWM period (and interrupts stretch the delays, causing jitter), whereas hardware timer PWM runs autonomously with zero CPU load.

### Q6 (slide 8)

![[cmpe453_lecture_10_lecture10_p008.jpg]]

In the 255-step software PWM routine, `LED_DELAY` is reduced from `20` $\mu\text{s}$ to `10` $\mu\text{s}$ and you call `pwmAllPins(51)`. Compute (a) ideal period $T$, ideal $f_{\text{PWM}}$, and duty cycle $D$, and (b) state whether the true measured frequency is slightly higher or lower than ideal (and why).

> [!success]- Answer
> - **(a) Ideal values:** $T \approx 255 \times 10\ \mu\text{s} = \mathbf{2.55\ \text{ms}} \implies f_{\text{PWM}} \approx 1 / 0.00255\ \text{s} = \mathbf{392.2\ \text{Hz}}$; $D = 51 / 255 = \mathbf{20.0\%}$.
> - **(b) Measured frequency:** Slightly **lower** than $392.2\ \text{Hz}$, because loop increments, comparisons, branches, and port writes add extra CPU cycles to every iteration, lengthening $T$.

## 4. Hardware PWM on the ATmega328P (slides 9-11)

### Q7 (slide 9)

![[cmpe453_lecture_10_lecture10_p009.jpg]]

State the total number of hardware PWM pins on the `ATmega328P` (Arduino Uno) and complete the AVR port-pin mapping: `OC0A = _____`, `OC0B = _____`, `OC1A = _____`, `OC1B = _____`, `OC2A = _____`, `OC2B = _____`.

> [!success]- Answer
> - **Total hardware PWM pins:** **6** (two compare channels per timer across Timer0, Timer1, and Timer2).
> - **Pin map:** `OC0A` = **`PD6`** (D6), `OC0B` = **`PD5`** (D5), `OC1A` = **`PB1`** (D9), `OC1B` = **`PB2`** (D10), `OC2A` = **`PB3`** (D11), `OC2B` = **`PD3`** (D3).

### Q8 (slides 10-11)

![[cmpe453_lecture_10_lecture10_p010.jpg]]

Timer2 drives `OC2A` (`OCR2A = 100`) and `OC2B` (`OCR2B = 200`) in non-inverting Fast PWM (`TOP = 255`). (a) Explain whether `OC2A` and `OC2B` can have different frequencies. (b) Compute the exact duty cycles of `OC2A` and `OC2B`.

> [!success]- Answer
> - **(a) Shared frequency:** **No** — both channels compare against the single shared counter **`TCNT2`**, so they are phase-synchronized at the exact same frequency and only have independent duty cycles.
> - **(b) Exact non-inverting Fast PWM duty cycles ($D = (\text{OCR2x} + 1) / 256$):** `OC2A` $= (100 + 1) / 256 = \mathbf{39.45\%}$; `OC2B` $= (200 + 1) / 256 = \mathbf{78.52\%}$.

## 5. Fast PWM mode (slide 12)

### Q9 (slide 12)

![[cmpe453_lecture_10_lecture10_p012.jpg]]

An `ATmega328P` ($f_{\text{clk}} = 16\ \text{MHz}$) runs Timer0 in **Fast PWM** with prescaler $N = 64$. Derive $f_{\text{PWM}}$ for (a) fixed `TOP = 0xFF` (`255`) and (b) variable `TOP = 249`.

> [!success]- Answer
> - **Fast PWM formula:** $f_{\text{PWM, Fast}} = f_{\text{clk}} / [N \times (1 + \text{TOP})]$ (the `+ 1` accounts for the wrap tick `TOP -> 0`).
> - **(a) Fixed `TOP = 255` (`256` ticks):** $f_{\text{PWM}} = 16\,000\,000 / (64 \times 256) = \mathbf{976.56\ \text{Hz}}$.
> - **(b) Variable `TOP = 249` (`250` ticks):** $f_{\text{PWM}} = 16\,000\,000 / (64 \times 250) = \mathbf{1000\ \text{Hz}}$ (exact $1\ \text{kHz}$).

## 6. Phase Correct and Phase and Frequency Correct PWM (slides 13-14)

### Q10 (slide 13)

![[cmpe453_lecture_10_lecture10_p013.jpg]]

An `ATmega328P` ($f_{\text{clk}} = 16\ \text{MHz}$) runs non-inverting **Phase Correct PWM** with $N = 64$ and `TOP = 255`. (a) Compute $f_{\text{PWM}}$ and explain why one period is `510` ticks instead of `512`. (b) State what `OCnx` transitions to on up-counting compare match versus down-counting compare match.

> [!success]- Answer
> - **(a) Frequency & tick count:** $f_{\text{PWM, PC}} = f_{\text{clk}} / (2 \times N \times \text{TOP}) = 16\,000\,000 / (2 \times 64 \times 255) = \mathbf{490.20\ \text{Hz}}$. `TCNTn` visits `0` and `255` only once per up-down triangle ($255 + 255 = \mathbf{510}$ ticks, no `+ 1`).
> - **(b) Non-inverting output transitions:** Clears `OCnx` **LOW** on compare match while **up-counting**, and sets `OCnx` **HIGH** on compare match while **down-counting** (producing center-aligned pulses).

### Q11 (slide 14)

![[cmpe453_lecture_10_lecture10_p014.jpg]]

State under what exact condition **Phase and Frequency Correct PWM** differs from **Phase Correct PWM**, and specify where on the triangle wave each mode latches a newly written `TOP` value.

> [!success]- Answer
> - **When they differ:** They are identical whenever `TOP` stays fixed ($f = f_{\text{clk}} / (2 N \cdot \text{TOP})$), and differ **only when `TOP` is changed dynamically** during operation (Timer1 on `ATmega328P`).
> - **Latch points:** **Phase Correct** updates at **`TOP`** (causing one asymmetric cycle), whereas **Phase & Frequency Correct** updates at **`BOTTOM` (`0`)** so every half-period remains symmetric.

## 7. Timer0 8-bit PWM architecture and modes (slides 15-16)

### Q12 (slides 15-16)

![[cmpe453_lecture_10_lecture10_p016.jpg]]

You put Timer0 into **Mode 7** (Fast PWM, variable `TOP = OCR0A`) to generate an exact custom frequency. Specify which output pin (`OC0A` or `OC0B`) must carry a variable 10%–90% duty cycle, which register controls that duty cycle, and why the other pin cannot do so.

> [!success]- Answer
> - **Output pin & register:** Use **`OC0B` (`PD5`)**, varying its duty cycle via **`OCR0B`** (`0 <= OCR0B <= OCR0A`).
> - **Why not `OC0A`:** In Mode 7 (and Mode 5), **`OCR0A`** is dedicated to defining **`TOP`** (the PWM period/frequency), so `OC0A` (`PD6`) cannot simultaneously hold an independent duty-cycle threshold.

## 8. Timer0 control and flag registers on ATmega328P (slides 17-19)

### Q13 (slide 17)

![[cmpe453_lecture_10_lecture10_p017.jpg]]

Using `TCCR0A = [COM0A1(7) COM0A0(6) COM0B1(5) COM0B0(4) -(3) -(2) WGM01(1) WGM00(0)]`, derive the binary and hex value of `TCCR0A` for **Fast PWM Mode 3 (`TOP = 0xFF`)** with `OC0A` **non-inverting** and `OC0B` **inverting**.

> [!success]- Answer
> - **Bit fields:** `COM0A1:0 (7:6) = 10` (non-inverting), `COM0B1:0 (5:4) = 11` (inverting), bits `3:2 = 00`, `WGM01:0 (1:0) = 11` (Mode 3 Fast PWM).
> - **Binary $\to$ hex:** `0b1011_0011` (`1011 = B`, `0011 = 3`) = **`0xB3`**.

### Q14 (slide 18)

![[cmpe453_lecture_10_lecture10_p018.jpg]]

Using `TCCR0B = [FOC0A(7) FOC0B(6) -(5) -(4) WGM02(3) CS02:00(2:0)]` (`FOC0A = FOC0B = 0`): (a) derive `TCCR0B` in binary and hex for **Mode 7 (`Fast PWM, TOP = OCR0A`)** with prescaler **`clk / 64`**; (b) state the true ATmega328P datasheet name for Mode 5 (`WGM02:0 = 101`), correcting slide 18's typo.

> [!success]- Answer
> - **(a) `TCCR0B` derivation:** `[7:4] = 0000`, `WGM02 (b3) = 1` (Mode 7: `WGM02:0 = 111`), `CS02:00 (b2:0) = 011` (`clk / 64`) $\implies$ `0b0000_1011` = **`0x0B`**.
> - **(b) Mode 5 correction:** `WGM02:0 = 101` is **PWM, Phase Correct (`TOP = OCR0A`)** (slide 18 misprinted *"Fast PWM, Phase Corrected"*).

### Q15 (slide 19)

![[cmpe453_lecture_10_lecture10_p019.jpg]]

For `ATmega328P`'s `TIFR0` register: (a) give the bit positions and hex masks of `TOV0`, `OCF0A`, and `OCF0B`, and contrast `TIFR0` with ATmega32's `TIFR`; (b) write the exact C statement to clear `OCF0B` safely without an ISR and explain why using `|=` is a hardware bug.

> [!success]- Answer
> - **(a) Bit masks & difference:** `TOV0` (b0) = **`0x01`**, `OCF0A` (b1) = **`0x02`**, `OCF0B` (b2) = **`0x04`**. Unlike ATmega32's single shared `TIFR` (with only `OCF0`), `ATmega328P` gives Timer0 its own `TIFR0` with dual compare channels `A` and `B`.
> - **(b) Safe W1C clear:** Write **`TIFR0 = (1 << OCF0B);`** (`0x04`). Because `TIFR0` is a **write-1-to-clear (W1C)** register, read-modify-write `|=` reads other already-set flags (`TOV0`, `OCF0A`) as `1` and writes `1` back to them, **accidentally clearing them**.

## 9. Worked Fast PWM program on Timer0 (slide 20)

### Q16 (slide 20)

![[cmpe453_lecture_10_lecture10_p020.jpg]]

In slide 20's C program ($f_{\text{clk}} = 16\ \text{MHz}$, Mode 3 Fast PWM `TOP = 0xFF`, prescaler `/8`, `OCR0A = 128`): (a) compute the **exact** PWM frequency and exact duty cycle (correcting the slide's rounded "8 kHz" / "50%" comments); (b) explain what goes wrong if you insert `OCR0A++;` inside `{ ... }` while leaving the semicolon on `while (1);`.

> [!success]- Answer
> - **(a) Exact frequency & duty:** $f_{\text{PWM}} = 16\,000\,000 / (8 \times 256) = \mathbf{7812.5\ \text{Hz}}$ (not exact $8\ \text{kHz}$); non-inverting duty cycle $= (128 + 1) / 256 = \mathbf{50.39\%}$ (exact $50\%$ needs `OCR0A = 127`).
> - **(b) Stray semicolon bug:** `while (1);` terminates the loop on an empty statement, so the CPU spins forever before `{ ... }` and **`OCR0A++` is unreachable and never executes**.

### Q17 (slide 20)

Reconfigure slide 20's setup ($16\ \text{MHz}$) to output **inverting Fast PWM (`TOP = 0xFF`)** on **`OC0B` (`PD5`)** with prescaler **`/64`** and an exact **25% HIGH** duty cycle. Derive `DDRD`, `OCR0B`, `TCCR0A` (hex), `TCCR0B` (hex), and $f_{\text{PWM}}$.

> [!success]- Answer
> - **Pin direction & `OCR0B`:** `DDRD |= (1 << DDD5);` (`OC0B = PD5`). In inverting Fast PWM, $D_{\text{inv}} = (255 - \text{OCR0B}) / 256 = 0.25 = 64 / 256 \implies$ **`OCR0B = 191`** (`0xBF`).
> - **`TCCR0A` & `TCCR0B`:** `COM0A1:0 = 00`, `COM0B1:0 = 11` (inverting), `WGM01:0 = 11` (Mode 3) $\implies$ **`TCCR0A = 0x33`** (`0b0011_0011`); `WGM02 = 0`, `CS02:00 = 011` (`/64`) $\implies$ **`TCCR0B = 0x03`** (`0b0000_0011`).
> - **PWM frequency:** $f_{\text{PWM}} = 16\,000\,000 / (64 \times 256) = \mathbf{976.56\ \text{Hz}}$.

## 10. Timing diagrams: Fast PWM vs Phase Correct PWM (slide 21, L10.1)

### Q18 (slide 21, Fast PWM)

![[cmpe453_lecture_10_lecture10_1_timing_p021.jpg]]

From **Figure 18-6 (Fast PWM Timing Diagram)**, fill in the blanks: the double-buffered `OCRnx` register updates at `_____`, the `TOVn` overflow flag sets at `_____`, `OCFnx` fires `___` time(s) per period, and the waveform for `COMnx1:0 = 3` (inverting) is the exact `_____` of `COMnx1:0 = 2` (non-inverting).

> [!success]- Answer
> - **Update & overflow timing:** Both double-buffered **`OCRnx` update** and **`TOVn` flag set** occur together at the **`TOP`/overflow wrap to `BOTTOM`** (preventing mid-cycle glitches).
> - **Compare matches & polarity:** `OCFnx` fires **1** time per sawtooth period (edge-aligned), and `COMnx1:0 = 3` ($\overline{\text{OCnx}}$) is the exact **logical complement** of `COMnx1:0 = 2` (`OCnx`).

### Q19 (slide 21, Phase Correct PWM)

![[cmpe453_lecture_10_lecture10_1_timing_p021.jpg]]

From **Figure 14-7 (Phase Correct PWM Timing Diagram)**, specify (a) where `OCRnx` updates, (b) where `TOVn` sets, (c) how many compare matches occur per period, and (d) why pulses stay center-aligned when duty cycle changes.

> [!success]- Answer
> - **(a)–(b) Key events on the triangle wave:** **`OCRnx` updates at `TOP`** (peaks), whereas **`TOVn` sets at `BOTTOM` (`0`)** (valleys).
> - **(c)–(d) Symmetry:** `TCNTn` ramps up and down at identical slopes, so `TCNTn == OCRnx` triggers **2 compare matches per period** at symmetric distances around each peak/valley, keeping every pulse **center-aligned**.
