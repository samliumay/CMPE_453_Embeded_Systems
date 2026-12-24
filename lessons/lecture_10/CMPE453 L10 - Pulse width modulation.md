---
course: CMPE 453 Embedded Systems
lecture: 10
title: "Pulse width modulation: software PWM and ATmega328P Timer0 PWM"
tags: [cmpe453, lecture]
slides: lectures/lecture_10/Lecture10.pdf
---
# CMPE 453 · Lecture 10 · Pulse width modulation

> [!summary] In short
> - **PWM** toggles a binary AVR pin (`0 V` / `5 V`) rapidly so loads see a time-averaged voltage $V_{\text{out}} = D \times V_{\text{in}}$, where $D = T_{\text{on}} / (T_{\text{on}} + T_{\text{off}})$. Higher $f_{\text{PWM}} = 1 / T_{\text{total}}$ shrinks ripple period for smoother filtering.
> - **Software PWM** (`_delay_us()` loop) works on any pin but blocks the CPU and drifts from loop overhead; **hardware PWM** runs autonomously in AVR timers with zero CPU load.
> - The **ATmega328P** (Arduino Uno) provides **6 hardware PWM pins** (two per timer: `OC0A/B`, `OC1A/B`, `OC2A/B`). Paired channels share `TCNTn` (**same frequency**) with independent `OCRnA`/`OCRnB` (**independent duty cycles**).
> - **Fast PWM** (single-slope sawtooth): $f_{\text{PWM}} = f_{\text{clk}} / [N \times (1 + \text{TOP})]$ — highest frequency (LEDs, DACs, power). **Phase Correct PWM** (dual-slope triangle): $f_{\text{PWM}} = f_{\text{clk}} / (2 \times N \times \text{TOP})$ — center-aligned symmetry (motors). **Phase & Frequency Correct** (Timer1) updates at `BOTTOM` instead of `TOP`.
> - Timer0 splits control across `TCCR0A` (`COM0A/B`, `WGM01:0`) and `TCCR0B` (`WGM02`, `CS02:00`), with flags in `TIFR0`. Includes slide 21 timing diagrams from `Lecture10.1_With_TimingDiags.pdf`.

> [!tip] Paired Lab Connection
> **Lab 6** (**PWM in STM32**, `CMPE453_Lab06_PWM_Section02.pdf`) transfers these exact hardware PWM concepts — prescaler, `TOP` (`ARR`), compare threshold (`CCR`), frequency, and duty-cycle scaling — from ATmega328P Timer0 directly onto the `STM32F407G-DISC1` (`TIM4` driving the Port D LEDs `PD12`–`PD15` introduced in [[CMPE453 L11 - ARM Cortex and STM32F4]] and [[CMPE453 L12 - ARM GPIO]]).

## 1. Motivation and theory of PWM (slides 2-4)

### Slide 2 · Why PWM for binary digital pins
![[cmpe453_lecture_10_lecture10_p002.jpg]]

- AVR digital pins only output `LOW` (`0 V`) or `HIGH` (`5 V`); PWM emulates intermediate analog levels (LED brightness, DC motor speed, audio volume) without a dedicated DAC.
- Physical inertia—human vision above ~60 Hz, motor rotor inertia, or an RC filter—averages rapid switches into a steady effective output.

> [!question]- Check (slide 2): Why can a binary 0 V / 5 V AVR pin smoothly dim an LED or run a DC motor at half speed without an external DAC?
> - **Physical low-pass averaging:** Switching the pin faster than the load can mechanically or visually respond (human eye persistence $>60\ \text{Hz}$, motor rotor inertia, or an RC filter) smooths the binary square wave into an effective DC level.
> - **Linear voltage control:** The load integrates the pulses over each cycle, experiencing an average voltage $V_{\text{out}} = D \times 5\ \text{V}$ proportional to the ON fraction $D$.

### Slide 3 · Duty cycle and average voltage
![[cmpe453_lecture_10_lecture10_p003.jpg]]

- PWM switches the pin between `0 V` and $V_{\text{in}}$ (`5 V`) faster than the load can follow, delivering a **time-averaged DC voltage** over each period $T_{\text{total}} = T_{\text{on}} + T_{\text{off}}$.
- Fractional **duty cycle** is $D = T_{\text{on}} / (T_{\text{on}} + T_{\text{off}}) = T_{\text{on}} / T_{\text{total}} \in [0, 1]$ ($100D\%$ as a percentage).
- Average output scales linearly: **$V_{\text{out}} = D \times V_{\text{in}}$** (`0 V` at $D = 0$ up to $V_{\text{in}}$ at $D = 1$).

> [!warning] Watch out
> Slide 3 defines `Duty_Cycle = [ON_time / (ON_time + OFF_time)] * 100` (a **percentage**, e.g. `40`) and then writes `Output_Voltage = Duty_Cycle * Input_Voltage`. Always plug the **fractional** $D \in [0, 1]$ into $V_{\text{out}} = D \times V_{\text{in}}$ (e.g. $0.40 \times 5\ \text{V} = 2.0\ \text{V}$, never $40 \times 5 = 200\ \text{V}$).

