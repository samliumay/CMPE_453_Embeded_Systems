---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L09 - Timers and counters
type: quiz
questions: 22
---

# CMPE453 L09 - Timers and counters - quiz

Lesson note: [[CMPE453 L09 - Timers and counters]]. One question per check question of the lesson. Pick an option, then open the answer.

## 1. Why use a Timer/Counter (slides 2-3)

### Q1 (slide 2)

A program blinks LEDs by alternating `PORTB = 0xAA;` and `PORTB = 0x55;` with `for (i = 0; i < 42150; i++);` in between. (a) How many pins of `PORTB` change state on each step? (b) What is the main drawback of this `for` loop compared with a hardware timer?

- A) (a) 4 pins change state. (b) It wastes CPU time and depends on clock speed and compiler optimisation.
- B) (a) 8 pins change state. (b) It wastes CPU time and depends on clock speed and compiler optimisation.
- C) (a) 4 pins change state. (b) It uses too much SRAM to store the counter variable `i`.
- D) (a) 8 pins change state. (b) It uses too much SRAM to store the counter variable `i`.

> [!success]- Answer
> **B.** (a) `0xAA` = `0b10101010` and `0x55` = `0b01010101`. Every bit flips between the two bytes, so all 8 pins of `PORTB` change state.
> (b) The CPU spends almost 100 % of its time in the empty loop and cannot do other tasks. Also, the delay changes if the crystal frequency or compiler optimisation changes (an optimising compiler can even remove the empty loop).
> - A: (b) is right, but `0xAA` and `0x55` differ in all 8 bits, not just 4.
> - C: Both parts are wrong: all 8 pins toggle, and `unsigned int i` takes only 2 bytes of SRAM.
> - D: (a) is right, but a single 2-byte loop variable is negligible in 2 KB of SRAM.

### Q2 (slide 3)

![[cmpe453_lecture_09_lecture9_p003.jpg]]

Look at Figure 9-1. What is the difference between using a Timer/Counter as a **timer** and using it as a **counter**?

- A) A timer stores its count in `OCRnx`, whereas a counter stores its count in `TCNTn`.
- B) A timer counts external pin pulses through the prescaler, whereas a counter counts system clock ticks directly.
- C) A timer counts down to zero, whereas a counter counts up from zero.
- D) A timer counts system clock ticks through the prescaler, whereas a counter counts external events on an input pin (`T0`).

> [!success]- Answer
> **D.** In timer mode, the input comes from the system clock (XTAL) through the Clock Prescaler to the Counter, so `TCNTn` measures time. In counter mode, the input comes from External Clock Events on a dedicated pin (`T0` for Counter0), so `TCNTn` counts external pulses.
> - A: Both modes store the running count in `TCNTn`. `OCRnx` holds a fixed compare value.
> - B: This swaps the two clock sources. The system clock drives timer mode; the external pin drives counter mode.
> - C: Both timer and counter modes increment `TCNTn` upward on each incoming clock pulse.

## 2. Two approaches to a time delay (slides 4-5)

### Q3 (slide 4)

An oscillator runs at $4\ \text{MHz}$ with no prescaler. Using Approach 1 (clear counter to 0 and let it count up): (a) If the counter reads `250`, how much time has passed? (b) How many ticks are needed for a $1\ \text{ms}$ delay?

- A) (a) $62.5\ \mu\text{s}$. (b) 400 ticks.
- B) (a) $62.5\ \mu\text{s}$. (b) 4000 ticks.
- C) (a) $1000\ \mu\text{s}$. (b) 400 ticks.
- D) (a) $1000\ \mu\text{s}$. (b) 4000 ticks.

> [!success]- Answer
> **B.** One tick period is $T = 1 / (4 \times 10^6\ \text{Hz}) = 0.25\ \mu\text{s}$.
> (a) $\text{Time} = 250 \times 0.25\ \mu\text{s} = 62.5\ \mu\text{s}$.
> (b) $N = 1\ \text{ms} / 0.25\ \mu\text{s} = 1000 / 0.25 = 4000\ \text{ticks}$. That exceeds 255, so an 8-bit counter cannot hold it in one pass without a prescaler or loop.
> - A: (a) is right, but $1\ \text{ms} = 1000\ \mu\text{s}$, not $100\ \mu\text{s}$ ($100 / 0.25 = 400$).
> - C: Both parts are off: (a) multiplies $250 \times 4 = 1000\ \mu\text{s}$ instead of dividing by 4, and (b) is off by a factor of 10.
> - D: (b) is right, but (a) multiplies by $4\ \mu\text{s}$ instead of $0.25\ \mu\text{s}$.

