---
course: CMPE 453 Embedded Systems
lecture: 7
title: "ADC: the analog to digital converter"
tags: [cmpe453, lecture]
slides: lectures/lecture_7/Lecture7-ADC.pdf
---
# CMPE 453 · Lecture 7 · ADC: the analog to digital converter

> [!summary] In short
> - An $n$-bit ADC maps an analog voltage into $2^n$ steps ($0$ to $2^n-1$) with $\text{step size}=V_{ref}/2^n$.
> - ATmega328P (10-bit): $\text{ADC}=\lfloor V_{in}\cdot 1024/V_{ref}\rfloor$ ($0\text{–}1023$) and $V_{in}\approx\text{ADC}\cdot V_{ref}/1024$.
> - **Successive approximation (SAR)** resolves one bit per comparison from MSB down ($n$ comparisons total).
> - Channels `ADC0`–`ADC5` = `PC0`–`PC5` = Uno `A0`–`A5`; one shared ADC behind a MUX. `ADMUX` selects reference (`REFS1:0`), alignment (`ADLAR`), and channel (`MUX3:0`).
> - `ADCSRA` controls enable (`ADEN`), start/status (`ADSC`), auto-trigger (`ADATE`), flag/interrupt (`ADIF`/`ADIE`), and prescaler (`ADPS2:0`).
> - ADC clock must stay in **50–200 kHz** (at 16 MHz only `/128` $\to 125\text{ kHz}$ fits). One conversion takes **13** ADC clocks ($104\ \mu\text{s}$; first conversion **25** clocks = $200\ \mu\text{s}$).
> - **Read `ADCL` before `ADCH`** (`ADCL` locks both bytes; `ADCH` unlocks). In avr-gcc, reading `ADC` enforces this order.

## 1. Why an ADC, and where it sits (slides 2–3)

### Slide 2 · Analog-to-digital signal chain
![[cmpe453_lecture_7_lecture7_adc_p002.jpg]]

- Digital pins only detect high/low; an ADC answers "how many volts?" through three stages: **sensor** (physical quantity $\to$ voltage) $\to$ **signal conditioning** (amplify/divide/filter into $[0, V_{ref}]$) $\to$ **ADC** (voltage $\to$ binary code).

> [!question]- Check (slide 2): A pressure sensor outputs $0\text{–}50\text{ mV}$ into a $0\text{–}5\text{ V}$ ADC. What gain must signal conditioning apply, and what is wasted if you omit it?
> Gain $=5/0.05=\mathbf{100}$ (half pressure $25\text{ mV}\to 2.5\text{ V}$). Without conditioning, the sensor spans only $1\%$ of the ADC range, wasting ~99% of the codes.

### Slide 3 · Sensor-to-display pipeline
![[cmpe453_lecture_7_lecture7_adc_p003.jpg]]

- Notice signal conditioning is omitted between sensor and ADC in the slide diagram; "digital voltage" means an $n$-bit parallel binary value.
- On the Uno, both the **ADC** and **CPU** live inside the ATmega328P chip; only sensor, conditioning, and display are external.

> [!question]- Check (slide 3): Which stage from slide 2 is missing in this diagram (and between which blocks), and which blocks shown here sit inside the ATmega328P?
> **Signal conditioning** belongs between the sensor and ADC. Both **ADC** and **CPU** are on-chip inside the ATmega328P.

## 2. Resolution, step size, conversion time and $V_{ref}$ (slides 4–5)

### Slide 4 · ADC pins, resolution and step size
![[cmpe453_lecture_7_lecture7_adc_p004.jpg]]

- An $n$-bit ADC has $n$ output lines (`D0` LSB to `D(n-1)` MSB), $2^n$ codes ($0$ to $2^n-1$), and $\text{step size}=V_{ref}/2^n$.
- **Quantisation error (beyond slides):** truncating $V_{in}/\text{step}$ leaves $0$ to $1$ step of error; max code $2^n-1$ represents $V_{ref}-\text{1 step}$ (e.g., $1023\cdot 5/1024=4.995\text{ V}$).
- Table 13-1 rounds 12-bit $5/4096=1.22\text{ mV}$ to `1.2`.

> [!question]- Check (slide 4): For $V_{ref}=3.3\text{ V}$, compute the step size and maximum output code for (a) 10-bit and (b) 12-bit resolution.
> (a) 10-bit: $3.3/1024=\mathbf{3.22\text{ mV}}$, max code **1023**. (b) 12-bit: $3.3/4096=\mathbf{0.81\text{ mV}}$, max code **4095** (2 extra bits cut the step by $4\times$).

### Slide 5 · Conversion time, sampling and $V_{ref}$
![[cmpe453_lecture_7_lecture7_adc_p005.jpg]]

- On ATmega328P $V_{ref(-)}=\text{GND}$, so lowering $V_{ref}$ shrinks both the step size and the measurable range ($V_{ref}=1.024\text{ V}$ gives $1\text{ mV/step}$ at 10 bits).
- **Sample-and-hold (beyond slides):** an internal capacitor freezes $V_{in}$ during conversion; max sampling rate $\le 1/\text{conversion time}$, and Nyquist requires $>2$ samples per highest signal period.

> [!warning] Slide error (slide 5)
> - Table 13-3 row `1.28 V` writes `1/1024 = 1.25`; it must be $1.28/1024=1.25\text{ mV}$.
> - Table 13-2 truncates instead of rounding: `11.71` ($3/256=11.719\to 11.72$), `3.90` ($1/256=3.906\to 3.91$), `15.62` ($4/256=15.625$).

> [!question]- Check (slide 5): (a) A 13-cycle ADC runs at $200\text{ kHz}$ vs $50\text{ kHz}$—find both conversion times. (b) A $0\text{–}1\text{ V}$ sensor feeds a 10-bit ADC: how many codes does it span with $V_{ref}=5\text{ V}$ vs $1.024\text{ V}$?
> (a) At $200\text{ kHz}$ ($5\ \mu\text{s}$/clk): $13\cdot 5=\mathbf{65\ \mu\text{s}}$; at $50\text{ kHz}$ ($20\ \mu\text{s}$/clk): $13\cdot 20=\mathbf{260\ \mu\text{s}}$. (b) At $5\text{ V}$: $\lfloor 1/0.004883\rfloor=204$ (~**205** codes); at $1.024\text{ V}$: $1/0.001=$ **1000** codes ($5\times$ finer).

## 3. Digital output formula (slide 6)

### Slide 6 · Converting $V_{in}$ to $D_{out}$
![[cmpe453_lecture_7_lecture7_adc_p006.jpg]]

