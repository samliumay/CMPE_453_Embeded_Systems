---
course: CMPE 453 Embedded Systems
lecture: 4
title: "Digital input: push-buttons and pull-ups"
tags: [cmpe453, lecture]
slides: lectures/lecture_04/Lecture4.pdf
full_notes: lecture_notes/lecture_04/CMPE453_Lecture_04_Digital_Input.pdf
---
# CMPE 453 · Lecture 4 · Digital input: push-buttons and pull-ups

> [!tip] Final Exam Scope & Study Budget (Umay)
> Prof. İlk (Dec 24): **No explicit final questions** from Weeks 1–4 (AVR Digital I/O) — only needed as helper steps inside L05–L12 questions. Keep all of W1–W4 to a **≤30–40 min quick prereq skim** during finals.

> [!summary] In short
> - Button to GND defines only pressed (0 V); released floats. Pull-up to $V_{cc}$ gives released = 1 (**active low**).
> - Divider: $V_{in}=V_{cc}R_2/(R_1+R_2)$; keep $R_1 \le \frac{2}{3}R_2$ (~10 kΩ).
> - Internal pull-up: `DDRx &= ~(1<<n); PORTx |= (1<<n);`; read `PINx`.
> - Pressed test: `!(PINx & (1<<n))` or `bit_is_clear(PINx, n)`.
> - Once-per-press toggle needs edge detection: `current_state && !old_state`.

## 1. A button needs a pull-up (slides 2–3)

### Slide 2 · Floating input pin
![[cmpe453_lecture_04_lecture4_p002.jpg]]
- Button to GND gives 0 V (logic 0) only while pressed; released, the pin is unconnected (**floating**), so stray noise decides `PINx` randomly.

> [!question]- Check (slide 2): Why is "released isn't connected to GND, so it reads 1" wrong?
> Released, the pin isn't tied to $V_{cc}$ either—noise sets its voltage randomly. A pull-up is needed for a reliable 1.

### Slide 3 · Adding a pull-up resistor
![[cmpe453_lecture_04_lecture4_p003.jpg]]
- Pull-up $R_1$ to $V_{cc}$ gives released = 1, pressed = 0 (**active low**); large $R_1$ (10–100 kΩ) limits pressed current $I=V_{cc}/R_1$ (at 5 V: 10 kΩ $\to 0.5\text{ mA}$ vs. 100 Ω $\to 50\text{ mA}$).

> [!question]- Check (slide 3): At $V_{cc}=5\text{ V}$, find pressed current for (a) 47 kΩ and (b) 220 Ω. Which fits?
> (a) $5/47\,000\approx 0.11\text{ mA}$; (b) $5/220\approx 22.7\text{ mA}$. **47 kΩ** fits (10–100 kΩ); 220 Ω wastes ~200× more current.

## 2. How large may the pull-up be (slide 4)

### Slide 4 · Voltage divider and safe pull-up limit
![[cmpe453_lecture_04_lecture4_p004.jpg]]
- Released, $R_1$ and pin input impedance $R_2$ (100 kΩ–1 MΩ) form a divider:
$$V_{in}=\frac{V_{cc}\,R_2}{R_1+R_2}$$
- ATmega328P thresholds (datasheet): $V_{IL}\le 0.3V_{cc}$ (1.5 V) = low, $V_{IH}\ge 0.6V_{cc}$ (3.0 V) = high. Requiring $V_{in}\ge 0.6V_{cc}$ gives $R_1\le \frac{2}{3}R_2$ ($\le 66.7\text{ k}\Omega$ for $R_2=100\text{ k}\Omega$).

> [!warning] Watch out
> At the slide's lowest pin impedance ($R_2=100\text{ k}\Omega$), a 100 kΩ pull-up yields $V_{in}=V_{cc}/2=2.5\text{ V}$ (undefined). Stay near 10 kΩ.

> [!question]- Check (slide 4): $V_{cc}=5\text{ V}$ and $R_2=200\text{ k}\Omega$. Compute released $V_{in}$ and logic state for (a) $R_1=47\text{ k}\Omega$ and (b) $R_1=330\text{ k}\Omega$.
> (a) $5\cdot 200/247=4.05\text{ V} \ge 3.0\text{ V}\implies$ **1**. (b) $5\cdot 200/530=1.89\text{ V}$ (between 1.5 V and 3.0 V) $\implies$ **undefined**. (Safe bound: $R_1\le \frac{2}{3}\cdot 200=133\text{ k}\Omega$.)

## 3. Built-in pull-ups (slides 5–6)

### Slide 5 · Internal pull-up resistors
![[cmpe453_lecture_04_lecture4_p005.jpg]]
- Every AVR I/O pin includes a switchable internal pull-up, eliminating external resistors for push-buttons.