### Q4 (slide 5)

An 8-bit timer runs from a $2\ \text{MHz}$ oscillator with no prescaler. You want a $20\ \mu\text{s}$ delay by loading the counter and waiting for overflow (`0xFF` to `0x00`). (a) What initial value do you load into the counter register? (b) What happens to the overflow flag when the counter overflows (correcting slide 5)?

- A) (a) `216` (`0xD8`). (b) The overflow flag is cleared to `0`.
- B) (a) `216` (`0xD8`). (b) The overflow flag is set to `1`.
- C) (a) `215` (`0xD7`). (b) The overflow flag is cleared to `0`.
- D) (a) `215` (`0xD7`). (b) The overflow flag is set to `1`.

> [!success]- Answer
> **B.** Tick period $T = 1 / (2 \times 10^6\ \text{Hz}) = 0.5\ \mu\text{s}$. Ticks needed: $N = 20\ \mu\text{s} / 0.5\ \mu\text{s} = 40$.
> (a) Initial value $= 256 - 40 = 216 = \text{0xD8}$.
> (b) On the AVR, overflow from `0xFF` to `0x00` **sets** `TOV0` to `1` (slide 5 wrote "cleared" by mistake).
> - A: (a) is right, but (b) repeats the slide error. Overflow sets the flag to `1`.
> - C: Both slips: `255 - 40 = 215` forgets the wrap step from `0xFF` to `0x00` (giving 41 ticks instead of 40), and overflow sets the flag.
> - D: (b) is right, but `255 - 40 = 215` gives $256 - 215 = 41$ ticks ($20.5\ \mu\text{s}$), off by 1 tick.

## 3. Core timer blocks: TCNTn, OCRn and Waveform Generator (slide 6)

### Q5 (slide 6)

Timer0 starts with `TCNT0 = 0` and `OCR0 = 50`. As the timer runs, which register changes on every clock tick, which stays fixed at `50`, and what triggers the Waveform Generator?

- A) `OCR0` changes on every tick, `TCNT0` stays at `50`, and the Waveform Generator triggers when `OCR0 == 0`.
- B) Both `TCNT0` and `OCR0` increment on every tick, and the Waveform Generator triggers when `TCNT0` overflows.
- C) `TCNT0` changes on every tick, `OCR0` stays at `50`, and the Waveform Generator triggers only when `TCNT0` reaches `0xFF`.
- D) `TCNT0` changes on every tick, `OCR0` stays at `50`, and the Waveform Generator triggers when `TCNT0 == OCR0`.

> [!success]- Answer
> **D.** `TCNT0` is the stopwatch: it increments on each tick. `OCR0` is the alarm setting: it stays fixed at `50` until software writes a new value. When the Compare Unit detects `TCNT0 == OCR0`, it sends a compare-match event to the Waveform Generator.
> - A: This swaps the roles of `TCNT0` and `OCR0`.
> - B: `OCR0` does not count; it stores the fixed target value.
> - C: Compare events fire when `TCNT0` equals `OCR0` (here 50), not only at overflow (`0xFF`).

## 4. Timer0 registers and clock prescaler (slides 7-9)

### Q6 (slide 7)

![[cmpe453_lecture_09_lecture9_p007.jpg]]

Use the ATmega32 `TCCR0` bit map (`FOC0 = 0`, `COM01:00 = 00`). (a) What hex value selects **CTC mode** with prescaler **`clk / 64`**? (b) Which mode and clock source does `TCCR0 = 0x05` select?

- A) (a) `0x43`. (b) Normal mode, `clk / 1024`.
- B) (a) `0x43`. (b) Normal mode, `clk / 256`.
- C) (a) `0x0B`. (b) Normal mode, `clk / 1024`.
- D) (a) `0x0B`. (b) Normal mode, `clk / 256`.