- An $n$-bit ADC maps analog input $V_{in}$ into an integer code by floor-dividing by the step size: $D_{out}=\left\lfloor\frac{V_{in}}{\text{step size}}\right\rfloor=\left\lfloor\frac{V_{in}\cdot 2^n}{V_{ref}}\right\rfloor$, clamped to $0 \dots 2^n - 1$.
- Back-converting a digital code yields $V_{in}\approx D_{out}\cdot\text{step size}$, leaving a one-sided **quantisation error** $V_{in} - D_{out}\cdot\text{step}$ strictly below 1 step ($0 \le e < \text{step}$).

> [!question]- Check (slide 6): For an 8-bit ADC with $V_{ref}=2.56\text{ V}$ ($\text{step}=10\text{ mV}$), find binary `D7..D0` for (a) $V_{in}=0.85\text{ V}$ and (b) $V_{in}=1.234\text{ V}$, plus the reconstructed voltage and error for (b).
> - (a) $D_{out} = \lfloor 0.85 / 0.01 \rfloor = 85 = 64 + 16 + 4 + 1 =$ **`0101 0101`** (`0x55`).
> - (b) $D_{out} = \lfloor 1.234 / 0.01 \rfloor = \lfloor 123.4 \rfloor = 123 = 64 + 32 + 16 + 8 + 2 + 1 =$ **`0111 1011`** (`0x7B`).
> - Reconstructed voltage $= 123\cdot 0.01\text{ V} = \mathbf{1.23\text{ V}}$; quantisation error $= 1.234 - 1.23 = \mathbf{4\text{ mV}}$ ($< 10\text{ mV}$).

## 4. Analog input pins on ATmega328P (slide 7)

### Slide 7 · Channels ADC0–ADC5, AVCC and AREF
![[cmpe453_lecture_7_lecture7_adc_p007.jpg]]

- **28-pin Uno mapping:** `ADC0`–`ADC5` = `PC0`–`PC5` = `A0`–`A5` = chip pins **23–28**; `AVCC` = pin 20 (analog supply), `AREF` = pin 21 (external reference).
- One physical ADC and one result register serve all 6 pins through an input **MUX**—multiple channels are always converted **sequentially**, never simultaneously. `ADSC` acts as both SC and EOC.

> [!warning] Watch out (slide 7)
> `PC4` (`A4`/`ADC4`) and `PC5` (`A5`/`ADC5`) double as I2C `SDA` and `SCL`. When TWI is active, only `ADC0`–`ADC3` remain free.

> [!question]- Check (slide 7): A sensor on Uno `A4` shares the board with an I2C LM75. Give `A4`'s port pin, ADC channel, and DIP pin, explain the conflict, and state why `A0` and `A1` cannot be sampled at the exact same instant.
> `A4` = **`PC4`** = **`ADC4`** = pin **27**. It conflicts with I2C `SDA`, so move the sensor to `A0`–`A3`. Only one ADC exists behind a single MUX, so channels must be converted one after another.

## 5. Successive approximation (slides 8–31)

### Slide 8 · Successive approximation (SAR) overview
![[cmpe453_lecture_7_lecture7_adc_p008.jpg]]

- SAR performs a binary search from MSB to LSB: always exactly **$n$ comparisons** (10 for ATmega328P), versus up to $2^n=1024$ for a linear count-up converter.
- Requires $V_{in}$ to stay constant during conversion (handled by the sample-and-hold capacitor).

> [!question]- Check (slide 8): How many comparisons does a 10-bit SAR ADC perform for $V_{in}=0.1\text{ V}$ vs $V_{in}=4.9\text{ V}$, and how does that compare to worst-case linear ramp counting?
> SAR always takes **10** comparisons regardless of $V_{in}$; a linear counter takes up to $2^{10}=\mathbf{1024}$.

### Slide 9 · SAR architecture: DAC, comparator and control
![[cmpe453_lecture_7_lecture7_adc_p009.jpg]]

- Four blocks: **SAR** (current $n$-bit guess), **DAC** ($V_{DAC}=\text{SAR}\cdot\text{step}$), **Comparator** (tests $V_{in}>V_{DAC}$), and **Control** (keeps bit `1` if $V_{in}>V_{DAC}$, else clears to `0`, then sets next lower bit).
- For 4 bits with $\text{step}=1\text{ V}$, $V_{ref}=16\text{ V}$ and initial guess `1000` tests midpoint $8\text{ V}$.

> [!warning] Slide error (slides 10–31 algorithm text)
> Follow the **table**, not the literal 7-step text: Step 4 sets the next bit *before* Step 5 compares (which would wrongly test `1100` first instead of `1000`), and "Step 7: Go to Step 4" lacks a stop condition (loop ends when `Index < 0`). Also, real hardware keeps the bit on $V_{in}\ge V_{DAC}$, whereas the slides write $>$.

> [!question]- Check (slide 9): A 4-bit SAR ADC has $\text{step}=0.5\text{ V}$. Find $V_{ref}$, $V_{DAC}$ for `1000`, and $V_{DAC}$ for `0110`.
> $V_{ref}=16\cdot 0.5=\mathbf{8\text{ V}}$; `1000` (8) $\to \mathbf{4\text{ V}}$ (half-scale); `0110` (6) $\to \mathbf{3\text{ V}}$.

### Slides 10–11 · SAR trace: setup ($V_{in}=11.2\text{ V}$, Index 3)
![[cmpe453_lecture_7_lecture7_adc_p010.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p011.jpg]]

- Starts at MSB (`Index = 3`, `SAR = 1000`, $V_{DAC}=8\text{ V}$) so the first comparison halves the $0\text{–}16\text{ V}$ search space regardless of $V_{in}$.

### Slides 12–13 · SAR trace: bit 3 comparison ($11.2 > 8\text{ V}$)
![[cmpe453_lecture_7_lecture7_adc_p012.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p013.jpg]]

- Comparator sees $V_{in}=11.2\text{ V} > V_{DAC}=8\text{ V}$, so bit 3 stays `1`.

### Slides 14–15 · SAR trace: bit 3 locked and `x100` notation
![[cmpe453_lecture_7_lecture7_adc_p014.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p015.jpg]]

- `x` marks the bit currently being decided (`x100`: bit 3 pending, bit 2 staged as `1`); locking bit 3 = `1` yields next trial `1100`.

> [!question]- Check (slides 10–15): Start a 4-bit SAR trace ($\text{step}=1\text{ V}$) for $V_{in}=6.7\text{ V}$. Give row 1's SAR, $V_{DAC}$, comparison result, bit 3 decision, and row 2's trial SAR.
> Row 1: `SAR = 1000`, $V_{DAC}=8\text{ V}$. Since $6.7 < 8$, bit 3 is **cleared to 0**; staging bit 2 gives row 2 trial **`0100`** ($4\text{ V}$).