> [!question]- Check (slide 3): A 5 V PWM signal stays HIGH for $3\ \text{ms}$ and LOW for $7\ \text{ms}$ each cycle. Compute $T_{\text{total}}$, $f_{\text{PWM}}$, fractional $D$, and $V_{\text{out}}$.
> - **Period & frequency:** $T_{\text{total}} = T_{\text{on}} + T_{\text{off}} = 3\ \text{ms} + 7\ \text{ms} = \mathbf{10\ \text{ms}} \implies f_{\text{PWM}} = 1 / 0.010\ \text{s} = \mathbf{100\ \text{Hz}}$.
> - **Fractional duty cycle:** $D = T_{\text{on}} / T_{\text{total}} = 3\ \text{ms} / 10\ \text{ms} = \mathbf{0.30}$ ($30\%$).
> - **Average output voltage:** $V_{\text{out}} = D \times V_{\text{in}} = 0.30 \times 5\ \text{V} = \mathbf{1.5\ \text{V}}$ (always use fractional $D$, never percentage `30`).

### Slide 4 · Fixed period, varying pulse width
![[cmpe453_lecture_10_lecture10_p004.jpg]]

- All three oscilloscope traces share the **same fixed period** $T_{\text{total}}$ (constant PWM frequency); only the HIGH pulse width $T_{\text{on}}$ changes while $T_{\text{off}} = T_{\text{total}} - T_{\text{on}}$ adjusts in complement.
- Because $V_{\text{out}} = D \times V_{\text{in}}$ scales linearly with pulse width on a 5 V pin, $25\%$ duty delivers **$1.25\ \text{V}$**, $50\%$ delivers **$2.50\ \text{V}$**, and $75\%$ delivers **$3.75\ \text{V}$**.

> [!question]- Check (slide 4): For a 5 V PWM signal with fixed period $T_{\text{total}} = 200\ \mu\text{s}$, fill in $(T_{\text{on}}, T_{\text{off}}, V_{\text{out}})$ at 25% and 75% duty cycle.
> - **25%:** $T_{\text{on}} = \mathbf{50\ \mu\text{s}}$, $T_{\text{off}} = \mathbf{150\ \mu\text{s}}$, $V_{\text{out}} = \mathbf{1.25\ \text{V}}$.
> - **75%:** $T_{\text{on}} = \mathbf{150\ \mu\text{s}}$, $T_{\text{off}} = \mathbf{50\ \mu\text{s}}$, $V_{\text{out}} = \mathbf{3.75\ \text{V}}$.

## 2. PWM frequency and output smoothness (slides 5-6)

### Slide 5 · Frequency vs duty cycle example
![[cmpe453_lecture_10_lecture10_p005.jpg]]

- **Duty cycle** controls the DC mean ($0.40 \times 5\ \text{V} = 2\ \text{V}$); **frequency** ($f_{\text{PWM}} = 1 / 100\ \mu\text{s} = 10\ \text{kHz}$) sets how tightly pulses pack in time.
- Practical targets: $>100\text{–}200\ \text{Hz}$ avoids visible LED flicker, and $>20\ \text{kHz}$ keeps motor/audio switching above human hearing.

> [!question]- Check (slide 5): A 5 V PWM signal runs at $f_{\text{PWM}} = 25\ \text{kHz}$ with $T_{\text{on}} = 12\ \mu\text{s}$. Find $T_{\text{total}}$, $D$, $V_{\text{mean}}$, and the effect of doubling $f_{\text{PWM}}$ to $50\ \text{kHz}$ at the same $D$.
> - **Period & duty cycle:** $T_{\text{total}} = 1 / 25\,000\ \text{Hz} = \mathbf{40\ \mu\text{s}}$; $D = T_{\text{on}} / T_{\text{total}} = 12 / 40 = \mathbf{0.30}$ (**$30\%$**).
> - **Mean voltage:** $V_{\text{mean}} = D \times V_{\text{in}} = 0.30 \times 5\ \text{V} = \mathbf{1.5\ \text{V}}$.
> - **Doubling $f_{\text{PWM}}$ to $50\ \text{kHz}$ (same $D$):** $V_{\text{mean}}$ stays **$1.5\ \text{V}$**, while the ripple period halves from $40\ \mu\text{s}$ to **$20\ \mu\text{s}$**, producing a smoother filtered output.

### Slide 6 · Low-pass filtering and ripple time
![[cmpe453_lecture_10_lecture10_p006.jpg]]

- Varying duty cycle slowly over time lets an RC low-pass filter reconstruct an analog waveform (sine wave on bottom trace), leaving small switching ripples at period $T_{\text{ripple}} = 1 / f_{\text{PWM}}$.
- Because $T_{\text{ripple}} \propto 1 / f_{\text{PWM}}$, raising $f_{\text{PWM}}$ far above the filter cutoff $f_c = 1 / (2\pi RC)$ sharply reduces ripple amplitude.

> [!question]- Check (slide 6): In Figure 10-1, where along the reconstructed sine wave are the top PWM pulses widest vs narrowest, and what happens to ripple time if $f_{\text{PWM}}$ quadruples?
> - **Pulse width mapping:** Pulses are **widest** (highest duty cycle) at the sine-wave **peak** and **narrowest** (lowest duty cycle) at the **trough**.
> - **Ripple time scaling:** Since $T_{\text{ripple}} = 1 / f_{\text{PWM}}$, quadrupling $f_{\text{PWM}}$ shrinks the ripple period to **one-quarter** ($T_{\text{ripple}} / 4$).