> [!warning] Watch out
> The slide labels the internal pull-up "10 kΩ", but the ATmega328P datasheet specifies **20–50 kΩ**.

> [!question]- Check (slide 5): Using the datasheet max $R_1=50\text{ k}\Omega$ with $R_2=200\text{ k}\Omega$ at $V_{cc}=5\text{ V}$, compute released $V_{in}$ (is it a clean 1?) and pressed current.
> Released: $5\cdot 200/(50+200)=4.0\text{ V} > 3.0\text{ V}$ (**clean high**). Pressed: $5/50\,000=0.1\text{ mA}$.

### Slide 6 · Configuring DDRx, PORTx, and PINx
![[cmpe453_lecture_04_lecture4_p006.jpg]]

| `DDxn` | `PORTxn` | Pin state |
|---|---|---|
| 0 | 0 | Input, floating |
| 0 | 1 | Input with pull-up |
| 1 | 0 | Output, drives low |
| 1 | 1 | Output, drives high |

> [!warning] Watch out
> `PORTx = 0xFF` enables pull-ups only on pins where `DDRx` = 0 (output pins are driven high). Always read external pin levels from `PINx`; `PORTx` only reads back your pull-up latch.

> [!question]- Check (slide 6): Starting from `DDRB = 0x2F`, `PORTB = 0x21`, run `DDRB &= ~(1<<PB3); PORTB |= (1<<PB3);`. Give new `DDRB`, `PORTB` (hex), and PB3's mode.
> `DDRB`: `0010 1111 & 1111 0111` = **`0x27`**. `PORTB`: `0010 0001 | 0000 1000` = **`0x29`**. PB3 (`DDB3=0, PORTB3=1`) is now **input with pull-up** (was output low).

## 4. Reading a port and testing one bit (slides 7–8)

### Slide 7 · Reading a port with pull-ups enabled
![[cmpe453_lecture_04_lecture4_p007.jpg]]
- With `DDRB = 0x00; PORTB = 0xFF;`, unpressed `PINB` is `0xFF`; each grounded button clears its bit to `0` (e.g., PB2 pressed $\to$ `0xFB`).

> [!question]- Check (slide 7): With `DDRB = 0x00; PORTB = 0xFF;`, `PINB` reads `0xED`. Which buttons are pressed?
> `0xED` = `1110 1101` $\implies$ bits 4 and 1 are 0, so **PB4** and **PB1** are pressed.

### Slide 8 · Testing a single bit with a mask
![[cmpe453_lecture_04_lecture4_p008.jpg]]
- `PIND & (1<<n)` isolates bit $n$: returns `1<<n` (non-zero, true) if set, or `0` (false) if clear.

> [!warning] Watch out
> - For an active-low pull-up button, test **clear**: `if (!(PIND & (1<<3)))`.
> - Never write `== 1` (mask result is `1<<n`, not `1`) or logical `&&` (`PIND && (1<<5)` is true for any non-zero `PIND`).

> [!question]- Check (slide 8): Why does `if (PIND & (1<<3) == 0)` never run `doStuff()`, and how do you fix it?
> `==` binds tighter than `&`, so C parses `PIND & ((1<<3) == 0)` = `PIND & 0` = `0` (always false). Fix: `if ((PIND & (1<<3)) == 0)` or `if (!(PIND & (1<<3)))`.

## 5. Helpful macros (slide 9)

### Slide 9 · Bit macros from `<avr/io.h>`
![[cmpe453_lecture_04_lecture4_p009.jpg]]
- `_BV(b)` = `(1<<(b))`; `bit_is_set(sfr,b)` returns `1<<b` or `0`; `bit_is_clear(sfr,b)` returns `1` or `0`.
- For active-low buttons: `loop_until_bit_is_clear` blocks until pressed; `loop_until_bit_is_set` blocks until released.

> [!warning] Slide errors
> - Comment for `loop_until_bit_is_clear` wrongly says "is set" (correct: **is clear**).
> - `#define _BV(bit):` has an invalid colon; `<avr/io.h>` already defines these macros.

> [!question]- Check (slide 9): Trace `loop_until_bit_is_clear(PIND, PD2); PORTB ^= _BV(PB5); loop_until_bit_is_set(PIND, PD2);` inside `while(1)` (pull-up button on PD2, LED on PB5).
> Waits for press (PD2 = 0), toggles PB5 LED via XOR `0x20`, then waits for release (PD2 = 1): toggles **once per press** regardless of hold duration (ignoring bounce).

## 6. Example 2: 0xC3 while pressed (slides 10–12)

