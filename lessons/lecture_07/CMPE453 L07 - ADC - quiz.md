---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L07 - ADC
type: quiz
questions: 36
---

# CMPE453 L07 - ADC - quiz

Lesson note: [[CMPE453 L07 - ADC]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. Why an ADC, and where it sits (slides 2-3)

### Q1 (slide 2)

A pressure sensor outputs $0\text{ to }50\text{ mV}$, while the ADC accepts $0\text{ to }5\text{ V}$. Fill in the blanks: the signal-conditioning amplifier must have a voltage gain of `_____`, and without signal conditioning the sensor uses only `_____` % of the ADC input range.

> [!success]- Answer
> - Convert full-scale sensor output to volts: $50\text{ mV} = 0.05\text{ V}$.
> - Required amplifier gain: $G = V_{\text{ADC,max}} / V_{\text{sensor,max}} = 5\text{ V} / 0.05\text{ V} = \mathbf{100}$ (check: half pressure $25\text{ mV} \times 100 = 2.5\text{ V}$).
> - Fraction of range used without amplification: $0.05\text{ V} / 5\text{ V} = 0.01 = \mathbf{1\%}$ (wasting ~99% of the ADC codes).

### Q2 (slide 3)

![[cmpe453_lecture_7_lecture7_adc_p003.jpg]]

The figure omits one of the three signal-chain stages from slide 2: **signal conditioning**. State between which two blocks signal conditioning belongs, and identify which of the blocks shown (`sensor`, `ADC`, `CPU`, `display`) reside inside the `ATmega328P` chip on an Arduino Uno.

> [!success]- Answer
> - **Position:** Signal conditioning sits on the analog voltage path **between the sensor and the ADC**, because it must scale/filter the analog voltage into $[0, V_{ref}]$ before digitization.
> - **Inside `ATmega328P`:** Both the **ADC** (on-chip peripheral) and the **CPU** live inside the microcontroller chip; only the sensor, conditioning stage, and display are external.

## 2. Resolution, step size, conversion time and V_ref (slides 4-5)

### Q3 (slide 4, block diagram)

Fill in the blanks for a 12-bit ADC: its 12 parallel digital output lines are named from `_____` (LSB) to `_____` (MSB), and its digital output codes span from `_____` to `_____`.

> [!success]- Answer
> - Output lines are zero-indexed like binary bit positions: **`D0` (LSB) to `D11` (MSB)**.
> - Total distinct codes: $2^{12} = 4096$, starting at **`0`** and ending at $2^{12} - 1 = \mathbf{4095}$ (`0xFFF`).

### Q4 (slide 4, table)

Using $\text{step size} = V_{ref} / 2^n$ with $V_{ref} = 3.3\text{ V}$: (a) calculate the step size for a 10-bit ADC, and (b) calculate the 12-bit step size and state by what factor increasing from 10 to 12 bits reduces the step size.

> [!success]- Answer
> - **(a) 10-bit ($2^{10} = 1024$):** $\text{step size} = 3.3\text{ V} / 1024 = 0.003223\text{ V} = \mathbf{3.22\text{ mV}}$.
> - **(b) 12-bit ($2^{12} = 4096$):** $\text{step size} = 3.3\text{ V} / 4096 = 0.000806\text{ V} = \mathbf{0.81\text{ mV}}$.
> - **Reduction factor:** Adding 2 bits multiplies the number of steps by $2^2 = \mathbf{4}$, making the step size **$4\times$ smaller**.

### Q5 (slide 5, conversion time)

An ADC requires 13 ADC clock cycles per conversion. Compute the single-conversion time at (a) $200\text{ kHz}$ and (b) $50\text{ kHz}$, and name which of the three conversion-time factors (clock source, conversion method, technology) was changed.

> [!success]- Answer
> - **(a) At $200\text{ kHz}$:** $T_{ADC} = 1 / 200\,000\text{ Hz} = 5\ \mu\text{s} \implies t_{\text{conv}} = 13 \times 5\ \mu\text{s} = \mathbf{65\ \mu\text{s}}$.
> - **(b) At $50\text{ kHz}$:** $T_{ADC} = 1 / 50\,000\text{ Hz} = 20\ \mu\text{s} \implies t_{\text{conv}} = 13 \times 20\ \mu\text{s} = \mathbf{260\ \mu\text{s}}$.
> - **Changed factor:** Only the **clock source** (frequency) changed; the 13-cycle SAR method and silicon technology remained identical.

### Q6 (slide 5, V_ref)

A $0\text{ to }1\text{ V}$ sensor feeds a 10-bit ADC ($\text{ADC} = \lfloor V_{in} \cdot 1024 / V_{ref} \rfloor$). Compute how many digital codes the sensor spans with $V_{ref} = 5\text{ V}$ versus $V_{ref} = 1.024\text{ V}$, and state the engineering trade-off of choosing $V_{ref} = 1.024\text{ V}$.

> [!success]- Answer
> - **With $V_{ref} = 5\text{ V}$:** $\text{step} = 5 / 1024 = 4.883\text{ mV}$; max code $= \lfloor 1 \cdot 1024 / 5 \rfloor = \lfloor 204.8 \rfloor = 204 \implies$ **205 codes** (`0..204`).
> - **With $V_{ref} = 1.024\text{ V}$:** $\text{step} = 1.024 / 1024 = 1.000\text{ mV}$; max code $= 1 / 0.001 = 1000 \implies$ **1001 codes** (`0..1000`, nearly $5\times$ finer).
> - **Trade-off:** Lowering $V_{ref}$ narrows the measurable input range to $[0, 1.024\text{ V}]$ — any input above $1.024\text{ V}$ saturates at `1023` and cannot be measured.

## 3. The digital output formula (slide 6)

### Q7 (slide 6)

An 8-bit ADC with $V_{ref} = 2.56\text{ V}$ outputs $D_{out} = \lfloor V_{in} \cdot 256 / V_{ref} \rfloor$ as `D7..D0` (MSB first). (a) Compute binary `D7..D0` for $V_{in} = 0.85\text{ V}$. (b) For $V_{in} = 1.234\text{ V}$, compute the code, the reconstructed voltage, and the quantisation error.

> [!success]- Answer
> - **Step size:** $2.56\text{ V} / 256 = 0.01\text{ V} = 10\text{ mV}$.
> - **(a) $V_{in} = 0.85\text{ V}$:** $D_{out} = \lfloor 0.85 / 0.01 \rfloor = 85 = 64 + 16 + 4 + 1 =$ **`01010101`** (`0x55`).
> - **(b) $V_{in} = 1.234\text{ V}$:** $D_{out} = \lfloor 1.234 / 0.01 \rfloor = \lfloor 123.4 \rfloor = \mathbf{123}$ (`01111011`); reconstructed $V = 123 \times 0.01 = \mathbf{1.23\text{ V}}$, quantisation error $= 1.234 - 1.23 = \mathbf{4\text{ mV}}$.

## 4. The analog input pins (slide 7)

### Q8 (slide 7)

On an Arduino Uno (`ATmega328P`), a sensor is wired to `A4` while an LM75 temperature sensor uses the I2C bus. Fill in the blanks: `A4` is port pin `_____` (channel `ADC4`, DIP pin `_____`), which conflicts with I2C line `_____`. Also explain why `A0` and `A1` cannot be sampled at the exact same instant.

> [!success]- Answer
> - **Pin identity & conflict:** `A4` = **`PC4`** (`ADC4`, 28-pin DIP pin **27**), which doubles as TWI/I2C **`SDA`** (`PC5`/`A5` is `SCL`), so the analog sensor must move to `A0`–`A3`.
> - **Sequential conversion:** The `ATmega328P` has only **one physical ADC** and one result register behind a multiplexer (`MUX`), so channels are selected and converted one at a time.

## 5. Successive approximation (slides 8-31)

### Q9 (slide 8)

How many comparator decisions does a 10-bit successive-approximation (SAR) ADC execute per conversion, does that count depend on $V_{in}$, and how does it compare with the worst-case count of a linear ramp ADC?

> [!success]- Answer
> - **SAR count:** Exactly **10 comparisons** — one per bit from MSB (`bit 9`) down to LSB (`bit 0`).
> - **Input independence:** The count is **identical for every $V_{in}$** (SAR never stops early; every bit must be resolved).
> - **Linear ramp comparison:** A linear count-up converter requires up to $2^{10} = \mathbf{1024}$ comparisons ($\approx 100\times$ slower).

### Q10 (slide 9)

A 4-bit SAR ADC has $\text{step size} = 0.5\text{ V}$. Using $\text{step size} = V_{ref} / 2^n$ and $V_{DAC} = \text{SAR} \cdot \text{step size}$, compute (a) $V_{ref}$, (b) $V_{DAC}$ for the initial trial `1000`, and (c) $V_{DAC}$ for `0110`.

> [!success]- Answer
> - **(a) Full-scale reference:** $V_{ref} = 2^4 \times 0.5\text{ V} = 16 \times 0.5\text{ V} = \mathbf{8\text{ V}}$ (always $2^n$, not max code 15).
> - **(b) Trial `1000` (decimal 8):** $V_{DAC} = 8 \times 0.5\text{ V} = \mathbf{4\text{ V}}$ (exact midpoint $V_{ref} / 2$).
> - **(c) Trial `0110` (decimal $4 + 2 = 6$):** $V_{DAC} = 6 \times 0.5\text{ V} = \mathbf{3\text{ V}}$.

### Q11 (slides 10-12)

A 4-bit SAR trace ($\text{step} = 1\text{ V}$, $V_{ref} = 16\text{ V}$) starts with `Index = 3`, `SAR = 1000`, and $V_{in} = 11.2\text{ V}$. Explain why `SAR` always starts at `1000`, and state which of those three starting values change if $V_{in}$ is $6.7\text{ V}$ instead.

> [!success]- Answer
> - **Why `1000`:** `1000` ($8\text{ V}$) is the exact **midpoint** of $0\text{–}16\text{ V}$ (MSB `Index = 3`), so the first comparison immediately eliminates half of all 16 codes via binary search.
> - **Changing $V_{in}$ to $6.7\text{ V}$:** **Only $V_{in}$ changes** — the SAR does not know the input beforehand, so every conversion starts at `Index = 3` and `SAR = 1000`.

### Q12 (slides 13-15)

Trace Row 1 of a 4-bit SAR ADC ($\text{step} = 1\text{ V}$) for $V_{in} = 6.7\text{ V}$ using the rule: keep tested bit `1` if $V_{in} > V_{DAC}$, else clear to `0`. Give Row 1's `SAR`, $V_{DAC}$, comparator result, and the decision on bit 3.

> [!success]- Answer
> - **Row 1 setup:** `Index = 3`, `SAR = 1000` (decimal 8) $\implies V_{DAC} = 8 \times 1\text{ V} = \mathbf{8\text{ V}}$.
> - **Comparison:** $V_{in} = 6.7\text{ V} < V_{DAC} = 8\text{ V}$ (overshoot).
> - **Decision:** Bit 3 is **cleared to `0`**, confining the search to $[0\text{ V}, 8\text{ V})$.

### Q13 (slides 16-17)

Continuing the 4-bit SAR trace for $V_{in} = 6.7\text{ V}$ ($\text{step} = 1\text{ V}$) after bit 3 was cleared to `0` in Row 1, fill in Row 2: `Index = _____`, `SAR = _____`, and $V_{DAC} = \underline{\hspace{1.8em}}\text{ V}$.

> [!success]- Answer
> - **Pointer update:** `Index` decrements by 1 from `3` to **`2`** (testing bit 2, weight $2^2 = 4$).
> - **Trial code & threshold:** With bit 3 cleared (`0`) and bit 2 staged (`1`), `SAR =` **`0100`** (decimal 4) $\implies V_{DAC} = 4 \times 1\text{ V} = \mathbf{4\text{ V}}$.

### Q14 (slides 18-20)

Continuing $V_{in} = 6.7\text{ V}$ from Row 2 (`Index = 2`, `SAR = 0100`, $V_{DAC} = 4\text{ V}$): determine the decision on bit 2, and write the next trial `SAR` and $V_{DAC}$ for Row 3.

> [!success]- Answer
> - **Bit 2 comparison:** $V_{in} = 6.7\text{ V} > V_{DAC} = 4\text{ V} \implies$ bit 2 **stays `1`**.
> - **Row 3 trial:** Staging bit 1 (`weight = 2`) onto `0100` gives `SAR = 0100 | 0010 =` **`0110`** (decimal 6) and $V_{DAC} = 6 \times 1\text{ V} = \mathbf{6\text{ V}}$.

### Q15 (slides 21-23)

![[cmpe453_lecture_7_lecture7_adc_p021.jpg]]

In the slide trace for $V_{in} = 11.2\text{ V}$, Row 3 tests `SAR = 1010` rather than `1110`. Explain why bit 2 is `0` (not a bit-shift), and fill in `Index = _____` and `Index - 1 = _____` for Row 3.

> [!success]- Answer
> - **Why `1010` (not `1110`):** Row 2 tested `1100` ($12\text{ V}$) and failed ($11.2 < 12$), so control **cleared bit 2 to `0`** (`1000`) before staging bit 1 (`0010`), yielding `1010` ($10\text{ V}$). (It is not a right shift—if $V_{in} > 12\text{ V}$, bit 2 would have stayed `1`.)
> - **Row 3 pointers:** Testing bit 1 sets **`Index = 1`** and next bit to stage **`Index - 1 = 0`**.

### Q16 (slides 24-26)

Continuing $V_{in} = 6.7\text{ V}$ ($\text{step} = 1\text{ V}$) at Row 3 (`SAR = 0110`, $V_{DAC} = 6\text{ V}$): state the decision on bit 1, and give the final Row 4 trial `SAR` and $V_{DAC}$.

> [!success]- Answer
> - **Bit 1 comparison:** $V_{in} = 6.7\text{ V} > V_{DAC} = 6\text{ V} \implies$ bit 1 **stays `1`**.
> - **Row 4 trial:** Staging LSB bit 0 (`weight = 1`) onto `0110` gives **`SAR = 0111`** (decimal 7) and $V_{DAC} = 7 \times 1\text{ V} = \mathbf{7\text{ V}}$.

### Q17 (slides 27-29)

![[cmpe453_lecture_7_lecture7_adc_p029.jpg]]

In the last row of the slide trace, `Index = 0`, `Index - 1 = -1`, and the notation below reads `101x`. Explain both (a) what `Index - 1 = -1` signifies for the SAR algorithm, and (b) what `101x` represents.

> [!success]- Answer
> - **(a) Meaning of `Index - 1 = -1`:** There is no bit below bit 0, so **no next bit is staged** — this comparison of `1011` ($11\text{ V}$) is the **last** step, and the loop terminates when `Index < 0`.
> - **(b) Meaning of `101x`:** Bits 3, 2, and 1 are permanently locked as **`101`**, while **`x`** marks bit 0 (the LSB) currently being decided by the comparator.

### Q18 (slides 30-31)

Complete the 4-bit SAR conversion for $V_{in} = 6.7\text{ V}$ ($\text{step} = 1\text{ V}$) from Row 4 (`SAR = 0111`, $V_{DAC} = 7\text{ V}$). Give the final binary code, decimal value, reconstructed voltage, and quantisation error.

> [!success]- Answer
> - **Bit 0 comparison:** $V_{in} = 6.7\text{ V} < V_{DAC} = 7\text{ V} \implies$ bit 0 is **cleared to `0`**.
> - **Final output:** Binary **`0110`** = decimal **`6`** ($6\text{ V}$), matching $\lfloor 6.7 / 1 \rfloor = 6$.
> - **Quantisation error:** $e = V_{in} - V_{\text{reconstructed}} = 6.7\text{ V} - 6\text{ V} = \mathbf{0.7\text{ V}}$ ($< 1\text{ V}$ step).

## 6. The ADC of the ATmega328P (slides 32-33)

### Q19 (slide 32)

![[cmpe453_lecture_7_lecture7_adc_p032.jpg]]

Using Figure 7-1 of the `ATmega328P` ADC, fill in the blanks: the block that performs the "SAR + Control" role from slide 9 is `_____`, the register that selects the input pin and voltage reference is `_____`, the register through which software starts a conversion is `_____`, and the two read-only result registers are `_____` and `_____`.

> [!success]- Answer
> - **SAR + Control block:** **Conversion Logic** (receives the prescaled clock, drives the 10-bit DAC, and evaluates the comparator output).
> - **Control registers:** **`ADMUX`** selects input channel and reference; **`ADCSRA`** enables and starts conversions (`ADEN`, `ADSC`).
> - **Result registers:** **`ADCH`** (high byte) and **`ADCL`** (low byte).

### Q20 (slide 33)

Using the 10-bit formula $\text{ADC} = \lfloor V_{in} \cdot 1024 / V_{ref} \rfloor$: (a) with $V_{ref} = 2.56\text{ V}$ and $V_{in} = 0.6\text{ V}$, compute the 10-bit binary output `D9..D0`; (b) with $V_{ref} = 5\text{ V}$ and $V_{in} = 3.2\text{ V}$, compute the decimal and hex ADC output and the reconstructed voltage.

> [!success]- Answer
> - **(a)** $\text{step} = 2.56 / 1024 = 2.5\text{ mV}$; $\text{ADC} = 0.6 / 0.0025 = 240 = 128 + 64 + 32 + 16 \implies$ 10-bit **`0011110000`** (`0x0F0`, padding two leading zeros for `D9:D8`).
> - **(b)** $\text{ADC} = \lfloor 3.2 \cdot 1024 / 5 \rfloor = \lfloor 655.36 \rfloor = \mathbf{655}$; hex: $655 = 2\times 256 + 8\times 16 + 15 =$ **`0x28F`**.
> - **Reconstructed voltage:** $655 \times 5 / 1024 = \mathbf{3.198\text{ V}}$ (error $= 2\text{ mV} < 4.88\text{ mV}$).

## 7. ADMUX: reference, channel and alignment (slides 34-35)

### Q21 (slide 34)

`ADMUX` bit layout: `[REFS1(7) REFS0(6) ADLAR(5) -(4) MUX3:0(3:0)]`, where `REFS1:0 = 11` selects the internal $1.1\text{ V}$ reference. Derive the binary value, hex value, and one C assignment for `ADMUX` selecting internal $1.1\text{ V}$, right-adjusted, channel `ADC2`.

> [!success]- Answer
> - **Bit fields:** `REFS1:0 = 11` (internal 1.1 V), `ADLAR = 0` (right-adjusted), bit 4 = `0`, `MUX3:0 = 0010` (`ADC2`).
> - **Binary $\to$ hex:** `0b1100_0010` = **`0xC2`**.
> - **C statement:** `ADMUX = (1 << REFS1) | (1 << REFS0) | (1 << MUX1);`

### Q22 (slide 35, channel)

Using `ADMUX` `[REFS1 REFS0 ADLAR - MUX3:0]` (`REFS1:0`: `00` AREF, `01` AVCC, `11` internal 1.1 V): (a) compute `ADMUX` in hex for `AVCC`, left-adjusted, channel `ADC5`; (b) decode `ADMUX = 0x43` into reference, alignment, and channel.

> [!success]- Answer
> - **(a) Encode:** `REFS1:0 = 01` (`AVCC`), `ADLAR = 1` (left), `b4 = 0`, `MUX3:0 = 0101` (`ADC5`) $\implies$ `0b0110_0101` = **`0x65`**.
> - **(b) Decode `0x43` = `0b0100_0011`:** `REFS1:0 = 01` (**`AVCC`**), `ADLAR = 0` (**right-adjusted**), `MUX3:0 = 0011` (**`ADC3`** = `PC3`/`A3`).

### Q23 (slide 35, ADLAR)

![[cmpe453_lecture_7_lecture7_adc_p035.jpg]]

An `ATmega328P` conversion produces the 10-bit result `0x2D7` (727). Compute the exact hex contents of `ADCH` and `ADCL` when (a) `ADLAR = 1` (left-adjusted) and (b) `ADLAR = 0` (right-adjusted).

> [!success]- Answer
> - **10-bit binary:** `0x2D7` $= \texttt{10\_1101\_0111}$ (`D9..D0`).
> - **(a) `ADLAR = 1` (left-adjusted, shifted left by 6):** `ADCH = D9..D2 = 1011_0101` = **`0xB5`** ($181 = 727 \gg 2$); `ADCL = D1 D0 000000 = 1100_0000` = **`0xC0`**.
> - **(b) `ADLAR = 0` (right-adjusted):** `ADCH = 0000_0010` = **`0x02`** (`D9:D8`); `ADCL = 1101_0111` = **`0xD7`** (`D7:D0`).

## 8. The ADC data register and the read order (slide 36)

### Q24 (slide 36)

(a) With `ADLAR = 0` and $V_{ref} = 5\text{ V}$, a program reads `ADCL = 0x9C` then `ADCH = 0x01`. Compute the 10-bit result (hex & decimal) and approximate $V_{in}$. (b) Explain what fails if a loop reads only `ADCL` and never reads `ADCH`.

> [!success]- Answer
> - **(a) 10-bit value & voltage:** `(ADCH << 8) | ADCL = 0x019C` $= 256 + 156 = \mathbf{412} \implies V_{in} \approx 412 \times 5 / 1024 = \mathbf{2.012\text{ V}}$.
> - **(b) Reading only `ADCL`:** Reading `ADCL` **locks** both ADC data registers to prevent byte tearing until `ADCH` is read; skipping `ADCH` leaves them locked permanently so new conversions never update the registers (returning the same stale low byte forever).

## 9. ADCSRA: the clock prescaler and the control bits (slides 37-38)

### Q25 (slide 37)

An `ATmega328P` board runs at $f_{CPU} = 20\text{ MHz}$. Available ADC prescalers are `/2, /4, /8, /16, /32, /64, /128`, and $f_{ADC}$ must lie in $[50, 200]\text{ kHz}$. Determine the valid prescaler (`ADPS2:0`), $f_{ADC}$, normal conversion time (13 clocks), and first conversion time (25 clocks).

> [!success]- Answer
> - **Valid divider range:** $[20\text{ MHz} / 200\text{ kHz},\ 20\text{ MHz} / 50\text{ kHz}] = [100,\ 400] \implies$ only **`/128`** (`ADPS2:0 = 111`) fits (`/64` gives $312.5\text{ kHz}$, out of spec).
> - **ADC clock & period:** $f_{ADC} = 20\text{ MHz} / 128 = \mathbf{156.25\text{ kHz}} \implies T_{ADC} = 1 / 156\,250 = 6.4\ \mu\text{s}$.
> - **Conversion times:** Normal (13 clocks) $= 13 \times 6.4\ \mu\text{s} = \mathbf{83.2\ \mu\text{s}}$; first (25 clocks) $= 25 \times 6.4\ \mu\text{s} = \mathbf{160\ \mu\text{s}}$.

### Q26 (slide 38)

`ADCSRA` bit layout is `[ADEN(7) ADSC(6) ADATE(5) ADIF(4) ADIE(3) ADPS2:0(2:0)]`, and the register currently reads `0xC7`. Decode every bit, state what `ADSC = 1` indicates right now, and give `ADCSRA` in hex immediately after the conversion completes (polling mode, no ISR).

> [!success]- Answer
> - **Decode `0xC7` = `0b1100_0111`:** `ADEN = 1` (ADC enabled), `ADSC = 1` (**conversion currently in progress**), `ADATE = 0` (single conversion), `ADIF = 0`, `ADIE = 0`, `ADPS2:0 = 111` (`/128`).
> - **After completion (no ISR):** Hardware automatically clears `ADSC` (`b6 -> 0`) and sets `ADIF` (`b4 -> 1`), leaving `0b1001_0111` = **`0x97`**.

## 10. The steps to use the ADC (slide 39)

### Q27 (slide 39)

Configure an `ATmega328P` on a $16\text{ MHz}$ Uno for: internal $1.1\text{ V}$ reference, channel `ADC1`, right-adjusted, single conversion, no interrupt, valid ADC clock ($50\text{–}200\text{ kHz}$), ADC enabled but **no conversion started yet**. Give the exact hex values of `ADMUX` and `ADCSRA`, plus the C line to start a conversion later.

> [!success]- Answer
> - **`ADMUX`:** `REFS1:0 = 11` (1.1 V), `ADLAR = 0` (right), `b4 = 0`, `MUX3:0 = 0001` (`ADC1`) $\implies$ `0b1100_0001` = **`0xC1`**.
> - **`ADCSRA`:** `ADEN = 1`, `ADSC = 0` (idle), `ADATE = 0`, `ADIF = 0`, `ADIE = 0`, `ADPS2:0 = 111` (`/128` $\to 125\text{ kHz}$ at 16 MHz) $\implies$ `0b1000_0111` = **`0x87`**.
> - **Start conversion safely:** `ADCSRA |= (1 << ADSC);` (using `|=` preserves `ADEN` and `ADPS2:0`).

## 11. Example 1: a potentiometer and eight LEDs (slides 40-41)

### Q28 (slide 40)

A potentiometer outputs $2.0\text{ V}$ into a 10-bit ADC with $V_{ref} = 5\text{ V}$, and the firmware runs:

```c
ledValue = (adcValue >> 7);
LED_PORT = 0;
for (i = 0; i <= ledValue; i++) {
    LED_PORT |= (1 << i);
}
```

Compute `adcValue`, `ledValue`, the resulting `LED_PORT` hex mask, and how many LEDs turn on.

> [!success]- Answer
> - **10-bit ADC code:** $\text{adcValue} = \lfloor 2.0 \times 1024 / 5 \rfloor = \lfloor 409.6 \rfloor = \mathbf{409}$ (`0b0110011001`).
> - **Top 3 bits:** `ledValue = 409 >> 7` = $\lfloor 409 / 128 \rfloor = \mathbf{3}$ (`0b011`).
> - **LED loop (`i = 0, 1, 2, 3`):** Sets bits `0..3` $\implies$ `LED_PORT = 0b0000_1111 = 0x0F`, so **4 LEDs** light (`PD0`–`PD3`).

### Q29 (slide 41)

In the same 8-LED bar program (`ledValue = adcValue >> 7;` and `for (i = 0; i <= ledValue; i++)`): (a) how many LEDs light for `adcValue = 100` and for `adcValue = 1023`? (b) If the shift is changed to `adcValue >> 6`, from what minimum `adcValue` (and voltage at $V_{ref} = 5\text{ V}$) do all 8 LEDs saturate ON?

> [!success]- Answer
> - **(a) LED counts:** `100 >> 7 = 0` $\implies$ loop runs once (`i = 0`) = **1 LED**; `1023 >> 7 = 7` $\implies$ loop runs for `i = 0..7` = **8 LEDs** (never 0 LEDs).
> - **(b) With `>> 6`:** Output spans `0..15`; all 8 LEDs (`PD0`–`PD7`) turn on once `ledValue == 7`, starting at $\text{adcValue} = 7 \times 64 = \mathbf{448}$.
> - **Saturation voltage:** $V_{in} = 448 \times 5 / 1024 = \mathbf{2.19\text{ V}}$ — turning the knob above $2.19\text{ V}$ causes no further change.

## 12. Example 2: two channels with the multiplexer (slides 42-44)

### Q30 (slide 42)

A two-channel light switch ($V_{ref} = 5\text{ V}$) reads `lightThreshold = 409` ($2.0\text{ V}$) from the potentiometer and runs `if (sensorValue < lightThreshold) LED_PORT = 0xff; else LED_PORT = 0x00;`. Compute `sensorValue` and the LED state (`ON` or `OFF`) when the LDR divider outputs (a) $1.5\text{ V}$ and (b) $2.4\text{ V}$.

> [!success]- Answer
> - **(a) LDR = $1.5\text{ V}$:** $\text{sensorValue} = \lfloor 1.5 \times 1024 / 5 \rfloor = \lfloor 307.2 \rfloor = \mathbf{307}$; since $307 < 409$ is true, `LED_PORT = 0xff` (**LEDs ON**).
> - **(b) LDR = $2.4\text{ V}$:** $\text{sensorValue} = \lfloor 2.4 \times 1024 / 5 \rfloor = \lfloor 491.52 \rfloor = \mathbf{491}$; since $491 < 409$ is false, `LED_PORT = 0x00` (**LEDs OFF**).

### Q31 (slide 43)

In Example 2, both the potentiometer (`lightThreshold`) and the LDR (`sensorValue`) are read inside `while (1)`. Explain why `lightThreshold` is not read just once before the loop, and calculate the total ADC conversion time per loop pass at $f_{ADC} = 125\text{ kHz}$ (13 clocks per normal conversion).

> [!success]- Answer
> - **Why read inside `while (1)`:** Reading the potentiometer on every pass lets the user adjust the brightness threshold live; reading it once during initialization would freeze `lightThreshold` until reset.
> - **Total conversion time:** One physical ADC converts the 2 channels sequentially; $T_{ADC} = 1 / 125\text{ kHz} = 8\ \mu\text{s} \implies 2 \times 13 \times 8\ \mu\text{s} = 2 \times 104\ \mu\text{s} = \mathbf{208\ \mu\text{s}}$.

### Q32 (slide 44)

`ADMUX` currently holds `0x43` (`AVCC`, `ADC3`). Trace `ADMUX = (0xf0 & ADMUX) | PC0;` (`PC0 = 0`) bit by bit to find the new `ADMUX` hex value, and explain what bug occurs if a student writes `ADMUX |= PC0;` instead.

> [!success]- Answer
> - **Step 1 (clear old channel):** `0xf0 & 0x43` = `0b1111_0000 & 0b0100_0011` = **`0b0100_0000` (`0x40`)**, preserving `REFS0 = 1` (`AVCC`) and `ADLAR = 0` while zeroing `MUX3:0`.
> - **Step 2 (insert `PC0 = 0`):** `0x40 | 0x00` = **`0x40`** (`AVCC`, channel `ADC0`).
> - **Bug with `ADMUX |= PC0;`:** OR with `0` never clears existing `1` bits, so `0x43 | 0x00 = 0x43` remains stuck on `ADC3` and measures the potentiometer twice.

## 13. Free running mode and Example 3 (slides 45-49)

### Q33 (slide 45)

To auto-trigger the ADC from Timer/Counter0 Compare Match A (`ADTS2:0 = 011` in `ADCSRB`), specify which `ADTS` bits must be set, which bit in `ADCSRA` enables hardware auto-triggering, and write both C lines.

> [!success]- Answer
> - **Trigger source (`ADCSRB`):** `ADTS2:0 = 011` sets **`ADTS1`** (bit 1) and **`ADTS0`** (bit 0) $\to$ `ADCSRB |= (1 << ADTS1) | (1 << ADTS0);`.
> - **Auto-trigger enable (`ADCSRA`):** Set **`ADATE`** (bit 5, not `ADIE` which only enables interrupts) $\to$ `ADCSRA |= (1 << ADATE);`.
> - **Note:** `OCF0A` must still be cleared after each match so subsequent Timer0 matches keep re-triggering conversions.

### Q34 (slides 46-47)

In Example 3, the ADC runs in free-running mode at $f_{ADC} = 125\text{ kHz}$ (13 clocks per conversion) while `main()` transmits one sample over USART every `200 ms`. Compute approximately how many conversions finish between two transmissions, and state which sample is actually sent.

> [!success]- Answer
> - **Time per conversion:** $13 / 125\,000\text{ Hz} = 104\ \mu\text{s} = 0.104\text{ ms}$.
> - **Conversions per `200 ms`:** $200\text{ ms} / 0.104\text{ ms} \approx \mathbf{1923}$ conversions complete between USART transmissions.
> - **Transmitted sample:** Only the **most recent** conversion sitting in `ADCH` is sent — the ADC has no FIFO queue, so the earlier ~1922 results are overwritten.

### Q35 (slide 48)

`initFreerunningADC()` executes:

```c
ADMUX  |= (1 << REFS0);
ADCSRA |= (1 << ADPS1) | (1 << ADPS0);
ADMUX  |= (1 << ADLAR);
ADCSRA |= (1 << ADEN);
ADCSRA |= (1 << ADATE);
ADCSRA |= (1 << ADSC);
```

Compute the hex values of `ADMUX` and `ADCSRA` while free-running, and explain whether explicitly clearing `ADCSRB` (`ADTS2:0 = 000`) is mandatory right after a hardware reset.

> [!success]- Answer
> - **`ADMUX`:** `REFS0` (b6) + `ADLAR` (b5) + default `ADC0` (`0000`) $\implies$ `0b0110_0000` = **`0x60`**.
> - **`ADCSRA`:** `ADEN` (b7) + `ADSC` (b6, stays `1` continuously in free-running) + `ADATE` (b5) + `ADPS1:0` (b1:0 = `11`, `/8`) $\implies$ `0b1110_0011` = **`0xE3`**.
> - **`ADCSRB` after reset:** Clearing `ADTS2:0` is **not strictly required after reset** because `ADCSRB` resets to `0x00` (`000` = free-running), though clearing it explicitly is good defensive practice if earlier code changed `ADCSRB`.

### Q36 (slide 49)

With `ADLAR = 1` and $V_{ref} = 5\text{ V}$, the firmware transmits raw `ADCH` (`D9..D2`) over USART and the laptop receives `0xB4`. Compute (a) the estimated analog voltage $V_{in}$, (b) the exact range of 10-bit ADC codes that map to `0xB4`, and (c) what goes wrong if `ADLAR` is accidentally left at `0`.

> [!success]- Answer
> - **(a) Estimated voltage:** `0xB4` $= 11 \times 16 + 4 = 180$ (8-bit scale $256$) $\implies V_{in} \approx 180 \times 5 / 256 = \mathbf{3.516\text{ V}}$.
> - **(b) Underlying 10-bit codes:** The 2 discarded LSBs `D1:D0` $\in \{0, 1, 2, 3\}$ yield $180 \times 4 + \{0..3\} =$ **`720` to `723`**.
> - **(c) If `ADLAR = 0`:** `ADCH` holds only the top 2 bits `D9:D8` (`0..3`), collapsing the plotted waveform into just 4 coarse voltage steps.