## 3. Software PWM: LED brightening and dimming (slides 7-8)

### Slide 7 · Bit-banged software PWM (`pwmAllPins`)
![[cmpe453_lecture_10_lecture10_p007.jpg]]

- `pwmAllPins()` holds `LED_PORT` HIGH for `brightness` steps and LOW for the rest of the 255-step loop—blocking the CPU for the entire period so interrupts stretch delays and cause flicker.
- Subtle edge case: at `brightness == 0`, `LED_PORT = 0xff` runs a few cycles before `if (0 >= 0)` clears it, creating a faint micro-glitch unless guarded with `if (brightness > 0)`.

> [!warning] Slide typo
> Slide 7's margin note writes `delay: m sec. per step`, but the code calls `_delay_us(LED_DELAY)` with `LED_DELAY = 20` **microseconds** (confirmed by slide 8's $T = 255 \times 20\ \mu\text{s} = 5.1\ \text{ms}$; 20 ms would give a 5.1-second period).

> [!question]- Check (slide 7): Trace `pwmAllPins(255)`: how many iterations stay HIGH, and why does hardware PWM outperform `pwmAllPins()` in real embedded systems?
> - **Trace `pwmAllPins(255)`:** Loop index `i` runs `0..254`, so `i >= 255` is **never true** — `LED_PORT` stays `0xff` for all **255 iterations** (**100% duty cycle**).
> - **Why hardware PWM wins:** Timer silicon toggles `OCnx` autonomously with **zero CPU blocking** and complete immunity to interrupt latency or loop-overhead jitter.

### Slide 8 · Software PWM timing and overhead
![[cmpe453_lecture_10_lecture10_p008.jpg]]

- Ideal period $T \approx N \times \text{delay} = 255 \times 20\ \mu\text{s} = 5.1\ \text{ms}$ ($f_{\text{PWM}} \approx 196\ \text{Hz}$), with duty cycle $\approx \text{brightness} / 255$.
- Real measured frequency is slightly **lower** because loop overhead (`i++`, comparison, branching, port write) adds cycles to every iteration.

> [!question]- Check (slide 8): If `LED_DELAY` is changed from `20` to `10` $\mu\text{s}$ (keeping $N = 255$) and you call `pwmAllPins(51)`, compute $T$, ideal $f_{\text{PWM}}$, duty cycle, and whether the real frequency is slightly higher or lower.
> - **Ideal period & frequency:** $T \approx N \times \text{LED\_DELAY} = 255 \times 10\ \mu\text{s} = \mathbf{2.55\ \text{ms}} \implies f_{\text{PWM}} \approx 1 / 0.00255\ \text{s} = \mathbf{392.2\ \text{Hz}}$.
> - **Duty cycle:** $D = 51 / 255 = \mathbf{0.20}$ (**$20.0\%$**).
> - **Measured vs ideal:** Real frequency is **slightly lower** because `for`-loop increments, comparisons, branches, and port writes add extra CPU cycles to every iteration, lengthening $T$.

## 4. Hardware PWM on the ATmega328P (slides 9-11)

### Slide 9 · ATmega328P PWM timers and pins
![[cmpe453_lecture_10_lecture10_p009.jpg]]

- Lecture 10 switches from ATmega32 (Lecture 9, 4 PWM pins, single `TCCR0`/`TCCR2`) to **ATmega328P** (Arduino Uno): **6 hardware PWM pins** (`~` pins on Uno), two per timer:
  - **Timer0 (8-bit):** `OC0A` = `PD6` (D6), `OC0B` = `PD5` (D5).
  - **Timer1 (16-bit):** `OC1A` = `PB1` (D9), `OC1B` = `PB2` (D10).
  - **Timer2 (8-bit):** `OC2A` = `PB3` (D11), `OC2B` = `PD3` (D3).

> [!question]- Check (slide 9): State the total number of hardware PWM pins on the ATmega328P and map `OC0A`, `OC0B`, `OC1A`, and `OC1B` to their AVR port pins.
> - **Total hardware PWM pins:** **6** (two independent compare channels per timer across Timer0, Timer1, and Timer2).
> - **Pin map:** `OC0A` = **`PD6`** (Uno D6), `OC0B` = **`PD5`** (Uno D5), `OC1A` = **`PB1`** (Uno D9), `OC1B` = **`PB2`** (Uno D10).

### Slide 10 · Three PWM modes and dual channels
![[cmpe453_lecture_10_lecture10_p010.jpg]]

- Fast PWM and Phase Correct PWM exist on all three timers; **Phase and Frequency Correct PWM** is available only on **16-bit Timer1** on ATmega328P.
- Pairing `OCRnA` and `OCRnB` onto one `TCNTn` yields two **synchronized** outputs with a **shared frequency** and **independent duty cycles**.

> [!question]- Check (slide 10): Can `OC2A` and `OC2B` run at two different PWM frequencies simultaneously? Explain using their timer architecture.
> - **Answer:** **No** — `OC2A` (`PB3`) and `OC2B` (`PD3`) are locked to the exact same PWM frequency.
> - **Architectural reason:** Both channels compare against the **same shared `TCNT2` counter**, so they share one period/frequency and only have independent duty cycles (`OCR2A` vs `OCR2B`).

### Slide 11 · Dual-channel compare trace on Timer2
![[cmpe453_lecture_10_lecture10_p011.jpg]]