### Slide 10 · Task: swap LED pattern on press
![[cmpe453_lecture_04_lecture4_p010.jpg]]
- PB0 button, PD0–PD7 LEDs: `0xC3` pressed, `0x3C` released.

> [!question]- Check (slide 10): Which Port D LEDs light for `0xC3` vs. `0x3C`, and how are they related?
> `0xC3`: **PD7, PD6, PD1, PD0**; `0x3C`: **PD5, PD4, PD3, PD2** (bitwise complements: `0xC3 ^ 0xFF == 0x3C`).

### Slide 11 · Polling with a bitmask
![[cmpe453_lecture_04_lecture4_p011.jpg]]
- Sets PB0 pull-up (`PORTB |= (1<<PB0)`), `DDRD = 0xFF`, and tests `!(PINB & (1<<PB0))`.

> [!warning] Watch out
> Testing `PORTB` instead of `PINB` stays `0x3C`; omitting pull-up floats PB0; `DDRD = 0xFF` also drives PD0/PD1 (Uno RX/TX—unplug during upload).

> [!question]- Check (slide 11): If `PINB = 0xA6`, which branch runs, what goes to `PORTD`, and why are bits 7..1 ignored?
> `0xA6 & 0x01 = 0` $\implies$ **pressed** branch (`PORTD = 0xC3`). Mask `0x01` zeroes floating bits PB7..PB1.

### Slide 12 · Same test with `bit_is_clear`
![[cmpe453_lecture_04_lecture4_p012.jpg]]
- `bit_is_clear(PINB, PB0)` replaces `!(PINB & (1<<PB0))` identically.

> [!question]- Check (slide 12): Rewrite using `bit_is_set(PINB, PB0)` keeping `0xC3` pressed and `0x3C` released.
> Swap branches: `if (bit_is_set(PINB, PB0)) PORTD = 0b00111100; else PORTD = 0b11000011;` (or negate `!bit_is_set(...)`).

## 7. Example 3: toggle once per press (slides 13–15)

### Slide 13 · Why level-triggered toggle fails
![[cmpe453_lecture_04_lecture4_p013.jpg]]
- Toggling on every loop pass while pressed flips LEDs ~100,000 times/s: they appear dim and stop on a random pattern at release.

> [!question]- Check (slide 13): At 100,000 toggles/s, holding for 0.25 s produces how many toggles, and why is the final pattern unpredictable?
> $100\,000\cdot 0.25 = 25\,000$ toggles ($10\,\mu\text{s}$ each). Whether the count is even or odd cannot be controlled to $10\,\mu\text{s}$ by hand.

### Slide 14 · Press-edge detection logic
![[cmpe453_lecture_04_lecture4_p014.jpg]]
- Remember previous state in `old_state` and toggle **only** on a rising press edge (`old_state == 0` and `current_state == 1`), then update `old_state = current_state`:
  - `(old, cur)`: `(0,0)` idle, `(0,1)` **press edge (toggle)**, `(1,1)` held, `(1,0)` release edge.

> [!question]- Check (slide 14): With `old_state = 0` and `PORTD = 0x3C`, trace `current_state` = `0, 1, 1, 1, 0, 0, 1, 1, 0`. Which passes toggle, and what is the final `PORTD`?
> `(0,1)` occurs on **pass 2** and **pass 7** (2 toggles: `0x3C` $\to$ `0xC3` $\to$ `0x3C`). Final `PORTD` = **`0x3C`**.

### Slide 15 · Edge-detection C implementation
![[cmpe453_lecture_04_lecture4_p015.jpg]]
- `PORTD ^= 0xFF` inverts all 8 LEDs once per press edge.

> [!warning] Watch out
> - Slide uses `bool` without `#include <stdbool.h>` (fails with `-std=gnu11`; add `<stdbool.h>` or use `uint8_t`).
> - Mechanical switches **bounce** for several ms, creating spurious edges; real code debounces (~20 ms stability window).

> [!question]- Check (slide 15): Change one line so LEDs toggle on **release** instead of press. Starting at `0x3C`, what is `PORTD` after 3 clean press-release cycles?
> Change to `if (!current_state && old_state)`. Three release edges toggle three times: `0x3C` $\to$ `0xC3` $\to$ `0x3C` $\to$ **`0xC3`**.

## Key formulas and terms
| Term | Meaning / formula |
|---|---|
| Floating input | Unconnected input pin; reads 0 or 1 randomly |
| Pull-up | Resistor to $V_{cc}$; released = 1, pressed = 0 (active low) |
| Divider | $V_{in}=V_{cc}R_2/(R_1+R_2)$, safe bound $R_1\le\frac{2}{3}R_2$ |
| Thresholds | $V_{IL}\le 0.3V_{cc}$ (1.5 V), $V_{IH}\ge 0.6V_{cc}$ (3.0 V) at 5 V |
| Input with pull-up | `DDRx &= ~(1<<n); PORTx \|= (1<<n);` (read `PINx`) |
| Internal pull-up | 20–50 kΩ (datasheet; slide figure says 10 kΩ) |
| Pressed test | `!(PINx & (1<<n))` or `bit_is_clear(PINx, n)` |
| `_BV(n)` | `(1<<(n))` |
| Press edge | `cur = bit_is_clear(PINB,PB0); if (cur && !old) ...; old = cur;` |