> [!success]- Answer
> **C.** (a) CTC mode needs `WGM00 = 0` (bit 6) and `WGM01 = 1` (bit 3). Prescaler `clk / 64` needs `CS02:00 = 011` (bits 2:0). Together: `0b00001011` = `0x0B`.
> (b) `0x05` = `0b00000101`: `WGM00 = 0, WGM01 = 0` (Normal mode) and `CS02:00 = 101` (`clk / 1024`).
> - A: `0x43` = `0b01000011` sets `WGM00` (bit 6) instead of `WGM01` (bit 3), which selects Phase-Correct PWM instead of CTC.
> - B: Both slips: `WGM00` is set instead of `WGM01`, and `clk / 256` is `100` (`0x04`), not `101` (`0x05`).
> - D: (a) is right, but `CS02:00 = 101` (`0x05`) is `clk / 1024`, while `clk / 256` is `100` (`0x04`).

### Q7 (slide 8)

An AVR runs with a $16\ \text{MHz}$ crystal and Timer0 uses prescaler `clk / 64`. (a) What is the timer tick period $T_{\text{timer}}$? (b) What is the longest delay an 8-bit timer can make in one overflow round starting from `TCNT0 = 0`?

- A) (a) $4\ \mu\text{s}$. (b) $1.024\ \text{ms}$.
- B) (a) $4\ \mu\text{s}$. (b) $1.020\ \text{ms}$.
- C) (a) $0.25\ \mu\text{s}$. (b) $1.024\ \text{ms}$.
- D) (a) $0.25\ \mu\text{s}$. (b) $1.020\ \text{ms}$.

> [!success]- Answer
> **A.** (a) $f_{\text{timer}} = 16\ \text{MHz} / 64 = 250\ \text{kHz}$, so $T_{\text{timer}} = 1 / 250\ \text{kHz} = 4\ \mu\text{s}$.
> (b) Starting from `0`, an 8-bit timer overflows after 256 ticks: $256 \times 4\ \mu\text{s} = 1024\ \mu\text{s} = 1.024\ \text{ms}$.
> - B: (a) is right, but $255 \times 4\ \mu\text{s} = 1.020\ \text{ms}$ forgets the 256th tick when `TCNT0` wraps from `255` to `0`.
> - C: (b) is right, but $0.25\ \mu\text{s}$ comes from $64 / 16 = 4\ \text{MHz}$ inverted ($1 / 4\ \text{MHz}$), instead of $16\ \text{MHz} / 64 = 250\ \text{kHz}$.
> - D: Both slips: wrong tick period and multiplying by 255 instead of 256.

### Q8 (slide 9)

![[cmpe453_lecture_09_lecture9_p009.jpg]]

Look at the ATmega32 `TIFR` register. (a) What are the hex masks of `TOV0` and `OCF0`? (b) Which line clears `TOV0` once it becomes `1`?

- A) (a) `TOV0 = 0x02`, `OCF0 = 0x01`. (b) `TIFR = 0x00;`
- B) (a) `TOV0 = 0x01`, `OCF0 = 0x02`. (b) `TIFR = 0x00;`
- C) (a) `TOV0 = 0x02`, `OCF0 = 0x01`. (b) `TIFR = 0x01;`
- D) (a) `TOV0 = 0x01`, `OCF0 = 0x02`. (b) `TIFR = 0x01;`

> [!success]- Answer
> **D.** (a) In `TIFR`, bit 0 is `TOV0` (mask `0x01`) and bit 1 is `OCF0` (mask `0x02`).
> (b) On the AVR, interrupt flag bits are cleared by writing a **1** to the bit: `TIFR = 0x01;`.
> - A: Both parts are wrong: bit 0 and bit 1 are swapped, and writing `0` does not clear an AVR flag.
> - B: (a) is right, but writing `0` leaves `TOV0` at `1`.
> - C: (b) is right, but `TOV0` is bit 0 (`0x01`) and `OCF0` is bit 1 (`0x02`), not the other way around.

## 5. Normal mode and the three ATmega timers (slides 10-12)

### Q9 (slide 10)

![[cmpe453_lecture_09_lecture9_p010.jpg]]

Timer0 runs in Normal mode starting from `TCNT0 = 0`, with $f_{\text{XTAL}} = 8\ \text{MHz}$ and prescaler `clk / 8`. Suppose `OCR0` holds `100`. (a) How much time passes between two consecutive overflows? (b) Does `TCNT0` reset to `0` when it reaches `OCR0 = 100`?