- One shared 8-bit **`TCNT2`** sweeps `0..255` against **two parallel comparators**: `OCR2A = 100` (`OC2A`/`PB3`) and `OCR2B = 200` (`OC2B`/`PD3`).
- **Cycle trace:** `50` $\to$ no match; **`100`** $\to$ Compare A matches (clears `OC2A` while `OC2B` stays HIGH); `150` $\to$ no match; **`200`** $\to$ Compare B matches (clears `OC2B`); **`255`** $\to$ end-of-counting, both reset together on wrap.
- Sharing `TCNT2` locks `OC2A` and `OC2B` to the **same frequency** with independent duty cycles (~$39.5\%$ vs. ~$78.5\%$).

> [!question]- Check (slide 11): For non-inverting Fast PWM (`TOP = 255`) with `OCR2A = 100` and `OCR2B = 200`, compute the exact duty cycle of `OC2A` and `OC2B`.
> Total ticks per Fast PWM period $= \text{TOP} + 1 = 255 + 1 = 256$ (`0..255`), and non-inverting duty cycle is $D = (\text{OCR2x} + 1) / 256$:
> - **`OC2A`:** $D_A = (100 + 1) / 256 = 101 / 256 = \mathbf{39.45\%}$.
> - **`OC2B`:** $D_B = (200 + 1) / 256 = 201 / 256 = \mathbf{78.52\%}$.

## 5. Fast PWM mode (slide 12)

### Slide 12 · Fast PWM operation and frequency formula
![[cmpe453_lecture_10_lecture10_p012.jpg]]

- **Single-slope sawtooth** (`0` $\to$ `TOP`, instant wrap to `0`): `COMnx1:0 = 10` (**non-inverting**) sets `OCnx` HIGH at `BOTTOM` and clears LOW on compare match; `11` (**inverting**) does the opposite.
- **Frequency & exact duty cycle:**
  $$f_{\text{PWM, Fast}} = \frac{f_{\text{clk}}}{N \times (1 + \text{TOP})}, \qquad D_{\text{Fast, non-inv}} = \frac{\text{OCRnx} + 1}{\text{TOP} + 1}$$
- Why `+ 1`? Wrapping `TOP` $\to 0$ takes one extra tick (`TOP = 255` $\implies 256$ ticks). Note the **1-tick spike**: `OCRnx = 0` gives $1 / 256 \approx 0.39\%$, not true 0%. Highest frequency makes Fast PWM best for **LEDs, DACs, and power regulation**.

> [!question]- Check (slide 12): At $f_{\text{clk}} = 16\ \text{MHz}$ with Timer0 in Fast PWM and prescaler $N = 64$, calculate $f_{\text{PWM}}$ for (a) fixed `TOP = 255` and (b) variable `TOP = 249`.
> Using $f_{\text{PWM, Fast}} = f_{\text{clk}} / [N \times (1 + \text{TOP})]$:
> - **(a) Fixed `TOP = 255`** ($1 + \text{TOP} = 256$): $f_{\text{PWM}} = \dfrac{16\,000\,000}{64 \times 256} = \dfrac{16\,000\,000}{16\,384} = \mathbf{976.56\ \text{Hz}}$.
> - **(b) Variable `TOP = 249`** ($1 + \text{TOP} = 250$): $f_{\text{PWM}} = \dfrac{16\,000\,000}{64 \times 250} = \dfrac{16\,000\,000}{16\,000} = \mathbf{1000\ \text{Hz}}$ (exact $1\ \text{kHz}$).

## 6. Phase Correct and Phase and Frequency Correct PWM (slides 13-14)

### Slide 13 · Phase Correct PWM and `ICR1`
![[cmpe453_lecture_10_lecture10_p013.jpg]]

- **Dual-slope triangle** (`0` $\to$ `TOP` $\to 0$): in non-inverting mode (`COM = 10`), `OCnx` clears **LOW** on up-match and sets **HIGH** on down-match (inverting `11` reverses both), producing **center-aligned symmetric pulses** ideal for **motor control**.
- **Frequency & duty cycle (no `+ 1`, no 0% spike):**
  $$f_{\text{PWM, PC}} = \frac{f_{\text{clk}}}{2 \times N \times \text{TOP}}, \qquad D_{\text{PC, non-inv}} = \frac{\text{OCRnx}}{\text{TOP}}$$
  `BOTTOM` and `TOP` are each visited once per cycle (`TOP = 255` $\implies 2 \times 255 = \mathbf{510}$ ticks, not 512), and `OCRnx = 0` yields true 0%.
- **`ICR1`** (Input Capture Register on Timer1, normally timestamps edges on `ICP1` / `PB0`) can be repurposed as `TOP` so **both** `OCR1A` and `OCR1B` stay free for duty cycles.

> [!warning] Slide error
> Slide 13 has two technical errors:
> 1. Bullet 1 appends *"An external signal arrives at the ICP1 pin (PB0, Arduino D8)"* to up/down counting—that belongs to **Input Capture (`ICR1`)** below; Phase Correct PWM never needs an external signal on `ICP1`.
> 2. Bullet 4 claims `OCFnx` is set when `TCNTn` hits `TOP`. Actually, **`OCFnx`** sets on compare match (`TCNTn == OCRnx`), and **`TOVn`** sets at **`BOTTOM` (`0`)** (verified in Fig. 14-7 on slide 21). *(Minor spelling slips: `none-inverting` on slide 13, `Prescaller_value` on slide 14.)*

