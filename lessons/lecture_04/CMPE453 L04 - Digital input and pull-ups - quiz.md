---
course: CMPE 453 Embedded Systems
lesson: CMPE453 L04 - Digital input and pull-ups
type: quiz
questions: 14
---

# CMPE453 L04 - Digital input and pull-ups - quiz

Lesson note: [[CMPE453 L04 - Digital input and pull-ups]]. One question per check question of the lesson. Official CMPE 453 final exam format (Prof. Hakkı Gökhan İlk): open-ended and fill-in-the-blank questions only (no multiple choice). Attempt each problem, then check the step-by-step solution directly underneath.

## 1. A button needs a pull-up (slides 2-3)

### Q1 (slide 2)

![[cmpe453_lecture_04_lecture4_p002.jpg]]

A pushbutton connects an AVR input pin (`DDRx` bit = `0`, `PORTx` bit = `0`, no external pull-up) to GND. A student argues: *"When the button is released, the pin is disconnected from GND, so `PINx` must read `1`."* Explain why this reasoning is wrong and how to fix it.

> [!answer]- Solution
> - **Floating input:** When released, the pin is connected neither to GND nor to $V_{cc}$, so it **floats**; high input impedance lets electromagnetic noise and stray charge push the pin voltage unpredictably between `0` and `1`.
> - **Fix:** Add an external pull-up resistor to $V_{cc}$ (or enable the internal pull-up by setting the pin's `PORTx` bit to `1`) so released unambiguously reads `1`.

### Q2 (slide 3)

A button connects an input pin to GND while an external pull-up resistor $R_1$ connects the pin to $V_{cc} = 5\text{ V}$. Compute the current drawn through $R_1$ while the button is pressed for (a) $R_1 = 47\text{ k}\Omega$ and (b) $R_1 = 220\ \Omega$, and state which fits the recommended $10\text{–}100\text{ k}\Omega$ pull-up range.

> [!answer]- Solution
> - **Formula (button pressed $\implies$ pin at 0 V):** $I = V_{cc} / R_1$.
> - **(a) $R_1 = 47\text{ k}\Omega$:** $I = 5 / 47\,000 = \mathbf{0.106\text{ mA}}$ ($\approx 0.11\text{ mA}$).
> - **(b) $R_1 = 220\ \Omega$:** $I = 5 / 220 = \mathbf{22.7\text{ mA}}$.
> - **Recommendation:** **$47\text{ k}\Omega$** fits $10\text{–}100\text{ k}\Omega$; $220\ \Omega$ wastes over $200\times$ more current while held.

## 2. How large may the pull-up be (slide 4)

### Q3 (slide 4)

![[cmpe453_lecture_04_lecture4_p004.jpg]]

With $V_{cc} = 5\text{ V}$ and button released, external pull-up $R_1$ and pin input impedance $R_2 = 200\text{ k}\Omega$ form a voltage divider ($V_{\text{in}} = V_{cc}\cdot R_2 / (R_1 + R_2)$). Guaranteed thresholds are LOW $\le 0.3V_{cc} = 1.5\text{ V}$ and HIGH $\ge 0.6V_{cc} = 3.0\text{ V}$. Compute $V_{\text{in}}$ and the resulting logic reading for (a) $R_1 = 47\text{ k}\Omega$ and (b) $R_1 = 330\text{ k}\Omega$.

> [!answer]- Solution
> - **(a) $R_1 = 47\text{ k}\Omega$:** $V_{\text{in}} = 5 \cdot \dfrac{200}{47 + 200} = \dfrac{1000}{247} = \mathbf{4.05\text{ V}} \ge 3.0\text{ V} \implies$ guaranteed **logic `1`**.
> - **(b) $R_1 = 330\text{ k}\Omega$:** $V_{\text{in}} = 5 \cdot \dfrac{200}{330 + 200} = \dfrac{1000}{530} = \mathbf{1.89\text{ V}}$, which lies in the forbidden $(1.5\text{ V},\; 3.0\text{ V})$ band $\implies$ **undefined** (may read `0` or `1`).
> - **Upper bound check:** $V_{\text{in}} \ge 0.6V_{cc}$ requires $R_1 \le \tfrac{2}{3} R_2 = 133\text{ k}\Omega$.

## 3. The built-in pull-ups (slides 5-6)

### Q4 (slide 5)

With $V_{cc} = 5\text{ V}$, worst-case internal pull-up $R_1 = 50\text{ k}\Omega$, and pin impedance $R_2 = 200\text{ k}\Omega$, compute (1) the released pin voltage and its logic state, and (2) the current through the pull-up while the button is pressed to GND.

> [!answer]- Solution
> - **Released voltage:** $V_{\text{in}} = 5 \cdot \dfrac{200}{50 + 200} = \dfrac{1000}{250} = \mathbf{4.0\text{ V}} \ge 3.0\text{ V} \implies$ clean **logic `1`**.
> - **Pressed current:** Full $5\text{ V}$ drops across $R_1$ $\implies I = 5 / 50\,000 = \mathbf{0.1\text{ mA}}$ (very low power draw).

### Q5 (slide 6)

Before execution, `DDRB = 0x2F` and `PORTB = 0x21`. Then the MCU executes:

```c
DDRB &= ~(1 << PB3);
PORTB |= (1 << PB3);
```

Compute the new hex values of `DDRB` and `PORTB`, and state the exact mode of pin `PB3`.

> [!answer]- Solution
> - **Bitmask:** `1 << PB3 = 0b00001000` (`0x08`), inverted `~(1 << PB3) = 0b11110111` (`0xF7`).
> - **`DDRB`:** `0x2F & 0xF7` = `0010 1111 & 1111 0111` = `0010 0111` = **`0x27`** (only bit 3 cleared).
> - **`PORTB`:** `0x21 | 0x08` = `0010 0001 | 0000 1000` = `0010 1001` = **`0x29`** (only bit 3 set).
> - **`PB3` mode:** `DDB3 = 0, PORTB3 = 1` $\implies$ **input with internal pull-up enabled** (other pins untouched).

## 4. Reading a port and testing one bit (slides 7-8)

### Q6 (slide 7)

All 8 pins of Port B are configured as inputs with pull-ups (`DDRB = 0x00; PORTB = 0xFF;`), each wired to a pushbutton to GND. If `tmp = PINB;` reads `0xED`, which buttons are currently pressed?

> [!answer]- Solution
> - **Binary expansion:** `0xED` = `1110 1101` (`E = 1110`, `D = 1101`).
> - **Active-low mapping:** A pressed button pulls its pin to `0 V` (bit = `0`).
> - **Zero positions (from bit 0 on right):** Bits **4** and **1** $\implies$ buttons on **`PB4` and `PB1`** are pressed.

### Q7 (slide 8)

A pull-up button is on `PD3`. The statement `if (PIND & (1 << 3) == 0) { doStuff(); }` compiles cleanly but `doStuff()` **never** executes. Explain the C operator-precedence bug and give two corrected ways to write the `if` condition.

> [!answer]- Solution
> - **Bug:** In C, `==` has higher precedence than `&`, so the compiler parses `PIND & ((1 << 3) == 0)`.
> - Since `(8 == 0)` evaluates to `0`, `PIND & 0` is **always `0` (false)** regardless of `PIND`.
> - **Fixes:** `if ((PIND & (1 << 3)) == 0)` or `if (!(PIND & (1 << 3)))` (or `if (bit_is_clear(PIND, PD3))`).

## 5. Helpful macros (slide 9)

### Q8 (slide 9)

A pull-up button sits on `PD2` and an LED on `PB5` (output). Inside `while (1)`:

```c
loop_until_bit_is_clear(PIND, PD2);
PORTB ^= _BV(PB5);
loop_until_bit_is_set(PIND, PD2);
```

State what line 1 and line 3 each wait for, and describe the exact LED behavior observed by the user (ignoring contact bounce).

> [!answer]- Solution
> - **Line 1 (`loop_until_bit_is_clear`):** Blocks while `PD2 == 1` (released) until the button is **pressed** (`PD2 == 0`).
> - **Line 2 (`PORTB ^= _BV(PB5)`):** Immediately **toggles** the LED on `PB5` upon press (`_BV(PB5) = 0x20`).
> - **Line 3 (`loop_until_bit_is_set`):** Blocks while `PD2 == 0` (held) until the button is **released** (`PD2 == 1`), so the LED toggles **once per press** regardless of hold duration.

## 6. Example 2: 0xC3 while pressed (slides 10-12)

### Q9 (slide 10)

LEDs on `PD0..PD7` light when their pin is HIGH. List the lit pins for `PORTD = 0xC3` and for `PORTD = 0x3C`, and state the exact bitwise relationship between `0xC3` and `0x3C`.

> [!answer]- Solution
> - **`0xC3` = `1100 0011`:** Lights **`PD7`, `PD6`, `PD1`, `PD0`** (outer four LEDs).
> - **`0x3C` = `0011 1100`:** Lights **`PD5`, `PD4`, `PD3`, `PD2`** (inner four LEDs).
> - **Relationship:** Bitwise inverse of each other (`~0xC3 == 0x3C`, or `0xC3 ^ 0xFF == 0x3C`).

### Q10 (slide 11)

A button is wired `PB0` to GND with internal pull-up enabled (`PORTB |= (1 << PB0);`, `DDRB = 0x00`), and `PORTD` drives 8 LEDs:

```c
if (!(PINB & (1 << PB0))) /* pressed */
  PORTD = 0b11000011;
else                      /* not pressed */
  PORTD = 0b00111100;
```

If `PINB` reads `0xA6`, determine which branch runs, what hex value is written to `PORTD`, and why the floating states of `PB1..PB7` do not affect the test.

> [!answer]- Solution
> - **Masking:** `0xA6 = 1010 0110`; `0xA6 & 0x01 = 0x00`, so `!(0)` is **true** (**pressed** branch runs).
> - **Output:** `PORTD = 0b11000011` = **`0xC3`**.
> - **Why `PB1..PB7` don't matter:** The mask `0b00000001` has `0`s in bits `1..7`, so bitwise AND zeroes out any random floating voltages on `PB1..PB7`.

### Q11 (slide 12)

Using the same active-low button on `PB0` as Q10, rewrite the `if/else` statement using `bit_is_set(PINB, PB0)` so `PORTD` still displays `0xC3` while pressed and `0x3C` while released.

> [!answer]- Solution
> - Because `PB0` has a pull-up, `bit_is_set(PINB, PB0)` is **true when released** (`1`) and **false when pressed** (`0`).
> - Swap the branches:
>   `if (bit_is_set(PINB, PB0)) PORTD = 0b00111100; else PORTD = 0b11000011;`
>   (Equivalently, negate the test and keep the original branch order: `if (!bit_is_set(PINB, PB0))`.)

## 7. Example 3: toggle once per press (slides 13-15)

### Q12 (slide 13)

The naive loop `if (button_pressed) PORTD ^= 0xFF;` toggles at roughly $100\,000\text{ toggles/s}$ while the button is held. If a user holds the button for $0.25\text{ s}$, compute (1) the number of toggles, (2) the time per toggle, and (3) why the final LED state is unpredictable.

> [!answer]- Solution
> - **Toggle count:** $100\,000\text{ s}^{-1} \times 0.25\text{ s} = \mathbf{25\,000\text{ toggles}}$.
> - **Time per toggle:** $1 / 100\,000\text{ s} = 10^{-5}\text{ s} = \mathbf{10\ \mu\text{s}}$.
> - **Unpredictability:** Whether the LEDs end inverted depends on whether the total toggle count is odd or even, and a human finger cannot control hold duration to $10\ \mu\text{s}$ precision.

### Q13 (slide 14)

Edge-detection code runs `if (current_state && !old_state) PORTD ^= 0xFF; old_state = current_state;` with `old_state = 0` and `PORTD = 0x3C` initially. Across 9 loop passes, `current_state` reads `0, 1, 1, 1, 0, 0, 1, 1, 0`. Identify the exact pass numbers where `PORTD` toggles and give the final hex value of `PORTD`.

> [!answer]- Solution
> - **Trace `(old_state, current_state)` for passes 1–9:**
>   `(0,0), (0,1), (1,1), (1,1), (1,0), (0,0), (0,1), (1,1), (1,0)`.
> - **Toggles (`current_state == 1 && old_state == 0`):** **Passes 2 and 7** (2 rising press edges).
> - **Final `PORTD`:** `0x3C` $\to$ `0xC3` $\to$ **`0x3C`**.

### Q14 (slide 15)

Modify only the `if` condition in Q13 so the LEDs toggle (`PORTD ^= 0xFF`) on button **release** instead of press. Starting from `PORTD = 0x3C`, write the new `if` line and determine the final hex value of `PORTD` after **three** complete press-and-release cycles (no bounce).

> [!answer]- Solution
> - **Release-edge condition:** Now not pressed (`!current_state`) and previously pressed (`old_state`) $\implies$ **`if (!current_state && old_state)`** (using `!=` would toggle on *both* press and release).
> - **Final `PORTD` after 3 releases:** 3 toggles: `0x3C` $\to$ `0xC3` $\to$ `0x3C` $\to$ **`0xC3`**.