### Slides 16–17 · SAR trace: bit 2 trial (`1100` = 12 V)
![[cmpe453_lecture_7_lecture7_adc_p016.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p017.jpg]]

- `Index = 2` tests `1100` ($8+4=12\text{ V}$).

### Slides 18–19 · SAR trace: bit 2 comparison ($11.2 < 12\text{ V}$)
![[cmpe453_lecture_7_lecture7_adc_p018.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p019.jpg]]

- Since $11.2 < 12$, bit 2 overshoots and is cleared to `0` (`1x10` resolves to `1010`).

### Slides 20–21 · SAR trace: bit 1 trial (`1010` = 10 V)
![[cmpe453_lecture_7_lecture7_adc_p020.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p021.jpg]]

- `Index = 1`, `Index-1 = 0`: bit 2 was cleared, bit 1 is set $\to$ `1010` ($10\text{ V}$), never `1110`.

> [!question]- Check (slides 16–21): Continue $V_{in}=6.7\text{ V}$ from row 2 (`0100`, $V_{DAC}=4\text{ V}$). Give the decision on bit 2 and row 3's SAR and $V_{DAC}$.
> $6.7 > 4 \implies$ bit 2 **stays 1**. Setting bit 1 gives row 3 `SAR =` **`0110`**, $V_{DAC}=\mathbf{6\text{ V}}$.

### Slides 22–23 · SAR trace: bit 1 comparison ($11.2 > 10\text{ V}$)
![[cmpe453_lecture_7_lecture7_adc_p022.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p023.jpg]]

- $11.2 > 10\text{ V} \implies$ bit 1 stays `1`.

### Slides 24–25 · SAR trace: bit 1 locked, staging bit 0
![[cmpe453_lecture_7_lecture7_adc_p024.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p025.jpg]]

- Bit 1 is locked at `1` and bit 0 is staged, preparing `1011`.

### Slides 26–27 · SAR trace: bit 0 trial (`1011` = 11 V, `Index-1 = -1`)
![[cmpe453_lecture_7_lecture7_adc_p026.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p027.jpg]]

- `Index = 0`, `Index-1 = -1`: no lower bit exists to stage, marking the final comparison (`1011` = $11\text{ V}$).

> [!question]- Check (slides 22–27): Continue $V_{in}=6.7\text{ V}$ for row 3 (`0110`, $6\text{ V}$). Decide bit 1 and give row 4's SAR, $V_{DAC}$, `Index`, and `Index-1`.
> $6.7 > 6 \implies$ bit 1 **stays 1**. Row 4: `SAR =` **`0111`**, $V_{DAC}=\mathbf{7\text{ V}}$, `Index = 0`, `Index-1 = -1`.

### Slides 28–29 · SAR trace: bit 0 comparison (`101x`, $11.2 > 11\text{ V}$)
![[cmpe453_lecture_7_lecture7_adc_p028.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p029.jpg]]

- `101x` shows bits 3..1 fixed (`101`) and LSB pending; $11.2 > 11$ keeps bit 0 = `1`.

### Slides 30–31 · SAR trace: final code `1011` (11 V)
![[cmpe453_lecture_7_lecture7_adc_p030.jpg]]
![[cmpe453_lecture_7_lecture7_adc_p031.jpg]]

- Final code `1011` = $8+2+1=11\text{ V}$ (quantisation error $11.2-11=0.2\text{ V} < 1\text{ step}$).

> [!question]- Check (slides 28–31): Finish row 4 (`0111`, $7\text{ V}$) for $V_{in}=6.7\text{ V}$. Give the final binary code, decimal value, and quantisation error.
> $6.7 < 7 \implies$ bit 0 is **cleared**. Final code **`0110`** = **6** ($6\text{ V}$), error $=6.7-6=\mathbf{0.7\text{ V}}$.

## 6. ATmega328P ADC architecture and formula (slides 32–33)

### Slide 32 · ATmega328P ADC features and block diagram
![[cmpe453_lecture_7_lecture7_adc_p032.jpg]]

- 10-bit SAR ADC, 6 channels (`ADC0`–`ADC5`), result split across **`ADCL`** (low byte) and **`ADCH`** (high byte; slide writes "HSB").
- Block mapping: `ADMUX` controls both **Input MUX** and **Ref MUX** (`AVCC`, internal `1.1 V`, or external `AREF`); `ADCSRA`/`ADCSRB` control **Conversion Logic** (SAR+control) and **Clock Prescale**.

> [!warning] Watch out (slide 32)
> Keep $V_{in}\in[\text{GND}, V_{ref}]$. Voltages above $V_{ref}$ saturate at `1023`; exceeding $V_{CC}$ or going below GND can damage the pin.

> [!question]- Check (slide 32): In Figure 7-1, which register selects the input pin and reference, which block replaces "SAR + Control" from slide 9, and which two registers store the result?
> **`ADMUX`** selects input and reference; **Conversion Logic** is SAR + Control; **`ADCH`** and **`ADCL`** hold the result.

### Slide 33 · 10-bit conversion formula and example
![[cmpe453_lecture_7_lecture7_adc_p033.jpg]]

- Substituting $n = 10$ ($2^{10} = 1024$) gives the ATmega328P conversion rule $\text{ADC}=\lfloor V_{in}\cdot 1024/V_{ref}\rfloor$, where `0x000` (`0`) corresponds to GND and `0x3FF` (`1023`) corresponds to $V_{ref} - \text{1 step}$.
- Choosing $V_{ref} = 2.56\text{ V}$ yields an exact $2.5\text{ mV/step}$ ($2.56/1024$); to recover voltage in firmware, compute $V_{in}\approx\text{ADC}\cdot V_{ref}/1024$.

> [!question]- Check (slide 33): (a) With $V_{ref}=2.56\text{ V}$ and $V_{in}=0.6\text{ V}$, give 10-bit `D9..D0`. (b) With $V_{ref}=5\text{ V}$ and $V_{in}=3.2\text{ V}$, give decimal/hex ADC and reconstructed voltage.
> - (a) Step $= 2.56 / 1024 = 2.5\text{ mV}$; $\text{ADC} = 0.6 / 0.0025 = 240 = 128 + 64 + 32 + 16 =$ **`0011110000`** (`0x0F0`).
> - (b) $\text{ADC} = \lfloor 3.2\cdot 1024 / 5 \rfloor = \lfloor 655.36 \rfloor = \mathbf{655}$; hex: $655 = 2\times 256 + 8\times 16 + 15 =$ **`0x28F`**.
> - Reconstructed voltage: $655\cdot 5 / 1024 = \mathbf{3.198\text{ V}}$ (error $= 2\text{ mV} < 4.88\text{ mV}$).