> [!question]- Check (slide 13): At $f_{\text{clk}} = 16\ \text{MHz}$, $N = 64$, `TOP = 255` in non-inverting Phase Correct PWM, find $f_{\text{PWM}}$, explain why the cycle is `510` ticks (not `512`), and state what happens to `OCnx` on up-match vs down-match.
> - **Frequency:** $f_{\text{PWM}} = \dfrac{f_{\text{clk}}}{2 \times N \times \text{TOP}} = \dfrac{16\,000\,000}{2 \times 64 \times 255} = \dfrac{16\,000\,000}{32\,640} \approx \mathbf{490.20\ \text{Hz}}$.
> - **Why 510 ticks:** `TCNTn` counts `0 -> 255 -> 0` visiting the endpoints `0` (`BOTTOM`) and `255` (`TOP`) only once per triangle wave ($255\text{ up} + 255\text{ down} = \mathbf{510}$ ticks, not $2 \times 256 = 512$).
> - **Non-inverting pin transitions:** `OCnx` clears **LOW** on compare match while up-counting and sets **HIGH** on compare match while down-counting, producing center-aligned pulses.

### Slide 14 · Phase and Frequency Correct PWM
![[cmpe453_lecture_10_lecture10_p014.jpg]]

- Uses the identical formula $f_{\text{PWM}} = f_{\text{clk}} / (2 \times N \times \text{TOP})$ and behaves identically to Phase Correct whenever `TOP` is **constant**.
- When changing `TOP` dynamically (Timer1 only on ATmega328P), Phase Correct latches updates at **`TOP`** (causing one asymmetric cycle), whereas **Phase and Frequency Correct** latches at **`BOTTOM` (`0`)** so every half-period stays symmetric.

> [!question]- Check (slide 14): When do Phase Correct and Phase & Frequency Correct PWM differ, and where on the triangle wave does each latch a new `TOP` value?
> - **When they differ:** Both modes behave identically whenever `TOP` is fixed; they differ **only when `TOP` is modified dynamically** during operation (Timer1 on `ATmega328P`).
> - **Latch points:** **Phase Correct** latches the new `TOP` at **`TOP`** (producing one asymmetric cycle), whereas **Phase & Frequency Correct** latches at **`BOTTOM` (`0`)** to preserve half-period symmetry.

## 7. Timer0 8-bit PWM architecture and modes (slides 15-16)

### Slide 15 · Timer0 Output Compare block diagram
![[cmpe453_lecture_10_lecture10_p015.jpg]]

- An 8-bit comparator checks `TCNT0 == OCR0x`, raising `OCF0x` and feeding the **Waveform Generator** alongside `top`, `bottom`, `FOC0x`, `WGM`, and `COM0x1:0` to drive `OC0x`.
- Sharing `TCNT0` guarantees `OC0A` (`PD6`) and `OC0B` (`PD5`) are phase-synchronized.

> [!question]- Check (slide 15): Trace what happens inside the block diagram when `TCNT0` equals `OCR0A`: which flag fires and which block actually toggles `OC0A`?
> - **Flag assertion:** The **8-bit comparator** detects `TCNT0 == OCR0A` and raises **`OCF0A`** (bit 1 of `TIFR0`) as an interrupt/status flag.
> - **Pin control:** Simultaneously, the comparator signals the **Waveform Generator**, which drives `OC0A` (`PD6`) according to `WGM02:0` and `COM0A1:0`.

### Slide 16 · Timer0's four PWM modes
![[cmpe453_lecture_10_lecture10_p016.jpg]]

- Timer0 provides four hardware PWM modes selected by `WGM02:0`: **fixed `TOP = 0xFF`** (Mode 1 Phase Correct, Mode 3 Fast PWM) and **variable `TOP = OCR0A`** (Mode 5 Phase Correct, Mode 7 Fast PWM) for custom frequencies.
- Each mode supports both **non-inverting** (`COM0x1:0 = 10`) and **inverting** (`COM0x1:0 = 11`) polarity across the two compare channels, trading fixed-`TOP` dual-channel duty control against variable-`TOP` exact frequency tuning.

> [!warning] Watch out
> In Timer0's variable-`TOP` modes (Mode 5 or Mode 7), `OCR0A` sets the **frequency**, so `OC0A` (`PD6`) cannot generate variable duty cycles (only disconnected or 50% toggle). You must output variable-duty PWM on **`OC0B` (`PD5`)** using `OCR0B <= OCR0A`.

> [!question]- Check (slide 16): You put Timer0 in Mode 7 (Fast PWM, `TOP = OCR0A`) for an exact $10\ \text{kHz}$ frequency. Which pin (`OC0A` or `OC0B`) must output a variable 10%–90% duty cycle, and why?
> - **Required output pin:** **`OC0B` (`PD5`)**, controlled by writing `0..OCR0A` into **`OCR0B`**.
> - **Why not `OC0A`:** In Mode 7, `OCR0A` is dedicated to holding **`TOP`** (which fixes the $10\ \text{kHz}$ period), so it cannot independently vary the duty cycle on `OC0A`.

## 8. Timer0 control and flag registers on ATmega328P (slides 17-19)