- A) (a) $256\ \mu\text{s}$. (b) No, it keeps counting to `0xFF` and wraps to `0`.
- B) (a) $256\ \mu\text{s}$. (b) Yes, it clears to `0` at `100`.
- C) (a) $101\ \mu\text{s}$. (b) No, it keeps counting to `0xFF` and wraps to `0`.
- D) (a) $101\ \mu\text{s}$. (b) Yes, it clears to `0` at `100`.

> [!success]- Answer
> **A.** Timer clock period $T_{\text{timer}} = 8 / (8 \times 10^6\ \text{Hz}) = 1\ \mu\text{s}$.
> (a) In Normal mode, `TCNT0` always counts all 256 states (`0x00` to `0xFF`) and wraps to `0`, taking $256 \times 1\ \mu\text{s} = 256\ \mu\text{s}$.
> (b) Clearing `TCNT0` on `OCR0` happens only in CTC mode, not in Normal mode.
> - B: (a) is right, but Normal mode does not reset at `OCR0`.
> - C: (b) is right, but $101\ \mu\text{s}$ is the CTC period $(100 + 1) \times 1\ \mu\text{s}$, which contradicts (b).
> - D: Both parts describe CTC mode (`OCR0 = 100`), not Normal mode.

### Q10 (slide 11)

![[cmpe453_lecture_09_lecture9_p011.jpg]]

Use the ATmega timer summary on slide 11. At $f_{\text{XTAL}} = 8\ \text{MHz}$ with no prescaler ($T = 0.125\ \mu\text{s}$): (a) Which timer is 16-bit and how many `OCR` registers does it have? (b) How long is one full overflow of that 16-bit timer starting from `0`?

- A) (a) Timer1, with 1 `OCR` register. (b) $8.192\ \text{ms}$.
- B) (a) Timer1, with 2 `OCR` registers. (b) $32\ \mu\text{s}$.
- C) (a) Timer1, with 2 `OCR` registers. (b) $8.192\ \text{ms}$.
- D) (a) Timer1, with 1 `OCR` register. (b) $32\ \mu\text{s}$.

> [!success]- Answer
> **C.** (a) Timer1 is the 16-bit timer ($2^{16} = 65,536$ steps) and has two compare registers: `OCR1A` and `OCR1B`.
> (b) Full overflow $= 65,536 \times 0.125\ \mu\text{s} = 8192\ \mu\text{s} = 8.192\ \text{ms}$.
> - A: (b) is right, but Timer1 has two compare registers (`OCR1A`, `OCR1B`), not one (Timer0 and Timer2 have one each on ATmega32).
> - B: (a) is right, but $32\ \mu\text{s}$ ($256 \times 0.125\ \mu\text{s}$) is the overflow time of an 8-bit timer (Timer0 or Timer2).
> - D: Both parts describe an 8-bit timer's single `OCR` and $32\ \mu\text{s}$ overflow time.

### Q11 (slide 12)

![[cmpe453_lecture_09_lecture9_p012.jpg]]

Slide 12 contains a copy-paste error about `TCCRn` and shows how `OCF0` works. Which statement is completely accurate?

- A) `TCCRn` counts up on every pulse, and `OCF0` is set when `TCNT0` overflows from `0xFF` to `0x00`.
- B) `TCCRn` counts up on every pulse, and `OCF0` is set when `TCNT0 == OCR0`.
- C) `TCCRn` configures the timer mode and clock source (it does not count), and `OCF0` is set when `TCNT0 == OCR0`.
- D) `TCCRn` configures the timer mode and clock source (it does not count), and `OCF0` is set when `TCNT0` overflows from `0xFF` to `0x00`.

> [!success]- Answer
> **C.** `TCCRn` is the control register (resets to 0, selects mode and clock source); `TCNTn` is the register that counts up. The comparator sets `OCF0 = 1` when `TCNT0 == OCR0`.
> - A: Both parts are wrong: it repeats the slide error about `TCCRn` and confuses `OCF0` with `TOV0`.
> - B: The `OCF0` part is right, but it repeats the slide error that `TCCRn` counts up.
> - D: The `TCCRn` part is right, but overflow sets `TOV0`, not `OCF0`.

## 6. Programming Timer0 in Normal mode (slides 13-15)

### Q12 (slide 13)