## 7. ADMUX: reference, channel and alignment (slides 34–35)

### Slide 34 · `ADMUX` layout and reference selection (`REFS1:0`)
![[cmpe453_lecture_7_lecture7_adc_p034.jpg]]

- `ADMUX` (`0x7C`, resets to `0x00`): `[REFS1 REFS0 ADLAR - MUX3 MUX2 MUX1 MUX0]`.
- `REFS1:0`: `00` = external `AREF` (default), `01` = **`AVCC`** ($5\text{ V}$ on Uno, `ADMUX |= (1 << REFS0);`), `10` = reserved, `11` = internal **`1.1 V`**.

> [!warning] Watch out (slide 34)
> Never select `AVCC` or internal `1.1 V` when an external source is wired to `AREF` (internal short). After switching reference, discard the first conversion.

> [!question]- Check (slide 34): Write `ADMUX` in binary, hex, and one C line for internal $1.1\text{ V}$ reference, right-adjusted, channel `ADC2`.
> - Map `ADMUX` `b7..b0` `[REFS1, REFS0, ADLAR, -, MUX3, MUX2, MUX1, MUX0]`:
>   - `REFS1:0 = 11` (internal 1.1 V), `ADLAR = 0` (right-adjusted), `b4 = 0`, `MUX3:0 = 0010` (`ADC2`).
>   - Binary: **`1100 0010`** $\to$ hex: **`0xC2`**.
> - C line: `ADMUX = (1 << REFS1) | (1 << REFS0) | (1 << MUX1);`.

### Slide 35 · Channel select (`MUX3:0`) and alignment (`ADLAR`)
![[cmpe453_lecture_7_lecture7_adc_p035.jpg]]

- `MUX3:0` = binary channel number `0000` (`ADC0`) to `0101` (`ADC5`). Beyond slides: `1000` = internal temp sensor, `1110` = $1.1\text{ V}$, `1111` = GND.
- **`ADLAR = 0`** (right-adjusted, default): `ADCH[1:0]` = `D9:D8`, `ADCL` = `D7:D0` $\to$ read 16-bit `ADC` ($0\text{–}1023$).
- **`ADLAR = 1`** (left-adjusted): `ADCH` = `D9:D2` (top 8 bits, $0\text{–}255$), `ADCL[7:6]` = `D1:D0` $\to$ read only `ADCH` for 8-bit mode.

> [!warning] Watch out (slide 35)
> `ADC6` (`0110`) and `ADC7` exist only on 32-pin SMD packages; the 28-pin Uno chip has only `ADC0`–`ADC5`.

> [!question]- Check (slide 35): (a) Give `ADMUX` in hex for `AVCC`, left-adjusted, `ADC5`; decode `ADMUX = 0x43`. (b) For 10-bit result `0x2D7` (727), give `ADCH` and `ADCL` under `ADLAR = 0` and `ADLAR = 1`.
> - (a) `ADMUX` `b7..b0` `[REFS1, REFS0, ADLAR, -, MUX3..0]`:
>   - `AVCC` (`01`), `ADLAR=1`, `ADC5` (`0101`) $\to$ `[0, 1, 1, 0, 0, 1, 0, 1]` = `0110 0101` = **`0x65`**.
>   - `0x43` = `0100 0011` $\to$ `REFS1:0=01` (`AVCC`), `ADLAR=0` (right-adjusted), `MUX3:0=0011` (**`ADC3`** = `PC3`/`A3`).
> - (b) 10-bit `0x2D7` = `10 1101 0111` (`D9..D0`):
>   - **`ADLAR = 0`** (right): `ADCH = 0000 0010` = **`0x02`**, `ADCL = 1101 0111` = **`0xD7`**.
>   - **`ADLAR = 1`** (left, shift up by 6 into 16 bits): `ADCH = 1011 0101` = **`0xB5`** ($181 = 727 \gg 2$), `ADCL = 1100 0000` = **`0xC0`**.

## 8. ADC data registers and read order (slide 36)

### Slide 36 · `ADCL` and `ADCH` locking rule
![[cmpe453_lecture_7_lecture7_adc_p036.jpg]]

- `ADCL` (`0x78`) and `ADCH` (`0x79`) are read-only; the lower slide diagram is `ADLAR = 1` (unlabeled on slide).
- **Mandatory read order:** read **`ADCL` first, then `ADCH`**. Reading `ADCL` locks the data pair so a finishing conversion cannot tear the bytes; reading `ADCH` unlocks them.
- In avr-gcc, `uint16_t v = ADC;` reads `ADCL` then `ADCH` automatically. Under `ADLAR = 1`, reading **only `ADCH`** is valid (8-bit mode).

> [!question]- Check (slide 36): (a) With `ADLAR = 0`, `ADCL = 0x9C` and `ADCH = 0x01`: find the 10-bit value and $V_{in}$ ($V_{ref}=5\text{ V}$). (b) What breaks if a loop reads only `ADCL` and never `ADCH`?
> - (a) Combine `(ADCH << 8) | ADCL` = `0x019C` = $1\times 256 + 9\times 16 + 12 =$ **412** $\implies V_{in} \approx 412\cdot 5 / 1024 = \mathbf{2.012\text{ V}}$.
> - (b) Reading `ADCL` locks both data registers until `ADCH` is read; skipping `ADCH` keeps them locked permanently, so every subsequent read returns the same stale low byte (and discards bits 9–8).

## 9. ADCSRA: clock prescaler and control bits (slides 37–38)

### Slide 37 · ADC clock prescaler (50–200 kHz) and conversion time
![[cmpe453_lecture_7_lecture7_adc_p037.jpg]]

- Full 10-bit accuracy requires $f_{ADC}=f_{CPU}/\text{prescaler}\in\mathbf{[50, 200]\text{ kHz}}$. `ADPS2:0`: `000`/`001` = `/2` (no `/1`), `010` = `/4`, `011` = `/8`, `100` = `/16`, `101` = `/32`, `110` = `/64`, `111` = `/128`.
- **At 16 MHz (Uno):** allowed factor $\in[80, 320]$, so **only `/128` (`ADPS2:0 = 111`) fits** $\to f_{ADC}=125\text{ kHz}$ ($8\ \mu\text{s}$/cycle). Running faster degrades the lowest bits.
- **Timing (datasheet):** normal conversion = **13** ADC clocks ($104\ \mu\text{s}$, $\approx 9615\text{ sps}$, samples at 1.5 clocks); first conversion after `ADEN` = **25** clocks ($200\ \mu\text{s}$).