### Slide 17 · `TCCR0A` (`COM0A/B` and `WGM01:0`)
![[cmpe453_lecture_10_lecture10_p017.jpg]]

- Bit layout: `[7:6] COM0A1:0`, `[5:4] COM0B1:0`, `[3:2] --`, `[1:0] WGM01:0`.
- In PWM modes, `COM0x1:0 = 00` disconnects the pin, `10` selects **non-inverting**, and `11` selects **inverting** (`01` on `OC0A` with `WGM02 = 1` toggles at 50% duty; reserved on `OC0B`).

> [!question]- Check (slide 17): Find the binary and hex value of `TCCR0A` for Fast PWM Mode 3 (`TOP = 0xFF`) with `OC0A` **non-inverting** and `OC0B` **inverting**.
> Bit-field assembly (`TCCR0A = [COM0A1:0(7:6) COM0B1:0(5:4) --(3:2) WGM01:0(1:0)]`):
> - `[7:6] COM0A1:0 = 10` (non-inverting), `[5:4] COM0B1:0 = 11` (inverting), `[3:2] = 00` (unused), `[1:0] WGM01:0 = 11` (Mode 3 Fast PWM).
> - Nibbles: `1011` = `B`, `0011` = `3` $\implies$ `0b1011_0011` = **`0xB3`**.

### Slide 18 · `TCCR0B` (`WGM02`, `CS02:00`, and WGM table)
![[cmpe453_lecture_10_lecture10_p018.jpg]]

- Bit layout: `[7:6] FOC0A/B`, `[5:4] --`, `[3] WGM02`, `[2:0] CS02:00` (`000` off, `001` `/1`, `010` `/8`, `011` `/64`, `100` `/256`, `101` `/1024`).
- Remember **`WGM` is split across two registers**: `WGM02` sits in `TCCR0B` (bit 3) while `WGM01:0` sit in `TCCR0A` (bits 1:0).

> [!warning] Slide typo
> Slide 18's table mislabels **Mode 5** (`WGM02:0 = 101`) as *"Fast PWM, Phase Corrected"*. Per the ATmega328P datasheet, Mode 5 is **PWM, Phase Correct** with variable `TOP = OCR0A` (not Fast PWM).

> [!question]- Check (slide 18): Assuming `FOC0A = FOC0B = 0`, write the binary and hex value of `TCCR0B` for **Mode 7** (`Fast PWM, TOP = OCR0A`) with prescaler **`/64`**.
> Bit-field assembly (`TCCR0B = [FOC0A/B(7:6) --(5:4) WGM02(3) CS02:00(2:0)]`):
> - `[7:4] = 0000`, `[3] WGM02 = 1` (Mode 7: `WGM02:0 = 111`), `[2:0] CS02:00 = 011` (`/64`).
> - Nibbles: `0000` = `0`, `1011` = `B` $\implies$ `0b0000_1011` = **`0x0B`**.

### Slide 19 · `TIFR0`, `TCNT0`, `OCR0A`, and `OCR0B`
![[cmpe453_lecture_10_lecture10_p019.jpg]]

- Unlike ATmega32's shared `TIFR`, ATmega328P gives Timer0 its own dedicated flag register **`TIFR0`**: bit `0` = `TOV0` (`0x01`), bit `1` = `OCF0A` (`0x02`), and bit `2` = `OCF0B` (`0x04`), alongside 8-bit `TCNT0`, `OCR0A`, and `OCR0B`.
- Because `TIFR0` is a **write-1-to-clear (W1C)** register, clear a flag in software with direct assignment `=` (e.g., `TIFR0 = (1 << OCF0B);`) — **never** read-modify-write `|=`, which would accidentally clear any other already-set flags!

> [!question]- Check (slide 19): Give the hex masks for `TOV0`, `OCF0A`, and `OCF0B` in `TIFR0`, and state how to clear `OCF0B` without an ISR (and why `|=` is a bug).
> - **Bit masks in `TIFR0`:** `TOV0` (b0) = **`0x01`**, `OCF0A` (b1) = **`0x02`**, `OCF0B` (b2) = **`0x04`**.
> - **Correct clear statement:** **`TIFR0 = (1 << OCF0B);`** (writes `0b0000_0100 = 0x04`, writing `1` to bit 2 and `0` to all other bits).
> - **Why `|=` is a hardware bug:** `TIFR0` is a **write-1-to-clear (W1C)** flag register, so read-modify-write (`|=`) on `TIFR0` reads other already-set flags (`TOV0`, `OCF0A`) as `1` and writes `1` back to them, **accidentally clearing them**!

## 9. Worked Fast PWM program on Timer0 (slide 20)

### Slide 20 · Bare-metal Timer0 Fast PWM on `PD6` (`OC0A`)
![[cmpe453_lecture_10_lecture10_p020.jpg]]

- Bare-metal Timer0 PWM setup configures three register knobs: **`WGM`** (waveform mode in `TCCR0A`/`TCCR0B`), **`COM`** (output pin polarity in `TCCR0A`), and **`CS`** (clock prescaler in `TCCR0B`, which starts the timer).
- Always configure the physical pin as an output via `DDRD |= (1 << DDD6);` — `COM0A1:0` connects the Waveform Generator to `PD6`, but `DDRD` defaults to `0` (input) and blocks output drive until set.