In the 6-step Normal-mode delay procedure on slide 13, what happens if you keep Steps 1 to 4 and Step 6, but **forget Step 5** (clearing `TOV0`)?

- A) The first delay hangs forever because `TOV0` never becomes `1`.
- B) Every delay becomes twice as long because `TCNT0` has to overflow twice.
- C) The timer stops working after the first call because `TCCR0 = 0;` cannot be undone while `TOV0` is `1`.
- D) The first delay works, but every later call exits the wait loop immediately with almost zero delay.

> [!success]- Answer
> **D.** After the first overflow, `TOV0` stays `1`. On the second call, `while ((TIFR & 0x01) == 0);` immediately sees `TOV0 == 1`, exits at once, and returns without waiting for the timer to count.
> - A: Before the first call `TOV0` is `0`, so the first delay counts and sets `TOV0 = 1` normally.
> - B: Leaving `TOV0 = 1` makes the check pass immediately; it does not require a second overflow.
> - C: Writing `TCCR0` still starts the timer even if `TOV0` is `1`, but the wait loop never waits because the flag is already set.

### Q13 (slide 14)

![[cmpe453_lecture_09_lecture9_p014.jpg]]

Look at `T0Delay()` on slide 14 (`TCNT0 = 0x20; TCCR0 = 0x01; ...`). Assume $\text{XTAL} = 8\ \text{MHz}$ (no prescaler, $T = 0.125\ \mu\text{s}$). (a) How many timer ticks pass until overflow, and what is the delay? (b) Which line clears `TOV0` after the overflow?

- A) (a) 224 ticks ($28\ \mu\text{s}$). (b) `TIFR = 0x0;`
- B) (a) 224 ticks ($28\ \mu\text{s}$). (b) `TIFR = 0x1;`
- C) (a) 236 ticks ($29.5\ \mu\text{s}$). (b) `TIFR = 0x1;`
- D) (a) 236 ticks ($29.5\ \mu\text{s}$). (b) `TIFR = 0x0;`

> [!success]- Answer
> **B.** (a) `0x20` in decimal is $2 \times 16 = 32$. Ticks until overflow $= 256 - 32 = 224$ ticks (`0xE0`). At $8\ \text{MHz}$, $224 \times 0.125\ \mu\text{s} = 28\ \mu\text{s}$.
> (b) AVR interrupt flags are cleared by writing a **1** to the flag bit: `TIFR = 0x1;`.
> - A: (a) is right, but writing `0` does not clear `TOV0`; AVR flags are write-1-to-clear.
> - C: (b) is right, but (a) reads `0x20` as decimal `20` ($256 - 20 = 236$, $236 \times 0.125 = 29.5\ \mu\text{s}$). `0x20` is hex 32.
> - D: Both slips: `0x20` read as decimal `20`, and writing `0` instead of `1` to clear `TOV0`.

### Q14 (slide 15)

You modify Example 2 to make a **$1\ \text{ms}$** ($1000\ \mu\text{s}$) delay with $\text{XTAL} = 8\ \text{MHz}$, Timer0 in **Normal mode**, and prescaler **`1:64`** (`CS02:00 = 011`). What values do you write to `TCNT0` and `TCCR0`?

- A) `TCNT0 = 131` (`0x83`), `TCCR0 = 0x0B`.
- B) `TCNT0 = 131` (`0x83`), `TCCR0 = 0x03`.
- C) `TCNT0 = 125` (`0x7D`), `TCCR0 = 0x0B`.
- D) `TCNT0 = 125` (`0x7D`), `TCCR0 = 0x03`.

> [!success]- Answer
> **B.** Timer tick period $T_{\text{clock}} = 64 / (8 \times 10^6\ \text{Hz}) = 8\ \mu\text{s}$.
> Ticks needed: $N = 1000\ \mu\text{s} / 8\ \mu\text{s} = 125$.
> In Normal mode, load `TCNT0 = 256 - 125 = 131` (`0x83`).
> Normal mode (`WGM00=0, WGM01=0`) + `clk / 64` (`CS02:00 = 011`) gives `TCCR0 = 0b00000011 = 0x03`.
> - A: `TCNT0` is right, but `TCCR0 = 0x0B` (`0b00001011`) has `WGM01 = 1`, which is CTC mode, not Normal mode.
> - C: Both slips: loading `125` directly instead of `256 - 125`, and setting `WGM01 = 1` (CTC).
> - D: `TCCR0` is right, but loading `TCNT0 = 125` gives $256 - 125 = 131$ ticks ($1.048\ \text{ms}$) instead of 125 ticks ($1\ \text{ms}$).