> [!warning] Slide error (slide 37)
> In the left table, the **8 MHz** block is off by $2\times$: correct values are `/16` = $500\text{ kHz}$, `/32` = $250\text{ kHz}$, `/64` = $125\text{ kHz}$, `/128` = $62.5\text{ kHz}$ (only `/64` and `/128` fit 50–200 kHz). Also note out-of-spec entries like `16 MHz / 64 = 250 kHz`.

> [!question]- Check (slide 37): For $f_{CPU}=20\text{ MHz}$, find the valid prescaler(s), `ADPS2:0`, $f_{ADC}$, and the normal and first conversion times.
> - Allowed divider range: $[20\text{ MHz}/200\text{ kHz},\ 20\text{ MHz}/50\text{ kHz}] = [100,\ 400] \implies$ only **`/128`** (`ADPS2:0 = 111`) fits.
> - ADC clock: $f_{ADC} = 20\text{ MHz} / 128 = \mathbf{156.25\text{ kHz}} \implies T_{ADC} = 1 / 156\,250 = 6.4\ \mu\text{s}$.
> - Normal conversion (13 clocks): $13\cdot 6.4\ \mu\text{s} = \mathbf{83.2\ \mu\text{s}}$; first conversion (25 clocks): $25\cdot 6.4\ \mu\text{s} = \mathbf{160\ \mu\text{s}}$.

### Slide 38 · `ADCSRA` control and status bits
![[cmpe453_lecture_7_lecture7_adc_p038.jpg]]

- `ADCSRA` (`0x7A`): `[ADEN ADSC ADATE ADIF ADIE ADPS2 ADPS1 ADPS0]`.
- `ADEN = 1` enables the ADC; `ADSC = 1` starts conversion and stays `1` until hardware clears it at completion (single-conversion poll idiom: `ADCSRA |= (1 << ADSC); loop_until_bit_is_clear(ADCSRA, ADSC); uint16_t v = ADC;`).
- `ADATE = 1` enables auto-triggering; `ADIF` is set by hardware on completion (cleared by ISR entry or writing `1` to `ADIF`); `ADIE = 1` enables `ADC_vect`.

> [!question]- Check (slide 38): `ADCSRA = 0xC7`. Decode every bit, state what the ADC is doing right now, and give `ADCSRA` in hex once the conversion finishes (polling, no ISR).
> - `0xC7` = `1100 0111` mapped onto `b7..b0` `[ADEN, ADSC, ADATE, ADIF, ADIE, ADPS2, ADPS1, ADPS0]`:
>   `ADEN = 1` (enabled), `ADSC = 1` (**conversion in progress**), `ADATE = 0`, `ADIF = 0`, `ADIE = 0`, `ADPS2:0 = 111` (`/128`).
> - When conversion finishes (no ISR): hardware clears `ADSC` (b6 $\to 0$) and sets `ADIF` (b4 $\to 1$) $\implies$ `[1, 0, 0, 1, 0, 1, 1, 1]` = `1001 0111` = **`0x97`**.

## 10. ADC initialization checklist (slide 39)

### Slide 39 · Six setup steps and `DIDR0`
![[cmpe453_lecture_7_lecture7_adc_p039.jpg]]

- Register map for steps I–VI: I `ADPS2:0` (`ADCSRA`), II `REFS1:0` (`ADMUX`), III `MUX3:0` (`ADMUX`), IV `ADATE` (`ADCSRA`) + `ADTS2:0` (`ADCSRB`), V `ADIE` (`ADCSRA`), VI `ADLAR` (`ADMUX`) + `DIDR0`. Remember to also set **`ADEN`** and **`ADSC`** (omitted from the numbered list).
- **`DIDR0` (`0x7E`, beyond slides):** setting `ADCnD` (bits 5..0) disconnects pin `PCn`'s digital input buffer to save power on mid-rail analog voltages (`PINC` reads 0; ADC unaffected).

> [!warning] Slide error (slide 39)
> Step I claims the prescaler defaults to "disabled i.e. no conversion." The prescaler cannot be disabled: `ADPS2:0 = 000` is `/2` ($8\text{ MHz}$ at $16\text{ MHz}$). Conversions do not run after reset because **`ADEN = 0`**.

> [!question]- Check (slide 39): Give hex values of `ADMUX` and `ADCSRA` for internal $1.1\text{ V}$ reference, `ADC1`, right-adjusted, single conversion, no interrupt, $16\text{ MHz}$ board, enabled but idle. Which C line starts a conversion without turning the ADC off?
> - **`ADMUX`** `b7..b0` `[REFS1, REFS0, ADLAR, -, MUX3, MUX2, MUX1, MUX0]`:
>   `[1, 1, 0, 0, 0, 0, 0, 1]` (`REFS1:0=11` 1.1 V, `ADLAR=0`, `MUX3:0=0001` `ADC1`) = `1100 0001` = **`0xC1`**.
> - **`ADCSRA`** `b7..b0` `[ADEN, ADSC, ADATE, ADIF, ADIE, ADPS2, ADPS1, ADPS0]`:
>   `[1, 0, 0, 0, 0, 1, 1, 1]` (`ADEN=1`, `ADSC=0` idle, `ADATE=0`, `ADIE=0`, `ADPS2:0=111` `/128` for 16 MHz) = `1000 0111` = **`0x87`**.
> - Start line: `ADCSRA |= (1 << ADSC);` (using `=` would clear `ADEN` and `ADPS2:0`).

## 11. Example 1: potentiometer and 8-LED bar (slides 40–41)

### Slide 40 · Hardware wiring and algorithm
![[cmpe453_lecture_7_lecture7_adc_p040.jpg]]

- Potentiometer wiper feeds `A0` (`PC0`/`ADC0`); 8 LEDs sit on `PORTD`.
- Extracting the top 3 MSBs (`adcValue >> 7`, equivalent to $\lfloor\text{ADC}/128\rfloor$) maps $0\text{–}1023$ into $0\text{–}7$ ($5/8=0.625\text{ V}$ per band).

> [!question]- Check (slide 40): With $V_{ref}=5\text{ V}$ and $V_{in}=2.0\text{ V}$, compute the 10-bit ADC code, `adcValue >> 7`, and how many LEDs light up under `for (i = 0; i <= ledValue; i++)`.
> - 10-bit code: $\text{ADC} = \lfloor 2.0\cdot 1024 / 5 \rfloor = \lfloor 409.6 \rfloor = \mathbf{409}$ (`0110011001`).
> - Top 3 bits: `409 >> 7` = `011` = **`3`** (also $\lfloor 409/128 \rfloor = 3$).
> - Loop `i = 0, 1, 2, 3` sets bits `0..3` $\implies$ **4 LEDs** light (`PD0`–`PD3`).