> [!warning] Slide error
> Three pitfalls in slide 20's listing:
> 1. **Frequency is $7812.5\ \text{Hz}$, not $8\ \text{kHz}$:** $16\ \text{MHz} / (8 \times 256) = 7812.5\ \text{Hz}$ (exact 8 kHz needs Mode 7 with `OCR0A = 249` and output on `OC0B`).
> 2. **Stray semicolon in `while (1);`** before `{ ... }`: any code later added inside `{ ... }` (e.g. `OCR0A++`) is unreachable.
> 3. **Exact duty cycle:** `OCR0A = 128` gives $(128 + 1) / 256 = 50.39\%$; exact $50.00\%$ requires `OCR0A = 127`.

> [!question]- Check (slide 20): Rewrite the slide 20 setup (`16 MHz`) for **inverting Fast PWM (`TOP = 0xFF`)** on **`OC0B` (`PD5`)** with prescaler **`64`** and exact **25% HIGH** duty cycle. State `DDRD`, `OCR0B`, `TCCR0A`, `TCCR0B`, and $f_{\text{PWM}}$.
> - **Pin direction:** `DDRD |= (1 << DDD5);` (`OC0B` = `PD5`).
> - **Inverting `OCR0B`:** $D_{\text{inv}} = (\text{TOP} - \text{OCR0B}) / (\text{TOP} + 1) = 0.25 \implies (255 - \text{OCR0B}) / 256 = 64 / 256 \implies$ **`OCR0B = 191;`** (`0xBF`).
> - **`TCCR0A`:** `[7:6] COM0A1:0 = 00`, `[5:4] COM0B1:0 = 11` (inverting), `[3:2] = 00`, `[1:0] WGM01:0 = 11` $\implies$ `0b0011_0011` = **`0x33`**.
> - **`TCCR0B`:** `[7:3] = 00000` (`WGM02 = 0`), `[2:0] CS02:00 = 011` (`/64`) $\implies$ `0b0000_0011` = **`0x03`**.
> - **Frequency:** $f_{\text{PWM}} = 16\,000\,000 / (64 \times 256) = \mathbf{976.56\ \text{Hz}}$.

## 10. Timing diagrams: Fast PWM vs Phase Correct PWM (slide 21, L10.1)

### Slide 21 · Datasheet timing diagrams (Fig. 18-6 & Fig. 14-7)
![[cmpe453_lecture_10_lecture10_1_timing_p021.jpg]]

- **Fast PWM (Fig. 18-6, sawtooth):** `OCFnx` fires once per period on compare match; double-buffered `OCRnx` update and **`TOVn`** both occur at `TOP`/wrap. One edge stays locked to `BOTTOM` (**edge-aligned**), and `COM = 2` vs `3` are exact complements.
- **Phase Correct PWM (Fig. 14-7, triangle):** `OCFnx` fires **twice** per period (up-slope and down-slope); **`OCRnx` updates at `TOP`** while **`TOVn` sets at `BOTTOM`**, keeping every pulse **center-aligned (symmetric)**. *(Note: slide 21 writes `CM` for `COM`.)*

> [!question]- Check (slide 21): Comparing Fig. 18-6 (Fast PWM) and Fig. 14-7 (Phase Correct PWM), state for each mode: (a) where `OCRnx` updates, (b) where `TOVn` sets, and (c) how many compare matches happen per period.
> - **Fast PWM:** `OCRnx` updates at `TOP`/wrap, `TOVn` sets at `TOP`/wrap, **1** compare match/period (edge-aligned).
> - **Phase Correct:** `OCRnx` updates at **`TOP`**, `TOVn` sets at **`BOTTOM` (`0`)**, **2** compare matches/period (center-aligned).

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Duty cycle & $V_{\text{out}}$ | $D = \dfrac{T_{\text{on}}}{T_{\text{on}} + T_{\text{off}}} \in [0, 1]$, $V_{\text{out}} = D \times V_{\text{in}}$ (never use percentage in $V_{\text{out}}$) |
| Ripple & software PWM | $T_{\text{ripple}} = 1 / f_{\text{PWM}}$; software PWM $f_{\text{PWM}} \approx 1 / (N \times \text{delay})$ (blocks CPU, slightly slower from overhead) |
| ATmega328P PWM pins | 6 total: `OC0A/B` (`PD6`/`PD5`), `OC1A/B` (`PB1`/`PB2`), `OC2A/B` (`PB3`/`PD3`); paired channels share frequency |
| Fast PWM | $f_{\text{PWM}} = \dfrac{f_{\text{clk}}}{N (1 + \text{TOP})}$; non-inv $D = \dfrac{\text{OCRnx} + 1}{\text{TOP} + 1}$, inv $D = \dfrac{\text{TOP} - \text{OCRnx}}{\text{TOP} + 1}$ (`TOP = 255` $\implies 256$ ticks) |
| Phase Correct PWM | $f_{\text{PWM}} = \dfrac{f_{\text{clk}}}{2 N \cdot \text{TOP}}$; non-inv $D = \dfrac{\text{OCRnx}}{\text{TOP}}$ (`TOP = 255` $\implies 510$ ticks, true 0%/100%) |
| Phase vs Phase & Freq Correct | Identical for fixed `TOP`; on dynamic `TOP` change, Phase Correct updates at `TOP`, Phase & Freq Correct at `BOTTOM` |
| `TCCR0A` / `TCCR0B` / `TIFR0` | `TCCR0A`: `COM0A1:0 COM0B1:0 - - WGM01:0`; `TCCR0B`: `FOC0A/B - - WGM02 CS02:00`; `TIFR0`: `OCF0B(2) OCF0A(1) TOV0(0)` |
| Timing events | Fast: `OCR` update & `TOV` at `TOP`/wrap. Phase Correct: `OCR` update at `TOP`, `TOV` at `BOTTOM` |