## 7. CTC mode: Clear Timer on Compare Match (slides 16-18)

### Q15 (slide 16)

Compare Timer0 in **Normal mode** and **CTC mode** on the ATmega32. Which statement is true about CTC mode?

- A) Software must reload `TCNT0 = 256 - N` after every round, and the match sets `TOV0` (bit 0 of `TIFR`).
- B) Hardware resets `TCNT0` to `0` after matching `OCR0`, and the match sets `TOV0` (bit 0 of `TIFR`).
- C) Hardware resets `TCNT0` to `0` after matching `OCR0`, and the match sets `OCF0` (bit 1 of `TIFR`).
- D) Software must reload `TCNT0 = 256 - N` after every round, and the match sets `OCF0` (bit 1 of `TIFR`).

> [!success]- Answer
> **C.** In CTC (Clear Timer on Compare Match) mode, `TCNT0` counts from `0` to `OCR0`, then hardware automatically clears `TCNT0` back to `0` and sets `OCF0` (bit 1 of `TIFR`, mask `0x02`).
> - A: This describes Normal mode, not CTC mode.
> - B: The auto-reset is right, but CTC sets `OCF0` (bit 1), not `TOV0` (bit 0). Unless `OCR0 = 0xFF`, `TOV0` is never reached.
> - D: The flag is right, but CTC clears `TCNT0` automatically in hardware; you do not reload `256 - N`.

### Q16 (slide 17)

In CTC mode, `TCNT0` starts at `0` and `OCR0 = 49`. How many timer clock ticks pass until `TCNT0` resets to `0` and `OCF0` becomes `1`?

- A) 50 ticks, because `TCNT0` counts `0` to `49` and needs one more clock to clear to `0` and set `OCF0`.
- B) 49 ticks, because `OCF0` is set the instant `TCNT0` reaches `49`.
- C) 206 ticks, because an 8-bit timer counts `256 - 50` steps before setting a flag.
- D) 207 ticks, because an 8-bit timer counts `256 - 49` steps before setting a flag.

> [!success]- Answer
> **A.** `TCNT0` steps through `0, 1, 2, ..., 49` (50 states). After 49 clocks `TCNT0 == 49`; on the **50th** clock it resets to `0` and sets `OCF0 = 1`. Formula: $N = \text{OCR0} + 1 = 49 + 1 = 50$.
> - B: Forgets the `+1` clock needed to clear `TCNT0` from `49` back to `0`.
> - C: Uses the Normal-mode subtraction (`256 - 50`), which does not apply to CTC mode.
> - D: Uses the Normal-mode formula (`256 - 49`) on `OCR0`, mixing up Normal and CTC modes.

### Q17 (slide 18)

![[cmpe453_lecture_09_lecture9_p018.jpg]]

Repeat Example 3 ($\text{XTAL} = 8\ \text{MHz}$, no prescaler, $T = 0.125\ \mu\text{s}$, CTC mode) with `OCR0 = 39`. Pin `PB3` (`OC0`) toggles on every compare match as shown in the diagram. (a) What is the delay per compare match? (b) What is the frequency of the square wave on `PB3`?

- A) (a) $4.875\ \mu\text{s}$. (b) $200\ \text{kHz}$.
- B) (a) $5\ \mu\text{s}$. (b) $200\ \text{kHz}$.
- C) (a) $5\ \mu\text{s}$. (b) $100\ \text{kHz}$.
- D) (a) $4.875\ \mu\text{s}$. (b) $100\ \text{kHz}$.

> [!success]- Answer
> **C.** (a) Ticks per compare match $= \text{OCR0} + 1 = 39 + 1 = 40$. Delay $= 40 \times 0.125\ \mu\text{s} = 5\ \mu\text{s}$.
> (b) Each toggle is half a period, so the full period is $T = 2 \times 5\ \mu\text{s} = 10\ \mu\text{s}$, giving $f = 1 / 10\ \mu\text{s} = 100\ \text{kHz}$.
> - A: Uses `39` ticks instead of `40` ($39 \times 0.125 = 4.875\ \mu\text{s}$) and forgets the factor of 2 for the full square-wave period ($1 / 5\ \mu\text{s} = 200\ \text{kHz}$).
> - B: (a) is right, but $200\ \text{kHz} = 1 / 5\ \mu\text{s}$ is the toggle rate, not the square-wave frequency (one full cycle needs two toggles: low + high).
> - D: (b) is right, but (a) forgets the `+1` in `OCR0 + 1` ($39 \times 0.125 = 4.875\ \mu\text{s}$).