### Slide 41 · Single-conversion bar-graph code
![[cmpe453_lecture_7_lecture7_adc_p041.jpg]]

- **`initADC0()`** sets `ADMUX |= (1 << REFS0)` (`AVCC` reference, keeping default `ADC0`), `ADCSRA |= (1 << ADPS2)` (`/16` prescaler), and `ADCSRA |= (1 << ADEN)` to power on the ADC; `main()` sets `LED_DDR = 0xff` (`DDRD`).
- Inside `while (1)`, each pass triggers `ADCSRA |= (1 << ADSC)`, polls `loop_until_bit_is_clear(ADCSRA, ADSC)`, reads 16-bit `adcValue = ADC`, and scales 10 bits down to 3 bits via `ledValue = (adcValue >> 7)` (`0..7`).
- Finally, `LED_PORT = 0;` clears the bar, `for (i = 0; i <= ledValue; i++) LED_PORT |= (1 << i);` builds the contiguous LED mask, and `_delay_ms(50)` paces updates at ~20 Hz.

> [!warning] Problems in the slide program (slide 41)
> - **Wrong prescaler for 16 MHz Uno:** `(1 << ADPS2)` is `/16` ($62.5\text{ kHz}$ on Williams' 1 MHz chip, but **$1\text{ MHz}$** on 16 MHz Uno—$5\times$ over spec). Fix: `ADCSRA |= (1 << ADPS2) | (1 << ADPS1) | (1 << ADPS0);` (`/128` = $125\text{ kHz}$).
> - `i <= ledValue` lights **1 to 8 LEDs** (never 0, even at `ADC = 0`). `PD0`/`PD1` also share USART `RXD`/`TXD`.

> [!question]- Check (slide 41): (a) How many LEDs light for `ADC = 100` vs `1023`? (b) What breaks if the shift is changed to `adcValue >> 6`?
> (a) `100 >> 7 = 0` $\to$ **1 LED**; `1023 >> 7 = 7` $\to$ **8 LEDs**. (b) `>> 6` yields `0..15`, so all 8 LEDs saturate at `ledValue = 7` ($\text{ADC}=448\approx 2.19\text{ V}$) and the upper half of the pot shows no change.

## 12. Example 2: two-channel MUX light switch (slides 42–44)

### Slide 42 · LDR divider and potentiometer threshold circuit
![[cmpe453_lecture_7_lecture7_adc_p042.jpg]]

- Potentiometer on `PC3` (`ADC3`) sets a live threshold; an **LDR** (resistance drops as light increases) forms a voltage divider into `PC0` (`ADC0`).
- Because both channels share $V_{ref}$, comparing raw 10-bit codes equals comparing voltages.

> [!question]- Check (slide 42): With $V_{ref}=5\text{ V}$ and pot at $2.0\text{ V}$, compute the two codes and LED state (`sensorValue < lightThreshold` $\to$ ON) when the LDR divider outputs (a) $1.5\text{ V}$ and (b) $2.4\text{ V}$.
> Threshold $=\lfloor 2.0\cdot 1024/5\rfloor=\mathbf{409}$. (a) $1.5\text{ V}\to\mathbf{307}<409 \implies$ LEDs **ON** (`0xFF`). (b) $2.4\text{ V}\to\mathbf{491}\not<409 \implies$ LEDs **OFF** (`0x00`).

### Slide 43 · Two-channel polling loop
![[cmpe453_lecture_7_lecture7_adc_p043.jpg]]

- **Setup once**: initialize the ADC and configure Port D as LED outputs; then inside `while (1)`, sequentially read `Threshold` from the potentiometer channel (`ADC3`/`PC3`) and `sensor_value` from the LDR channel (`ADC0`/`PC0`).
- Sampling the potentiometer *inside* the loop ensures manual knob adjustments take effect immediately; comparing `sensor_value < Threshold` turns all Port D LEDs on in the dark and off in bright light ($2\times 104 = 208\ \mu\text{s}$ per pass at $125\text{ kHz}$).

> [!question]- Check (slide 43): Why must the threshold be sampled inside `while (1)` rather than once in init, and how long do the two conversions take per loop iteration at $f_{ADC}=125\text{ kHz}$ (after the first conversion)?
> Sampling inside the loop tracks live pot turns; reading once would freeze the threshold until reset. Two normal conversions take $2\times 13\times 8\ \mu\text{s}=\mathbf{208\ \mu\text{s}}$.

### Slide 44 · Channel switching mask in `readADC()`
![[cmpe453_lecture_7_lecture7_adc_p044.jpg]]

- **`ADMUX = (0xf0 & ADMUX) | channel;`** preserves the top 4 bits (`REFS1:0`, `ADLAR`) while clearing old `MUX3:0` before inserting the new channel.
- `POT = PC3` (3) and `LIGHT_SENSOR = PC0` (0) work as channel arguments because `ADCn` maps directly to `PCn`.

> [!warning] Problems in the slide program (slide 44)
> - **Prescaler `/8`** gives **$2\text{ MHz}$** on a 16 MHz Uno ($10\times$ over spec; corrupts low bits in 10-bit comparison)—set all three `ADPS` bits (`/128`).
> - Divider wiring (LDR to 5 V, fixed resistor to GND) makes brighter light give higher voltage $\to$ LEDs ON in dark, OFF in daylight; swapping them inverts logic. Without **hysteresis**, noise near threshold causes LED flicker.

> [!question]- Check (slide 44): `ADMUX` is `0x43` (`AVCC`, `ADC3`). Trace `ADMUX = (0xf0 & ADMUX) | PC0;` step by step, and explain what goes wrong if you write `ADMUX |= PC0;` instead.
> `0xf0 & 0x43 = 0x40`; `0x40 | 0 =` **`0x40`** (`AVCC`, `ADC0`). Using `ADMUX |= 0` leaves `ADMUX = 0x43`, so `MUX3:0` never clears and both calls read `ADC3`.

## 13. Free-running mode and Example 3 (slides 45–49)

### Slide 45 · `ADCSRB` and auto-trigger sources (`ADTS2:0`)
![[cmpe453_lecture_7_lecture7_adc_p045.jpg]]

- `ADCSRB` (`0x7B`): `ADTS2:0` (bits 2..0) pick the auto-trigger source when `ADATE = 1` (`000` = **free-running**, `010` = `INT0`, `011` = Timer0 Compare Match A, etc.); leave `ACME` (bit 6, analog comparator) at `0`.
- In free-running mode, write `ADSC = 1` **once**; each completed conversion automatically starts the next.

> [!question]- Check (slide 45): Which `ADTS2:0` bits select Timer/Counter0 Compare Match A as the ADC trigger, and which two control lines (`ADCSRB`, `ADCSRA`) enable it?
> `ADTS2:0 = 011`: `ADCSRB |= (1 << ADTS1) | (1 << ADTS0);` and `ADCSRA |= (1 << ADATE);` (plus `ADEN` and prescaler; note `OCF0A` must be cleared after each trigger).

### Slide 46 · Light-sensor serial plotter setup
![[cmpe453_lecture_7_lecture7_adc_p046.jpg]]

- Connects an LDR voltage divider to `ADC0` (`PC0`/`A0`), runs the ATmega328P ADC in continuous **free-running 8-bit** mode (`ADLAR = 1`), and streams raw `ADCH` bytes over USART/USB-serial to a host PC.
- A companion Python script reads the incoming raw byte stream from the serial port and renders a real-time scrolling light-intensity waveform.

### Slide 47 · Free-running acquisition flow
![[cmpe453_lecture_7_lecture7_adc_p047.jpg]]

- No `ADSC` start or polling wait inside `while (1)`: the ADC updates `ADCH:ADCL` continuously in the background while main sends one sample every `SAMPLE_DELAY` ($200\text{ ms}$ = 5 samples/s).

> [!question]- Check (slides 46–47): With $f_{ADC}=125\text{ kHz}$ and `SAMPLE_DELAY = 200 ms`, approximately how many free-running conversions complete between two USART transmissions, and which one is sent?
> $0.2\text{ s} / 104\ \mu\text{s} \approx \mathbf{1923}$ conversions; only the **most recent** result is sent (older ones are overwritten).

### Slide 48 · `initFreerunningADC()` and implicit `ADCSRB = 0`
![[cmpe453_lecture_7_lecture7_adc_p048.jpg]]

- `ADLAR = 1` packs the top 8 bits into `ADCH` to match an 8-bit USART frame.
- `ADCSRB` resets to `0x00` (`ADTS2:0 = 000`), so free-running works even without writing `ADCSRB`; clearing `ADTS2:0` explicitly is safer if `ADCSRB` was modified earlier.

> [!question]- Check (slide 48): Give `ADMUX` and `ADCSRA` in hex immediately after `initFreerunningADC()` runs, and name the active ADC channel.
> - **`ADMUX`** `b7..b0` `[REFS1, REFS0, ADLAR, -, MUX3, MUX2, MUX1, MUX0]`:
>   - `REFS0 = 1` (`AVCC`), `ADLAR = 1` (left-adjusted), `MUX3:0 = 0000` (default **`ADC0`**) $\to$ `[0, 1, 1, 0, 0, 0, 0, 0]` = `0110 0000` = **`0x60`**.
> - **`ADCSRA`** `b7..b0` `[ADEN, ADSC, ADATE, ADIF, ADIE, ADPS2, ADPS1, ADPS0]`:
>   - `ADEN = 1`, `ADSC = 1` (starts continuous conversions), `ADATE = 1` (auto-trigger), `ADIF = 0`, `ADIE = 0`, `ADPS1:0 = 11` (`/8`) $\to$ `[1, 1, 1, 0, 0, 0, 1, 1]` = `1110 0011` = **`0xE3`**.

### Slide 49 · Main loop and raw-byte transmission
![[cmpe453_lecture_7_lecture7_adc_p049.jpg]]

- `main()` runs `initUSART()` and `initFreerunningADC()` once, then loops `transmitByte(ADCH); _delay_ms(SAMPLE_DELAY);` (`200 ms`, 5 samples/s) without ever touching `ADSC` again.
- Reading **`ADCH` alone** is legal only because `ADLAR = 1` puts the top 8 bits `D9:D2` in `ADCH` and never locks `ADCL`; reconstructing voltage uses $V_{in}\approx\text{ADCH}\cdot 5/256$ ($\text{step} = 19.53\text{ mV}$).

> [!warning] Problems in the slide program (slides 48–49)
> - **Prescaler `/8`** gives $2\text{ MHz}$ on a 16 MHz Uno (use `/128`).
> - `transmitByte(ADCH)` sends **raw binary bytes** (`0–255`), not ASCII text (garbage in a text terminal; Python must read raw bytes).
> - For exact sample intervals, a timer trigger (`ADTS2:0 = 011`) beats free-running + `_delay_ms()`.

> [!question]- Check (slide 49): The laptop receives byte `0xB4` ($V_{ref}=5\text{ V}$). Find $V_{in}$, the possible 10-bit ADC codes behind it, and what goes wrong if `ADLAR = 0` while still sending `ADCH`.
> - Convert `0xB4` = $11\times 16 + 4 = 180 \implies V_{in} \approx 180\cdot 5 / 256 = \mathbf{3.516\text{ V}}$.
> - Since `ADCH` holds `D9:D2` (`ADLAR = 1`), the two discarded LSBs `D1:D0` $\in \{0, 1, 2, 3\}$ span 10-bit codes $180\times 4 + \{0..3\} =$ **`720–723`**.
> - With `ADLAR = 0`, `ADCH` holds only `D9:D8` (`0..3`), collapsing the plotted waveform to just 4 coarse levels.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Resolution | $n$ bits, $2^n$ steps, codes $0$ to $2^n-1$ |
| Step size | $V_{ref}/2^n$ (10-bit: $4.88\text{ mV}$ at $5\text{ V}$; $1.07\text{ mV}$ at $1.1\text{ V}$) |
| Output | $D_{out}=\lfloor V_{in}\cdot 2^n/V_{ref}\rfloor$; ATmega328P: $\text{ADC}=\lfloor V_{in}\cdot 1024/V_{ref}\rfloor$ |
| Inverse | $V_{in}\approx\text{ADC}\cdot V_{ref}/1024$ (8-bit `ADCH`: $\text{ADCH}\cdot V_{ref}/256$) |
| Quantisation error | $V_{in} - D_{out}\cdot\text{step}$, strictly $< 1\text{ step}$ |
| SAR | SAR + DAC + comparator, $n$ comparisons from MSB down, $V_{DAC}=\text{SAR}\cdot\text{step}$ |
| Channels | `ADC0`–`ADC5` = `PC0`–`PC5` = `A0`–`A5`; one shared MUXed ADC |
| `ADMUX` (`0x7C`) | `REFS1 REFS0 ADLAR - MUX3 MUX2 MUX1 MUX0` (`REFS`: `00` AREF, `01` AVCC, `11` 1.1 V) |
| `ADLAR` | `0` right-adjusted (read `ADC`, 10-bit); `1` left-adjusted (read `ADCH`, 8-bit) |
| `ADCSRA` (`0x7A`) | `ADEN ADSC ADATE ADIF ADIE ADPS2 ADPS1 ADPS0` |
| ADC clock | $f_{CPU}/\text{div}\in[50, 200]\text{ kHz}$; 16 MHz Uno: `ADPS2:0 = 111` (`/128` $\to 125\text{ kHz}$) |
| Conversion time | 13 ADC clocks (first: 25); at $125\text{ kHz}$: $104\ \mu\text{s}$ ($200\ \mu\text{s}$), $\approx 9615\text{ sps}$ |
| `ADCSRB` (`0x7B`) | `ADTS2:0` auto-trigger source when `ADATE = 1` (`000` = free-running) |
| `ADCL` / `ADCH` (`0x78`/`0x79`) | Read `ADCL` first (locks), then `ADCH` (unlocks); in C use `ADC` |
| `DIDR0` (`0x7E`) | `ADC5D..ADC0D`: `1` disables digital input buffer for power saving |
| Single conversion | `ADCSRA \|= (1 << ADSC);` $\to$ wait until `ADSC == 0` $\to$ read `ADC` |

## Check yourself
> [!question]- 1. With internal $V_{ref}=1.1\text{ V}$, compute the step size, the 10-bit code for $0.4\text{ V}$, and the reconstructed voltage.
> - Step size $= V_{ref} / 2^{10} = 1.1 / 1024 = \mathbf{1.074\text{ mV}}$.
> - 10-bit code: $\text{ADC} = \lfloor 0.4 \cdot 1024 / 1.1 \rfloor = \lfloor 372.36 \rfloor = \mathbf{372}$ (`0x174`).
> - Reconstructed voltage: $372 \cdot 1.1 / 1024 = \mathbf{0.3996\text{ V}}$ (quantisation error $= 0.39\text{ mV} < 1.074\text{ mV}$).

> [!question]- 2. Convert $V_{in}=13.5\text{ V}$ with a 4-bit SAR ADC ($\text{step}=1\text{ V}$), showing all 4 comparisons.
> - **Bit 3** (`1000`, $V_{DAC} = 8\text{ V}$): $13.5 > 8 \implies$ keep `1`.
> - **Bit 2** (`1100`, $V_{DAC} = 12\text{ V}$): $13.5 > 12 \implies$ keep `1`.
> - **Bit 1** (`1110`, $V_{DAC} = 14\text{ V}$): $13.5 < 14 \implies$ clear to `0`.
> - **Bit 0** (`1101`, $V_{DAC} = 13\text{ V}$): $13.5 > 13 \implies$ keep `1`.
> - Final code: **`1101`** = **13** ($13\text{ V}$), quantisation error $= 13.5 - 13 = \mathbf{0.5\text{ V}}$.

> [!question]- 3. On a 16 MHz Uno, which prescaler is valid, what are `ADPS2:0`, and how long do the first and subsequent conversions take?
> - Allowed divider range for $50\text{–}200\text{ kHz}$: $[16\text{ MHz}/200\text{ kHz},\ 16\text{ MHz}/50\text{ kHz}] = [80,\ 320] \implies$ only **`/128`** (`ADPS2:0 = 111`) fits.
> - $f_{ADC} = 16\text{ MHz} / 128 = 125\text{ kHz} \implies T_{ADC} = 8\ \mu\text{s}$.
> - First conversion (25 ADC clocks): $25 \cdot 8\ \mu\text{s} = \mathbf{200\ \mu\text{s}}$; normal conversion (13 ADC clocks): $13 \cdot 8\ \mu\text{s} = \mathbf{104\ \mu\text{s}}$.

> [!question]- 4. Give `ADMUX` in hex for `AVCC`, left-adjusted, `ADC4`, and name the Uno pin and peripheral conflict.
> - Map `ADMUX` `b7..b0` `[REFS1, REFS0, ADLAR, -, MUX3, MUX2, MUX1, MUX0]`:
>   - `REFS1:0 = 01` (`AVCC`), `ADLAR = 1` (left-adjusted), `b4 = 0`, `MUX3:0 = 0100` (`ADC4`).
>   - Binary: `[0, 1, 1, 0, 0, 1, 0, 0]` = `0110 0100` $\to$ hex: **`0x64`**.
> - Pin: Uno **`A4`** (`PC4`), which conflicts with I2C **`SDA`** when TWI is active.

> [!question]- 5. Why must `ADCL` be read before `ADCH`, and when is reading a single byte valid?
> Reading `ADCL` locks the 16-bit pair until `ADCH` is read, preventing byte tearing across conversions. Only reading `ADCH` alone with `ADLAR = 1` (8-bit mode) is valid; reading only `ADCL` permanently locks updates.

> [!question]- 6. A $10\text{ mV/°C}$ sensor outputs $0.275\text{ V}$ at $27.5\text{ °C}$. Compare the ADC code, reconstructed temperature, and step in °C for $V_{ref}=1.1\text{ V}$ vs $5\text{ V}$.
> - **$V_{ref} = 1.1\text{ V}$**: step $= 1.1/1024 = 1.074\text{ mV}$ ($\mathbf{0.11\text{ °C/step}}$); $\text{ADC} = \lfloor 0.275\cdot 1024/1.1 \rfloor = \mathbf{256}$; back: $256\cdot 1.074\text{ mV} = 0.275\text{ V} \to \mathbf{27.5\text{ °C}}$.
> - **$V_{ref} = 5\text{ V}$**: step $= 5/1024 = 4.883\text{ mV}$ ($\mathbf{0.49\text{ °C/step}}$, $4.5\times$ coarser); $\text{ADC} = \lfloor 0.275\cdot 1024/5 \rfloor = \mathbf{56}$; back: $56\cdot 4.883\text{ mV} = 0.2734\text{ V} \to \mathbf{27.3\text{ °C}}$.

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L06.2 - I2C and LM75]]
- Sending bytes over the USART (`initUSART`, `transmitByte`): [[CMPE453 L05.2 - Programming the USART]]
- Original slides (PDF): [Lecture7-ADC.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_7/Lecture7-ADC.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_7/Lecture7-ADC.pdf`
- Quiz: [[CMPE453 L07 - ADC - quiz]]

Slides not embedded: 1 (title).