## Check yourself
> [!question]- 1. At $f_{\text{clk}} = 16\ \text{MHz}$, Timer0 runs with prescaler $N = 256$ and fixed `TOP = 255`. Compute exact $f_{\text{PWM}}$ in (a) Fast PWM and (b) Phase Correct PWM, and explain why their ratio is $510 / 256$ instead of exactly $2$.
> - **(a) Fast PWM:** $f_{\text{PWM, Fast}} = \dfrac{16\,000\,000}{256 \times (1 + 255)} = \dfrac{16\,000\,000}{65\,536} = \mathbf{244.14\ \text{Hz}}$ (`256` ticks/cycle).
> - **(b) Phase Correct PWM:** $f_{\text{PWM, PC}} = \dfrac{16\,000\,000}{2 \times 256 \times 255} = \dfrac{16\,000\,000}{130\,560} = \mathbf{122.55\ \text{Hz}}$ (`510` ticks/cycle).
> - **Why ratio is $510 / 256$ (not 2):** Fast PWM uses $255 + 1 = 256$ ticks (including the wrap clock), whereas Phase Correct visits `0` and `255` once per up-down triangle ($255 + 255 = 510$ ticks, not 512).

> [!question]- 2. Design an **exact $10\ \text{kHz}$**, **30% duty** non-inverting Fast PWM on Timer0 (`16 MHz`, $N = 8$). Specify the mode (`0..7`), `OCR0A`, output pin, and `OCR0B`.
> - **Mode:** **Mode 7** (`WGM02:0 = 111`, Fast PWM with variable `TOP = OCR0A`).
> - **`OCR0A` (sets period):** $1 + \text{TOP} = f_{\text{clk}} / (N \times f_{\text{PWM}}) = 16\,000\,000 / (8 \times 10\,000) = 200$ ticks $\implies$ **`OCR0A = 200 - 1 = 199`**.
> - **Output pin & `OCR0B`:** Since `OCR0A` defines `TOP`, output variable duty on **`OC0B` (`PD5`)**. Need $0.30 \times 200 = 60$ HIGH ticks $\implies \text{OCR0B} + 1 = 60 \implies$ **`OCR0B = 59`**.

> [!question]- 3. Why does non-inverting Fast PWM with `OCR0A = 0` leave an LED dimly glowing, and how does Phase Correct PWM solve it without disconnecting the pin?
> - **Fast PWM 1-tick glitch:** Non-inverting Fast PWM sets `OC0A` HIGH at `BOTTOM` and clears it one clock after `TCNT0 == 0`, producing a **1-tick spike** ($D = (0 + 1) / 256 = 0.39\%$) that dimly lights an LED.
> - **Phase Correct solution:** Dual-slope Phase Correct PWM obeys $D = \text{OCR0A} / \text{TOP} = 0 / 255 = \mathbf{0\%}$, outputting a clean constant LOW with no spike.

> [!question]- 4. Drive `OC0A` at 20% duty and `OC0B` at 80% duty simultaneously at $\approx 977\ \text{Hz}$ (`16 MHz`, non-inverting Fast PWM, `TOP = 255`). Give `DDRD` bits, `TCCR0A`, `TCCR0B`, `OCR0A`, and `OCR0B`.
> - **Pin directions:** `DDRD |= (1 << DDD6) | (1 << DDD5);` (`OC0A = PD6`, `OC0B = PD5`).
> - **`TCCR0A`:** `[7:6] COM0A1:0 = 10`, `[5:4] COM0B1:0 = 10` (both non-inverting), `[3:2] = 00`, `[1:0] WGM01:0 = 11` (Mode 3) $\implies$ `0b1010_0011` = **`0xA3`**.
> - **`TCCR0B`:** `WGM02 (b3) = 0`, `CS02:00 (b2:0) = 011` ($N = 64$, giving $16\text{ MHz} / (64 \times 256) = 976.56\ \text{Hz}$) $\implies$ `0b0000_0011` = **`0x03`**.
> - **Compare values:** $\text{OCR0A} = \text{round}(0.20 \times 256) - 1 = 51 - 1 =$ **`50`** ($51 / 256 = 19.92\%$); $\text{OCR0B} = \text{round}(0.80 \times 256) - 1 = 205 - 1 =$ **`204`** ($205 / 256 = 80.08\%$).

> [!question]- 5. A student forgets `DDRD |= (1 << DDD6);` in the slide 20 program. What shows up on `PD6` on an oscilloscope, and why?
> - **Oscilloscope reading:** **No PWM output** — `PD6` remains a floating high-impedance input (`0 V` / noise).
> - **Hardware reason:** Setting `COM0A1:0` routes the Timer0 Waveform Generator to `OC0A`, but `DDRD` resets to `0` (input) and still gates the physical output driver until `DDD6` is set to `1`.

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