## 8. Example 4: 25.6 ms delay in CTC mode (slides 19-20)

### Q18 (slide 19)

![[cmpe453_lecture_09_lecture9_p019.jpg]]

In `T0Delay()` on slide 19, suppose all compile errors (`Void`, `TCNT`, missing semicolons on `DDRB` and `TCCR0`) are fixed, **except** that the semicolon at the end of `while((TIFR & 0x2)==0)` is still missing, so the code reads:

```c
while ((TIFR & 0x2) == 0)
  TCCR0 = 0;
TIFR = 0x02;
```

What happens when `T0Delay()` runs?

- A) `TCCR0 = 0;` runs inside the `while` loop, stops the timer at once, and the loop hangs forever.
- B) `TCCR0 = 0;` runs only after `OCF0` becomes `1`, so the delay works normally.
- C) The timer counts to `0xFF` instead of `199`, giving a longer delay of $32.768\ \text{ms}$.
- D) `TIFR = 0x02;` never runs because `0x02` tests `TOV0` instead of `OCF0`.

> [!success]- Answer
> **A.** Without a semicolon after the `while` condition, `TCCR0 = 0;` becomes the loop body. Right after starting the timer, `OCF0` is `0`, so the condition is true and `TCCR0 = 0;` stops the timer immediately. Because the timer is stopped, `OCF0` never becomes `1` and the `while` loop never ends.
> - B: That is what happens only when a `;` terminates the `while` statement.
> - C: Stopping the timer (`TCCR0 = 0;`) disconnects the clock; it does not switch to Normal mode and keep counting.
> - D: Bit 1 (`0x02`) is indeed `OCF0`, not `TOV0` (which is `0x01`). `TIFR = 0x02;` is never reached because of the infinite loop, not because of the mask.

### Q19 (slide 20)

![[cmpe453_lecture_09_lecture9_p020.jpg]]

Redesign Example 4 for a **$4\ \text{ms}$** delay with $\text{XTAL} = 8\ \text{MHz}$, Timer0 in **CTC mode**, and prescaler **`1:256`**. Using the ATmega32 `TCCR0` bit map, what values do you write to `OCR0` and `TCCR0`?

- A) `OCR0 = 125`, `TCCR0 = 0x0C`.
- B) `OCR0 = 124`, `TCCR0 = 0x0C`.
- C) `OCR0 = 125`, `TCCR0 = 0x04`.
- D) `OCR0 = 124`, `TCCR0 = 0x04`.

> [!success]- Answer
> **B.** Timer tick period $T_{\text{clock}} = 256 / (8 \times 10^6\ \text{Hz}) = 32\ \mu\text{s}$.
> Ticks needed: $N = 4000\ \mu\text{s} / 32\ \mu\text{s} = 125$. In CTC mode, `OCR0 = N - 1 = 125 - 1 = 124`.
> For `TCCR0`: CTC (`WGM00 = 0`, `WGM01 = 1` at bit 3) + prescaler `256` (`CS02:00 = 100` at bits 2:0) gives `0b00001100 = 0x0C`.
> - A: `TCCR0` is right, but `OCR0 = 125` gives $125 + 1 = 126$ ticks ($4.032\ \text{ms}$), forgetting to subtract 1.
> - C: Both slips: forgetting `- 1` on `OCR0`, and leaving `WGM01 = 0` (`0x04` is Normal mode, not CTC).
> - D: `OCR0` is right, but `TCCR0 = 0x04` (`0b00000100`) selects Normal mode instead of CTC mode (`WGM01` bit 3 is 0).

## 9. Programming Timer0 as a counter and Example 5 (slides 21-24)

### Q20 (slide 21)

Timer0 is configured as a counter with external pulses wired to pin `T0` (`PB0` on ATmega32). Which `CS02:00` settings select external clocking on `T0`, and what is the difference between them?

