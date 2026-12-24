---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L09 - Timers and counters
type: quiz
questions: 22
---

# CMPE453 L09 - Timers and counters - quiz

Lesson note: [[CMPE453 L09 - Timers and counters]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. Why use a Timer/Counter (slides 2-3)

### Q1 (slide 2)

A program alternates `PORTB = 0xAA;` and `PORTB = 0x55;` with `for (i = 0; i < 42150; i++);` between writes. (a) How many pins of `PORTB` change state on each transition? (b) Give two architectural or compiler drawbacks of this `for` loop compared with a hardware timer.

> [!success]- Answer
> - **(a) Toggled pins:** `0xAA = 0b1010_1010` and `0x55 = 0b0101_0101` are exact bitwise complements, so all **8 pins** of `PORTB` invert every step.
> - **(b) Drawbacks:** The loop pins the CPU at 100% (blocking other tasks), breaks whenever crystal frequency or compiler flags change, and is silently deleted to 0 ms by `-O1`/`-Os` optimization unless `i` is `volatile`.

### Q2 (slide 3)

![[cmpe453_lecture_09_lecture9_p003.jpg]]

Using Figure 9-1, explain the architectural difference between using an AVR Timer/Counter as a **timer** versus as a **counter** by tracing the clock input path into `TCNTn` for each mode.

> [!success]- Answer
> - **Timer mode:** System Clock (`XTAL`) $\to$ **Clock Prescaler** $\to$ Counter register (`TCNTn`), measuring elapsed time in prescaled clock ticks.
> - **Counter mode:** External Clock Events on pin **`T0`** (or `T1`) $\to$ Counter register (`TCNTn`), bypassing the system prescaler to count external input pulses.

## 2. Two approaches to a time delay (slides 4-5)

### Q3 (slide 4)

An oscillator runs at $4\text{ MHz}$ with no prescaler using Approach 1 (clear counter to `0` and count up). Compute: (a) one tick period $T_{\text{tick}}$, (b) elapsed time when the counter reaches `250`, and (c) ticks needed for a $1\text{ ms}$ delay (and whether an 8-bit timer can achieve it in one pass).

> [!success]- Answer
> - **(a) Tick period:** $T_{\text{tick}} = 1 / (4 \times 10^6\text{ Hz}) = \mathbf{0.25\ \mu\text{s}}$.
> - **(b) Time for 250 ticks:** $250 \times 0.25\ \mu\text{s} = \mathbf{62.5\ \mu\text{s}}$.
> - **(c) Ticks for $1\text{ ms}$ ($1000\ \mu\text{s}$):** $N = 1000 / 0.25 = \mathbf{4000}$ ticks — **no**, an 8-bit timer overflows after at most 256 ticks, requiring a prescaler and/or loop.

### Q4 (slide 5)

An 8-bit timer runs at $2\text{ MHz}$ (no prescaler) and generates a $20\ \mu\text{s}$ delay by preloading `TCNT0` and waiting for overflow (`0xFF -> 0x00`). Compute (a) the required tick count $N$ and initial `TCNT0` in decimal and hex, and (b) state what actually happens to `TOV0` at rollover (correcting slide 5).

> [!success]- Answer
> - **Tick period & count:** $T_{\text{tick}} = 1 / 2\text{ MHz} = 0.5\ \mu\text{s} \implies N = 20\ \mu\text{s} / 0.5\ \mu\text{s} = \mathbf{40}$ ticks.
> - **(a) Preload value:** $\text{TCNT0} = 256 - N = 256 - 40 = \mathbf{216} = 13 \times 16 + 8 = \mathbf{\texttt{0xD8}}$ (using `255 - 40` would be off by 1 tick).
> - **(b) Overflow flag:** On `0xFF -> 0x00`, AVR hardware **sets `TOV0 = 1`** (slide 5 wrote "cleared" in error).

## 3. Core timer blocks: TCNTn, OCRn and Waveform Generator (slide 6)

### Q5 (slide 6)

Timer0 starts with `TCNT0 = 0` and `OCR0 = 50`. Fill in the blanks: as the timer runs, `_____` increments on every clock tick, `_____` stays fixed at `50`, and the Compare Unit triggers the Waveform Generator on the exact condition `_____`.

> [!success]- Answer
> - **`TCNT0`** (the stopwatch register) increments on every clock tick (`0, 1, 2, ...`).
> - **`OCR0`** (the alarm target) remains fixed at `50` until software writes a new value.
> - **Trigger condition:** **`TCNT0 == OCR0`** (`50`), which fires the Compare Unit and signals the Waveform Generator.

## 4. Timer0 registers and clock prescaler (slides 7-9)

### Q6 (slide 7)

![[cmpe453_lecture_09_lecture9_p007.jpg]]

Using the ATmega32 `TCCR0` bit map `[FOC0(7) WGM00(6) COM01:00(5:4) WGM01(3) CS02:00(2:0)]` with `FOC0 = 0` and `COM01:00 = 00`: (a) derive `TCCR0` in binary and hex for **CTC mode** with **`clk / 64`**; (b) decode `TCCR0 = 0x05` into mode and prescaler.

> [!success]- Answer
> - **(a) Encode CTC + `/64`:** `WGM00 (b6) = 0`, `WGM01 (b3) = 1` (CTC); `CS02:00 (b2:0) = 011` (`clk / 64`) $\implies$ `0b0000_1011` = **`0x0B`** (note `WGM00` and `WGM01` are non-adjacent).
> - **(b) Decode `0x05` = `0b0000_0101`:** `WGM00 = 0, WGM01 = 0` (**Normal mode**); `CS02:00 = 101` (**`clk / 1024`**).

### Q7 (slide 8)

An AVR runs at $f_{\text{XTAL}} = 16\text{ MHz}$ with Timer0 prescaler `clk / 64`. Compute (a) $f_{\text{timer}}$, (b) $T_{\text{timer}}$, and (c) the longest single-overflow delay starting from `TCNT0 = 0`.

> [!success]- Answer
> - **(a) Timer frequency:** $f_{\text{timer}} = 16\text{ MHz} / 64 = \mathbf{250\text{ kHz}}$.
> - **(b) Tick period:** $T_{\text{timer}} = 1 / 250\text{ kHz} = \mathbf{4\ \mu\text{s}}$.
> - **(c) Max single-overflow delay:** 8-bit rollover from `0` takes **256 ticks** (`0..255` + wrap) $\implies 256 \times 4\ \mu\text{s} = 1024\ \mu\text{s} = \mathbf{1.024\text{ ms}}$.

### Q8 (slide 9)

![[cmpe453_lecture_09_lecture9_p009.jpg]]

For ATmega32's `TIFR` register, fill in the blanks: `TOV0` is bit `___` (hex mask `_____`), `OCF0` is bit `___` (hex mask `_____`), and the exact C line to clear `TOV0` safely without disturbing other timers is `_____`.

> [!success]- Answer
> - **Bit positions & masks:** **`TOV0`** = bit **`0`** (**`0x01`**); **`OCF0`** = bit **`1`** (**`0x02`**).
> - **Safe W1C clear line:** **`TIFR = 0x01;`** (or `TIFR = (1 << TOV0);`) — AVR flags are write-1-to-clear (`0` does nothing; avoid `|=` so other timers' flags are not accidentally cleared).

## 5. Normal mode and the three ATmega timers (slides 10-12)

### Q9 (slide 10)

![[cmpe453_lecture_09_lecture9_p010.jpg]]

Timer0 runs in Normal mode from `TCNT0 = 0` at $f_{\text{XTAL}} = 8\text{ MHz}$ with prescaler `clk / 8`, and `OCR0` is set to `100`. (a) Calculate the time between consecutive overflows. (b) State whether `TCNT0` resets to `0` at `100` and explain why.

> [!success]- Answer
> - **(a) Overflow period:** $T_{\text{timer}} = 8 / 8\text{ MHz} = 1\ \mu\text{s} \implies 256 \times 1\ \mu\text{s} = \mathbf{256\ \mu\text{s}}$.
> - **(b) Effect of `OCR0 = 100`:** **No** — Normal mode never resets `TCNT0` on compare match (only CTC mode auto-clears on `OCR0`), so `TCNT0` always counts through `0xFF` and wraps to `0x00`.

### Q10 (slide 11)

![[cmpe453_lecture_09_lecture9_p011.jpg]]

At $f_{\text{XTAL}} = 8\text{ MHz}$ with no prescaler ($T = 0.125\ \mu\text{s}$): (a) identify which ATmega timer is 16-bit and name its `OCR` register(s); (b) compare one full overflow period of Timer0 versus that 16-bit timer starting from `0`.

> [!success]- Answer
> - **(a) 16-bit timer:** **Timer1** ($2^{16} = 65\,536$ steps), equipped with **two** compare registers: **`OCR1A`** and **`OCR1B`**.
> - **(b) Overflow periods:** Timer0 (8-bit) $= 256 \times 0.125\ \mu\text{s} = \mathbf{32\ \mu\text{s}}$; Timer1 (16-bit) $= 65\,536 \times 0.125\ \mu\text{s} = 8192\ \mu\text{s} = \mathbf{8.192\text{ ms}}$ ($256\times$ longer).

### Q11 (slide 12)

![[cmpe453_lecture_09_lecture9_p012.jpg]]

Slide 12 contains a copy-paste error claiming `TCCRn` counts up on every pulse. (a) Correct that error by distinguishing `TCCRn` from `TCNTn`. (b) State the exact hardware condition that sets `OCF0 = 1` and its bit position in `TIFR`.

> [!success]- Answer
> - **(a) Register roles:** **`TCCRn`** is a static control register selecting mode and clock source (it never counts); **`TCNTn`** is the counter register that resets to `0` and increments on each pulse.
> - **(b) Compare match flag:** Hardware sets **`OCF0 = 1`** (bit `1` of `TIFR`, mask `0x02`) whenever **`TCNT0 == OCR0`** (whereas rollover `0xFF -> 0x00` sets `TOV0`).

## 6. Programming Timer0 in Normal mode (slides 13-15)

### Q12 (slide 13)

In the 6-step Normal-mode polling procedure, explain what happens on the **first** and **subsequent** calls to a delay function if you keep Steps 1–4 and 6 but forget **Step 5** (`TIFR = 0x01;` to clear `TOV0`).

> [!success]- Answer
> - **First call:** Works normally because `TOV0` starts at `0`, so the timer counts until rollover sets `TOV0 = 1`.
> - **Every subsequent call:** Because `TOV0` remains latched at `1`, `while ((TIFR & 0x01) == 0);` immediately sees `TOV0 == 1` and exits with **almost zero delay**.

### Q13 (slide 14)

![[cmpe453_lecture_09_lecture9_p014.jpg]]

In `T0Delay()` (`TCNT0 = 0x20; TCCR0 = 0x01; ...`) at $\text{XTAL} = 8\text{ MHz}$ (`/1`, $T = 0.125\ \mu\text{s}$): (a) compute the tick count until overflow and the resulting delay; (b) write the exact line that clears `TOV0` and explain why writing `0x0` fails.

> [!success]- Answer
> - **(a) Ticks & delay:** `0x20` $= 2 \times 16 = 32$ (not decimal 20) $\implies N = 256 - 32 = \mathbf{224}$ ticks (`0xE0`); delay $= 224 \times 0.125\ \mu\text{s} = \mathbf{28\ \mu\text{s}}$.
> - **(b) Flag clear:** **`TIFR = 0x1;`** (AVR flags are write-1-to-clear; writing `0x0` leaves `TOV0` stuck at `1`).

### Q14 (slide 15)

Redesign Example 2 for a **$1\text{ ms}$** ($1000\ \mu\text{s}$) delay at $\text{XTAL} = 8\text{ MHz}$ using Timer0 in **Normal mode** with prescaler **`1:64`** (`CS02:00 = 011`). Derive $T_{\text{clock}}$, $N$, `TCNT0` (decimal & hex), and `TCCR0` (binary & hex).

> [!success]- Answer
> - **Tick period & count:** $T_{\text{clock}} = 64 / 8\text{ MHz} = \mathbf{8\ \mu\text{s}}$; $N = 1000\ \mu\text{s} / 8\ \mu\text{s} = \mathbf{125}$ ticks.
> - **Normal preload:** $\text{TCNT0} = 256 - 125 = \mathbf{131} = 128 + 3 = \mathbf{\texttt{0x83}}$.
> - **`TCCR0`:** Normal mode (`WGM00 = 0, WGM01 = 0`) + `clk / 64` (`CS02:00 = 011`) $\implies$ `0b0000_0011` = **`0x03`**.

## 7. CTC mode: Clear Timer on Compare Match (slides 16-18)

### Q15 (slide 16)

Compare Timer0 in **Normal mode** and **CTC mode** on the ATmega32: explain (a) how `TCNT0` resets in each mode, (b) why CTC avoids reload drift, and (c) which `TIFR` flag and hex mask each mode asserts.

> [!success]- Answer
> - **Normal mode:** Counts to `0xFF`, wraps to `0x00`, sets **`TOV0`** (bit 0, **`0x01`**), and requires software to reload `256 - N` (introducing latency drift).
> - **CTC mode:** Hardware automatically clears `TCNT0` to `0` after matching **`OCR0`** (eliminating software reload drift) and sets **`OCF0`** (bit 1, **`0x02`**).

### Q16 (slide 17)

In CTC mode, `TCNT0` starts at `0` with `OCR0 = 49`. Compute how many timer clock ticks elapse before `TCNT0` resets to `0` and `OCF0` sets to `1`, and explain why the answer is not `49`.

> [!success]- Answer
> - **Tick count:** $N = \text{OCR0} + 1 = 49 + 1 = \mathbf{50}$ ticks.
> - **Reason:** `TCNT0` steps through 50 distinct states (`0, 1, ..., 49`); after 49 ticks it holds `49`, and the **50th** clock edge clears `TCNT0` to `0` and sets `OCF0 = 1`.

### Q17 (slide 18)

![[cmpe453_lecture_09_lecture9_p018.jpg]]

Timer0 runs in CTC mode at $\text{XTAL} = 8\text{ MHz}$ (`/1`, $T = 0.125\ \mu\text{s}$) with `OCR0 = 39`, toggling pin `OC0` (`PB3`) on every compare match. Compute (a) the interval per compare match and (b) the period and frequency of the resulting square wave.

> [!success]- Answer
> - **(a) Compare-match interval:** $N = \text{OCR0} + 1 = 39 + 1 = 40$ ticks $\implies 40 \times 0.125\ \mu\text{s} = \mathbf{5\ \mu\text{s}}$.
> - **(b) Square wave on `OC0`:** Two toggles (LOW + HIGH) form one full period $\implies T = 2 \times 5\ \mu\text{s} = \mathbf{10\ \mu\text{s}}$, so $f = 1 / 10\ \mu\text{s} = \mathbf{100\text{ kHz}}$.

## 8. Example 4: 25.6 ms delay in CTC mode (slides 19-20)

### Q18 (slide 19)

![[cmpe453_lecture_09_lecture9_p019.jpg]]

In `T0Delay()` on slide 19, suppose all syntax typos are fixed **except** the missing semicolon after `while ((TIFR & 0x2) == 0)`, yielding:

```c
while ((TIFR & 0x2) == 0)
    TCCR0 = 0;
TIFR = 0x02;
```

Trace exactly what happens at runtime, and explain why the code polls `0x02` instead of `0x01`.

> [!success]- Answer
> - **Infinite hang:** Without `;`, `TCCR0 = 0;` becomes the body of the `while` loop; on the first check `OCF0 == 0`, so `TCCR0 = 0;` immediately stops the timer clock, ensuring `OCF0` never becomes `1` and the loop hangs forever.
> - **Why `0x02`:** Bit 1 (`0x02`) tests **`OCF0`** (CTC compare match); `TOV0` (`0x01`) never fires because `TCNT0` clears at `199` before reaching `0xFF`.

### Q19 (slide 20)

![[cmpe453_lecture_09_lecture9_p020.jpg]]

Redesign Example 4 for a **$4\text{ ms}$** delay at $\text{XTAL} = 8\text{ MHz}$ in **CTC mode** with prescaler **`1:256`**. Derive $T_{\text{clock}}$, `OCR0`, and `TCCR0` (binary and hex) for ATmega32.

> [!success]- Answer
> - **Tick period & count:** $T_{\text{clock}} = 256 / 8\text{ MHz} = \mathbf{32\ \mu\text{s}}$; $N = 4000\ \mu\text{s} / 32\ \mu\text{s} = 125$ ticks.
> - **Compare register:** $\text{OCR0} = N - 1 = 125 - 1 = \mathbf{124}$ (`0x7C`).
> - **`TCCR0`:** CTC (`WGM00 = 0`, `WGM01 (b3) = 1`) + `/256` (`CS02:00 (b2:0) = 100`) $\implies$ `0b0000_1100` = **`0x0C`**.

## 9. Programming Timer0 as a counter and Example 5 (slides 21-24)

### Q20 (slide 21)

Fill in the blanks for Timer0 Counter mode: `CS02:00 = _____` increments `TCNT0` on **falling edges** at external pin `T0`, whereas `CS02:00 = _____` increments on **rising edges** at `T0`. Also name the physical `T0` pin on ATmega32 versus Arduino Uno (`ATmega328P`).

> [!success]- Answer
> - **Clock-select codes:** **`110`** = external `T0` **falling edge**; **`111`** = external `T0` **rising edge** (both bypass the internal prescaler).
> - **Physical `T0` pin:** **`PB0`** on ATmega32; **`PD4` (Uno D4)** on `ATmega328P`.

### Q21 (slides 22-23)

![[cmpe453_lecture_09_lecture9_p023.jpg]]

In Example 5, you feed a $1\text{ Hz}$ pulse train into `T0`, keep Normal mode, and switch from falling-edge to **rising-edge** counting. (a) Derive `TCCR0` in binary and hex. (b) Starting from `0`, after how many seconds does `PORTD` first increment from `0x00` to `0x01`?

> [!success]- Answer
> - **(a) `TCCR0`:** Normal mode (`WGM00 = 0`, `WGM01 = 0`) + external `T0` rising edge (`CS02:00 = 111`) $\implies$ `0b0000_0111` = **`0x07`**.
> - **(b) First `PORTD` increment:** `TCNT0` counts `0..255` and wraps `0xFF -> 0x00` on the **256th** rising edge, setting `TOV0 = 1` $\implies$ after **$256\text{ s}$** at $1\text{ Hz}$.

### Q22 (slide 24)

![[cmpe453_lecture_09_lecture9_p024.jpg]]

Trace Example 5 starting from `TCNT0 = 0x00` and `PORTD = 0x00`. (a) After **600** falling edges on `T0`, compute the hex values on `PORTD` and `PORTC`. (b) Explain what happens if `TIFR = 0x1 << TOV0;` is deleted.

> [!success]- Answer
> - **(a) 16-bit decomposition:** $600 \div 256 = \mathbf{2}$ overflows (`PORTD =` **`0x02`**) with remainder $600 - 512 = 88 = 5 \times 16 + 8 =$ **`0x58`** (`PORTC = 0x58`; combined `0x0258` = 600).
> - **(b) Deleting `TIFR = 0x1 << TOV0;`:** After pulse 256, `TOV0` remains `1` forever, so the `do-while` loop exits immediately every pass and **`PORTD++` races upward continuously at CPU speed**.