## Check yourself
> [!question]- 1. Button connects PD3 to GND with `DDRD` and `PORTD` bit 3 = 0. What does `PIND` bit 3 read pressed vs. released? Fix in one line.
> Pressed: 0; released: floating (random). Fix: `PORTD |= (1 << PD3);`.

> [!question]- 2. For `DDRB`/`PORTB` = (a) `0x00`/`0x00` (b) `0x00`/`0x08` (c) `0x08`/`0x00` (d) `0x08`/`0x08`, state PB3's mode.
> (a) floating input; (b) input with pull-up; (c) output low; (d) output high.

> [!question]- 3. Configure PD4 and PD5 as pull-up inputs without altering other pins. What is `PIND` if all 8 pull-ups are on and only PD5 is pressed?
> `DDRD &= ~((1<<PD4)|(1<<PD5)); PORTD |= (1<<PD4)|(1<<PD5);`. `PIND` = `1101 1111` = **`0xDF`**.

> [!question]- 4. `PIND = 0xDF` (PD5 pressed). Evaluate `PIND & (1<<5)`, `!(PIND & (1<<5))`, `PIND && (1<<5)`. Which is the pressed test?
> Expand `PIND = 0xDF = 0b1101_1111` and mask `(1<<5) = 0b0010_0000 = 0x20`:
> - `PIND & (1<<5)`: `1101 1111 & 0010 0000 = 0000 0000` = **`0x00`** (bit 5 is `0`, pressed).
> - `!(PIND & (1<<5))`: `!(0x00)` = **`1`** (**correct pressed test** for an active-low button).
> - `PIND && (1<<5)`: logical AND of two non-zero values (`0xDF` and `0x20`) = **`1`** (wrong: returns true for *any* non-zero `PIND`, even when PD5 is released).

> [!question]- 5. `PINC = 0x2A`. Evaluate `PINC & (1<<3)`, `PINC & _BV(4)`, `bit_is_clear(PINC, 0)`, `bit_is_set(PINC, 5)`.
> Expand `PINC = 0x2A = 0b0010_1010` (bits `5, 3, 1` are `1`; bits `7, 6, 4, 2, 0` are `0`):
> - `PINC & (1<<3)`: mask `1<<3 = 0x08` (`0000 1000`) $\implies$ `0010 1010 & 0000 1000 = 0000 1000` = **`0x08`**.
> - `PINC & _BV(4)`: mask `1<<4 = 0x10` (`0001 0000`) $\implies$ `0010 1010 & 0001 0000 = 0000 0000` = **`0x00`**.
> - `bit_is_clear(PINC, 0)`: `!(PINC & (1<<0))` with mask `1<<0 = 0x01`; bit 0 is `0` $\implies$ **`1`** (true).
> - `bit_is_set(PINC, 5)`: `PINC & (1<<5)` with mask `1<<5 = 0x20` (`0010 0000`) $\implies$ `0010 1010 & 0010 0000 = 0010 0000` = **`0x20`** (non-zero/true).

> [!question]- 6. `while(1) { if (bit_is_clear(PINB, PB0)) PORTD ^= 0xFF; }` fails to toggle once per press. Why, and how do you fix it?
> Toggles every loop pass while held (dim, random final state). Track `old_state` and toggle only when `current_state && !old_state`, then set `old_state = current_state`.

## Links
- Course index: [[README|CMPE453 Home]]
- Previous: [[CMPE453 L03.2 - Bitwise operations]] · Next: [[CMPE453 L05.1 - UART frame]]
- The three port registers: [[CMPE453 L03.1 - IO port programming]]
- Full step-by-step notes (PDF): [CMPE453_Lecture_04_Digital_Input.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lecture_notes/lecture_04/CMPE453_Lecture_04_Digital_Input.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lecture_notes/lecture_04/CMPE453_Lecture_04_Digital_Input.pdf`
- Original slides (PDF): [Lecture4.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_04/Lecture4.pdf) `/home/umaysamli/Desktop/university/ms/semester_2/cmpe_453/lectures/lecture_04/Lecture4.pdf`
- Quiz: [[CMPE453 L04 - Digital input and pull-ups - quiz]]

Slides not embedded: 1 (title).