- A) `001` (no prescaler) and `010` (`clk / 8`): they select whether external pulses are divided by 1 or by 8.
- B) `100` (falling edge) and `101` (rising edge): they pick the active edge on `T0`.
- C) `110` (high level) and `111` (low level): they count continuously while `T0` is held at that logic level.
- D) `110` (falling edge) and `111` (rising edge): they pick which voltage transition on `T0` increments `TCNT0`.

> [!success]- Answer
> **D.** In `TCCR0`, `CS02:00 = 110` clocks Timer0 on every **falling edge** on `T0`, and `CS02:00 = 111` clocks Timer0 on every **rising edge** on `T0`.
> - A: `001` through `101` all use the internal system clock with prescalers; external `T0` pulses bypass the prescaler.
> - B: `100` is internal `clk / 256` and `101` is internal `clk / 1024`.
> - C: `110` and `111` are edge-triggered (falling and rising), not level-triggered.

### Q21 (slides 22-23)

![[cmpe453_lecture_09_lecture9_p023.jpg]]

In Example 5, you feed a 1 Hz clock into pin `T0`, keep Normal mode, and change the counter to count **rising edges** instead of falling edges. (a) What hex value do you write to `TCCR0`? (b) Starting from `0`, how many seconds pass until `PORTD` increments from `0x00` to `0x01`?

- A) (a) `0x06`. (b) 256 s.
- B) (a) `0x06`. (b) 255 s.
- C) (a) `0x07`. (b) 256 s.
- D) (a) `0x07`. (b) 255 s.

> [!success]- Answer
> **C.** (a) Normal mode (`WGM00 = 0, WGM01 = 0`) + external clock on rising edge (`CS02:00 = 111`) gives `TCCR0 = 0b00000111 = 0x07`.
> (b) `TCNT0` counts `0` to `255` and sets `TOV0 = 1` on the **256th** rising edge (when it wraps `0xFF` to `0x00`). At 1 Hz (1 edge per second), `PORTD` increments after 256 s.
> - A: (b) is right, but `0x06` (`110`) counts **falling** edges, not rising edges.
> - B: Both slips: `0x06` is falling edge, and 255 s reaches `TCNT0 = 0xFF` without overflowing yet.
> - D: (a) is right, but at 255 s `TCNT0` is `0xFF` and `TOV0` is still `0`; overflow occurs on the 256th pulse.

### Q22 (slide 24)

![[cmpe453_lecture_09_lecture9_p024.jpg]]

Trace Example 5 starting from `TCNT0 = 0x00` and `PORTD = 0x00`. (a) After **600** falling edges on `T0`, what hex values are on `PORTD` and `PORTC`? (b) What happens if you delete `TIFR = 0x1 << TOV0;`?

- A) (a) `PORTD = 0x02`, `PORTC = 0x58`. (b) After the first overflow, `PORTD` increments continuously at CPU speed.
- B) (a) `PORTD = 0x02`, `PORTC = 0x58`. (b) After the first overflow, `PORTD` stops at `0x01` and never increments again.
- C) (a) `PORTD = 0x02`, `PORTC = 0x88`. (b) After the first overflow, `PORTD` increments continuously at CPU speed.
- D) (a) `PORTD = 0x02`, `PORTC = 0x88`. (b) After the first overflow, `PORTD` stops at `0x01` and never increments again.

> [!success]- Answer
> **A.** (a) $600 = 2 \times 256 + 88$. So `PORTD = 2 = 0x02` (two overflows) and `PORTC = 88 = 0x58` ($5 \times 16 + 8 = 88$). Combined: `0x0258` = 600.
> (b) Without clearing `TOV0`, the flag stays `1` forever after the first overflow. Every turn of `while (1)` exits the `do-while` loop immediately and executes `PORTD++` at full CPU speed.
> - B: (a) is right, but leaving `TOV0 = 1` makes the `while ((TIFR & (1 << TOV0)) == 0)` test false right away, so `PORTD++` runs repeatedly instead of stopping.
> - C: (b) is right, but `0x88` writes decimal `88` directly as hex (`0x88` = 136, which would mean $2 \times 256 + 136 = 648$).
> - D: Both slips: decimal `88` written as `0x88`, and wrong behaviour when `TOV0` is not cleared.
